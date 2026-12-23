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
| user.blocked | { blockerId, blockedId } | 둘 사이 1:1 방 전송을 막고 direct:blocked. 둘 사이에 대기 중인 메시지 요청을 지운다 (PRD BR-25) |
| user.unblocked | { blockerId, blockedId } | 차단 때문에 막혔던 1:1 방을 다시 열고 direct:unblocked. 반대쪽 차단이 남아 있으면 그대로 둔다 |
| user.withdrawn | { userId } | (MVP 이후) 그 사용자 표시를 '탈퇴한 사용자'로 |

- 강퇴하면 취소된 모집글마다 participation.cancelled (KICKED)가 나가고, club.left (KICKED)가 한 번 나간다. 시작 전에 확정한 클럽 모집글이 없으면 club.left만 나간다.
- 클럽장 넘기기와 운영진 지정·해제는 방 멤버가 바뀌지 않아서 이벤트를 보내지 않는다.
- Nest는 모르는 type을 기록하지 않고 넘긴다. 그래서 club.* 이벤트를 처리하는 Nest를 Spring보다 먼저 배포한다. 순서가 바뀌면 그 사이에 만든 클럽은 방이 생기지 않는다.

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
| POST | /internal/v1/users/summaries | 메시지에 보낸 사람 정보를 붙일 때 |
| POST | /internal/v1/notifications | 메시지 요청 알림 만들기 (받음, 수락됨) |

### GET /internal/v1/posts/{postId}/chat-membership?userId=12

```json
{
  "postId": 42,
  "postStatus": "OPEN",
  "member": true,
  "role": "PARTICIPANT",
  "readOnly": false,
  "closed": false
}
```

- member: 작성자이거나 확정 참가자면 true. role: AUTHOR, PARTICIPANT, NONE.
- readOnly: 모임 종료. closed: 모집 취소.
- 삭제된 글이면 404 POST_NOT_FOUND.

### GET /internal/v1/direct-chat/permission?userId=12&targetUserId=7

```json
{ "allowed": false, "reason": "BLOCKED" }
```

- 두 사람이 어느 쪽으로든 차단 관계면 false (PRD BR-25).
- reason: BLOCKED, USER_WITHDRAWN

### GET /internal/v1/posts/{postId}/summary

```json
{ "postId": 42, "authorId": 7, "title": "주말 배드민턴 초보 모임", "startAt": "2026-12-13T14:00:00+09:00", "status": "OPEN" }
```

### GET /internal/v1/clubs/{clubId}/chat-membership?userId=12

```json
{ "clubId": 15, "member": true, "role": "MEMBER" }
```

- member: 지금 클럽 멤버면 true. role: ClubRole 또는 NONE.
- 없거나 해체된 클럽이면 404 CLUB_NOT_FOUND. Nest는 닫힌 방으로 본다. 본문이 CLUB_NOT_FOUND가 아닌 404는 설정 문제이므로 실패로 보고 방을 닫지 않는다.

### GET /internal/v1/clubs/{clubId}/summary

```json
{ "clubId": 15, "name": "북구 셔틀콕", "imageUrl": null }
```

- 없거나 해체된 클럽이면 404 CLUB_NOT_FOUND.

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
