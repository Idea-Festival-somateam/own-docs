# 7. 서버 간 통신 (Redis · 내부 API)

> 앱은 쓰지 않는 서버끼리의 약속이다. Spring → Nest는 Redis 이벤트, Nest → Spring은 내부 API.

## 왜 두 가지를 같이 쓰나

- Redis Pub/Sub은 메시지를 저장하지 않는다. Nest가 꺼져 있거나 연결이 끊긴 동안의 이벤트는 사라진다.
- 그래서 이벤트는 '빨리 알려주는 용도'로 쓰고, 입장·재연결 같은 중요한 순간에는 Nest가 Spring 내부 API로 최신 권한을 다시 확인한다 (PRD 10.2).
- 유실을 줄이려고 Spring은 이벤트를 DB에 저장해 두고(Outbox), 발행에 실패하거나 받은 구독자 수가 0이면 다시 발행한다. 다시 보내는 이벤트는 eventId가 같다 (PRD 13장).

---

## Redis 이벤트 (Spring → Nest)

- 채널: own:events (하나만 쓴다)
- Spring은 DB 트랜잭션이 커밋된 뒤에 발행한다.

공통 형식

```json
{
  "eventId": "0f8c7a5e-3b1d-4f0a-9a6e-7c2d1b4e5f60",
  "type": "participation.cancelled",
  "version": 1,
  "occurredAt": "2026-12-12T20:00:00+09:00",
  "payload": { "postId": 42, "userId": 12, "reason": "USER_CANCELLED" }
}
```

- eventId: UUID. Nest는 처리한 eventId를 기록하고 같은 이벤트가 다시 오면 무시한다.
- version: 형식이 바뀌면 올린다.
- 이벤트 순서가 바뀌어 와도 상태가 꼬이지 않도록, Nest는 이벤트를 받으면 내부 API로 현재 상태를 다시 조회해 반영하는 것을 권장한다.

| type | payload | Nest가 하는 일 |
| --- | --- | --- |
| post.created | { postId, authorId } | 단체 채팅방 생성, 작성자를 멤버로. 모집글당 하나, 이미 있으면 무시 |
| post.deleted | { postId } | 단체 채팅방 삭제, 접속자에게 room:closed (POST_DELETED) |
| post.cancelled | { postId } | 단체 채팅방 닫기, 목록에서 숨김, room:closed (POST_CANCELLED) |
| post.ended | { postId } | 읽기 전용으로, room:read-only (POST_ENDED) |
| participation.confirmed | { postId, userId } | 단체방 멤버 추가, room:member-joined |
| participation.cancelled | { postId, userId, reason } | 멤버 제거, 그 사용자 소켓을 방에서 빼고 room:removed (PARTICIPATION_CANCELLED). reason: USER_CANCELLED, WITHDRAWN, KICKED (클럽에서 강퇴돼 자동 취소, PRD v2 BR-46) |
| club.created | { clubId, leaderId } | 클럽 채팅방 생성, 클럽장을 멤버로. 클럽당 하나, 이미 있으면 무시 (PRD v2 BR-49) |
| club.joined | { clubId, userId } | 클럽 방 멤버 추가, room:member-joined |
| club.left | { clubId, userId, reason } | 멤버 제거, 그 사용자 소켓을 방에서 빼고 room:removed (LEFT면 CLUB_LEFT, KICKED면 CLUB_KICKED). reason: LEFT, KICKED |
| club.disbanded | { clubId } | 클럽 방 닫기, 목록에서 숨김, room:closed (CLUB_DISBANDED). 원문은 30일 뒤 지운다 |
| alliance.created | { allianceId, clubIds, memberIds } | 연합 채팅방 생성, memberIds를 멤버로. 연합당 하나, 이미 있으면 무시 (PRD v2 BR-52) |
| alliance.joined | { allianceId, userId } | 연합 방 멤버 추가, room:member-joined |
| alliance.left | { allianceId, userId } | 멤버 제거, 그 사용자 소켓을 방에서 빼고 room:removed (ALLIANCE_LEFT) |
| alliance.ended | { allianceId } | 연합 방 닫기, 목록에서 숨김, room:closed (ALLIANCE_ENDED). 원문은 30일 뒤 지운다 (PRD v2 BR-53) |
| user.timeout-changed | { userId } | 그 사용자 소켓에 timeout:changed. 타임아웃이 생기거나 클럽장이 풀었을 때 온다. 저장할 것은 없다 |
| user.blocked | { blockerId, blockedId } | 둘 사이 1:1 방 전송을 막고 direct:blocked. 둘 사이에 대기 중인 메시지 요청을 지운다 (PRD BR-25) |
| user.unblocked | { blockerId, blockedId } | 차단 때문에 막혔던 1:1 방을 다시 열고 direct:unblocked. 반대쪽 차단이 남아 있으면 그대로 둔다 |
| user.withdrawn | { userId } | (MVP 이후) 그 사용자 표시를 '탈퇴한 사용자'로 |

- 강퇴하면 취소된 모집글마다 participation.cancelled (KICKED)가 나가고, club.left (KICKED)가 한 번 나간다. 시작 전에 확정한 클럽 모집글이 없으면 club.left만 나간다.
- 클럽장 넘기기와 운영진 지정·해제는 클럽 방 멤버가 바뀌지 않아서 club.* 이벤트를 보내지 않는다. 그 클럽에 연합이 있으면 연합마다 alliance.joined나 alliance.left를 보낸다.
- memberIds는 두 클럽의 클럽장과 운영진이다. 두 클럽에서 모두 클럽장이나 운영진인 사람은 한 번만 넣고, 한쪽에서 빠져도 다른 쪽이 남아 있으면 alliance.left를 보내지 않는다.
- 클럽을 해체하면 연합마다 alliance.ended가 나가고, club.disbanded가 한 번 나간다.
- Nest는 모르는 type을 기록하지 않고 넘긴다. 그래서 club.*, alliance.*, user.timeout-changed 이벤트를 처리하는 Nest를 Spring보다 먼저 배포한다. 순서가 바뀌면 그 사이에 만든 클럽과 연합은 방이 생기지 않는다.

---

## Spring 내부 API (Nest → Spring)

- 경로는 /internal/v1/... 이고 외부(앱)에는 열지 않는다.
- 헤더 X-Internal-Token으로 서비스끼리 인증한다. 토큰 값은 두 서버 환경 변수로 나눠 갖는다.

| 메서드 | 경로 | 언제 쓰나 |
| --- | --- | --- |
| GET | /internal/v1/posts/{postId}/chat-membership?userId= | 단체방 입장·재연결·이벤트 수신 때 최신 권한 확인 |
| GET | /internal/v1/direct-chat/permission?userId=&targetUserId= | 메시지 요청 보내기·수락, 1:1 방 입장·전송 때 (차단 확인) |
| GET | /internal/v1/posts/{postId}/summary | 채팅방 목록의 모임 정보 |
| GET | /internal/v1/clubs/{clubId}/chat-membership?userId= | 클럽 방 입장·재연결·메시지 전송 때 최신 권한 확인 |
| GET | /internal/v1/clubs/{clubId}/summary | 채팅방 목록의 클럽 정보 |
| GET | /internal/v1/alliances/{allianceId}/chat-membership?userId= | 연합 방 입장·재연결·메시지 전송 때 최신 권한 확인 |
| GET | /internal/v1/alliances/{allianceId}/summary | 채팅방 목록의 연합 정보 |
| POST | /internal/v1/moderation/chat-messages | 단체 채팅 메시지 AI 검사 |
| POST | /internal/v1/users/summaries | 메시지에 보낸 사람 정보를 붙일 때 |
| POST | /internal/v1/notifications | 메시지 요청 알림 만들기 (받음, 수락됨) |

### 타임아웃 확인 (timeoutUntil)

- chat-membership 세 가지(모집글, 클럽, 연합)와 direct-chat/permission의 응답에 timeoutUntil이 있다. userId가 그 방에서 메시지를 보낼 수 없는 끝 시간이고, 보낼 수 있으면 null이다 (PRD v2 BR-80).
- 클럽장이 풀어 준 것은 Spring이 계산해서 준다. 클럽 방과 그 클럽 모집글의 방에서는 null이 되고, 연합 방과 1:1 방에서는 그대로다 (PRD v2 BR-82).
- Nest는 메시지를 보낼 때마다 확인하고, 값이 있으면 USER_TIMED_OUT으로 거절한다. 메시지 요청을 보낼 때도 같다. 수락할 때는 보지 않는다.
- member가 false면 timeoutUntil은 null이다.

### GET /internal/v1/posts/{postId}/chat-membership?userId=12

```json
{
  "postId": 42,
  "postStatus": "OPEN",
  "member": true,
  "role": "PARTICIPANT",
  "readOnly": false,
  "closed": false,
  "timeoutUntil": null
}
```

- member: 작성자이거나 확정 참가자면 true. role: AUTHOR, PARTICIPANT, NONE.
- readOnly: 모임 종료. closed: 모집 취소.
- 삭제된 글이면 404 POST_NOT_FOUND.

### GET /internal/v1/direct-chat/permission?userId=12&targetUserId=7

```json
{ "allowed": false, "reason": "BLOCKED", "timeoutUntil": null }
```

- 두 사람이 어느 쪽으로든 차단 관계면 false (PRD BR-25).
- reason: BLOCKED, USER_WITHDRAWN
- allowed는 타임아웃과 상관없다. 타임아웃은 timeoutUntil로 따로 본다.

### GET /internal/v1/posts/{postId}/summary

```json
{ "postId": 42, "authorId": 7, "title": "주말 배드민턴 초보 모임", "startAt": "2026-12-13T14:00:00+09:00", "status": "OPEN" }
```

### GET /internal/v1/clubs/{clubId}/chat-membership?userId=12

```json
{ "clubId": 15, "member": true, "role": "MEMBER", "timeoutUntil": null }
```

- member: 지금 클럽 멤버면 true. role: ClubRole 또는 NONE.
- 없거나 해체된 클럽이면 404 CLUB_NOT_FOUND. Nest는 닫힌 방으로 본다. 본문이 CLUB_NOT_FOUND가 아닌 404는 설정 문제이므로 실패로 보고 방을 닫지 않는다.

### GET /internal/v1/clubs/{clubId}/summary

```json
{ "clubId": 15, "name": "북구 셔틀콕", "imageUrl": null }
```

- 없거나 해체된 클럽이면 404 CLUB_NOT_FOUND.

### GET /internal/v1/alliances/{allianceId}/chat-membership?userId=12

```json
{ "allianceId": 5, "member": true, "timeoutUntil": null }
```

- member: 두 클럽 중 하나의 클럽장이나 운영진이면 true (PRD v2 BR-52).
- 없거나 풀린 연합이면 404 ALLIANCE_NOT_FOUND. Nest는 닫힌 방으로 본다. 본문이 ALLIANCE_NOT_FOUND가 아닌 404는 실패로 보고 방을 닫지 않는다.

### GET /internal/v1/alliances/{allianceId}/summary

```json
{
  "allianceId": 5,
  "clubs": [
    { "clubId": 15, "name": "북구 셔틀콕", "imageUrl": null },
    { "clubId": 22, "name": "광산 스매시", "imageUrl": null }
  ]
}
```

- 없거나 풀린 연합이면 404 ALLIANCE_NOT_FOUND.

### POST /internal/v1/moderation/chat-messages

요청

```json
{
  "messages": [
    { "messageId": 5021, "roomType": "GROUP", "userId": 7, "content": "내일 봬요!", "createdAt": "2026-12-12T21:00:00+09:00" },
    { "messageId": 5022, "roomType": "CLUB", "userId": 12, "content": "검사할 메시지 원문", "createdAt": "2026-12-12T21:00:05+09:00" }
  ]
}
```

응답 200

```json
{
  "results": [
    { "messageId": 5021, "flagged": false, "categories": [] },
    { "messageId": 5022, "flagged": true, "categories": ["INSULT"] }
  ]
}
```

- messages는 1~20개. 오래된 메시지부터 넣는다. 다른 방의 메시지를 같이 넣어도 된다. 결과는 요청한 메시지마다 하나씩 준다.
- roomType은 GROUP, CLUB, ALLIANCE만 된다. DIRECT가 있으면 INVALID_REQUEST (400)이고 하나도 검사하지 않는다 (PRD v2 BR-77).
- Spring이 AI를 부르고, 걸린 횟수, 타임아웃, 알림, 원문 30일 보관까지 처리한다. 세는 방법은 11. AI 검사·타임아웃에 있다. Nest는 flagged인 메시지를 가리기만 한다.
- 걸리지 않은 메시지의 원문은 저장하지 않는다. 두 서버 모두 원문을 로그에 남기지 않는다.
- 이미 검사한 messageId가 다시 오면 처음 결과를 그대로 주고 횟수에 넣지 않는다. Nest가 응답을 못 받고 다시 보내도 안전하다.
- AI가 답하지 않으면 MODERATION_UNAVAILABLE (503)이고 하나도 처리하지 않은 것이다. Nest는 메시지를 그대로 두고 나중에 같은 메시지로 다시 부른다.
- Nest는 검사하지 않은 메시지를 DB에 표시해 둔다. 다시 시작해도 밀린 메시지를 이어서 검사한다.

### POST /internal/v1/users/summaries

요청

```json
{ "userIds": [7, 12] }
```

응답

```json
[
  { "userId": 7, "nickname": "셔틀콕", "profileImageUrl": null, "withdrawn": false },
  { "userId": 12, "nickname": "스매시", "profileImageUrl": null, "withdrawn": false }
]
```

### POST /internal/v1/notifications

요청

```json
{ "userId": 12, "type": "MESSAGE_REQUEST_RECEIVED", "requestId": 501, "actorUserId": 7 }
```

응답 201

```json
{ "notificationId": 950 }
```

- Nest가 메시지 요청을 받았을 때와 수락됐을 때 부른다. type은 MESSAGE_REQUEST_RECEIVED, MESSAGE_REQUEST_ACCEPTED만 받는다 (PRD BR-26).
- 받는 사람이 메시지 요청 알림을 꺼 두었으면 만들지 않고 notificationId를 null로 준다.
- 알림 만들기가 실패해도 메시지 요청 처리는 취소하지 않는다 (PRD BR-26).
