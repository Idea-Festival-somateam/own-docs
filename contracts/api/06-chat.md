# 6. 채팅 (Nest)

> Nest 채팅 서버 (https://{chat-host}) · 인증은 Spring과 같은 Access 토큰 · 에러 형식은 상위 페이지 'OWN API 명세서' 참고

## REST

| 메서드 | 경로 | 권한 | 설명 |
| --- | --- | --- | --- |
| GET | /v1/chat/rooms | 회원 | 내 채팅방 목록 (type으로 모임·클럽·연합·1:1 나눠 보기) |
| GET | /v1/chat/unread-count | 회원 | 전체 안 읽은 메시지 수 (채팅 탭 배지) |
| POST | /v1/chat/message-requests | 회원 | 메시지 요청 보내기 |
| GET | /v1/chat/message-requests/received | 회원 | 받은 요청 목록 (대기 중) |
| GET | /v1/chat/message-requests/received/count | 회원 | 받은 요청 수 (채팅 탭 표시) |
| GET | /v1/chat/message-requests/sent | 회원 | 보낸 요청 목록 (상태 포함) |
| GET | /v1/chat/message-requests/{requestId} | 보낸 사람·받은 사람 | 요청 상세 |
| POST | /v1/chat/message-requests/{requestId}/accept | 받은 사람 | 수락 |
| POST | /v1/chat/message-requests/{requestId}/reject | 받은 사람 | 거절 |
| POST | /v1/chat/rooms/{roomId}/leave | 방 멤버 | 1:1 방 나가기 |
| GET | /v1/chat/rooms/{roomId}/messages | 방 멤버 | 이전 메시지 조회 |

### GET /v1/chat/rooms

쿼리: type (GROUP, CLUB, ALLIANCE, DIRECT, 생략하면 전체), cursor, size

응답 200: 커서 응답

```json
{
  "content": [
    {
      "roomId": 88,
      "type": "GROUP",
      "post": { "postId": 42, "title": "주말 배드민턴 초보 모임", "startAt": "2026-12-13T14:00:00+09:00", "status": "OPEN" },
      "club": null,
      "alliance": null,
      "peer": null,
      "lastMessage": { "messageId": 5021, "content": "내일 봬요!", "senderNickname": "셔틀콕", "hidden": false, "createdAt": "2026-12-12T21:00:00+09:00" },
      "unreadCount": 2,
      "readOnly": false,
      "blocked": false,
      "closed": false,
      "lastActivityAt": "2026-12-12T21:00:00+09:00"
    },
    {
      "roomId": 95,
      "type": "CLUB",
      "post": null,
      "club": { "clubId": 15, "name": "북구 셔틀콕", "imageUrl": null },
      "alliance": null,
      "peer": null,
      "lastMessage": { "messageId": 5090, "content": "이번 주 토요일에 쳐요", "senderNickname": "셔틀콕", "hidden": false, "createdAt": "2026-12-11T20:00:00+09:00" },
      "unreadCount": 1,
      "readOnly": false,
      "blocked": false,
      "closed": false,
      "lastActivityAt": "2026-12-11T20:00:00+09:00"
    },
    {
      "roomId": 91,
      "type": "DIRECT",
      "post": null,
      "club": null,
      "alliance": null,
      "peer": { "userId": 12, "nickname": "스매시", "profileImageUrl": null },
      "lastMessage": { "messageId": 5100, "content": "라켓 빌릴 수 있나요?", "senderNickname": "스매시", "hidden": false, "createdAt": "2026-12-11T18:00:00+09:00" },
      "unreadCount": 0,
      "readOnly": false,
      "blocked": false,
      "closed": false,
      "lastActivityAt": "2026-12-11T18:00:00+09:00"
    }
  ],
  "nextCursor": null,
  "hasNext": false
}
```

- 최근 활동 순.
- 모집이 취소된 모임의 방은 바로 닫히고 목록에서 빠진다. 메시지 원문은 서버에 30일 보관한 뒤 지운다 (PRD BR-21). 종료된 모임의 방은 readOnly가 true.
- CLUB 방은 클럽마다 하나고 클럽 멤버만 쓴다. 가입하면 들어가고, 나가거나 강퇴되면 목록에서 빠지고 이전 기록도 볼 수 없다. 클럽을 해체하면 모집 취소 때처럼 닫히고 목록에서 빠지고, 원문은 30일 뒤 지운다 (PRD v2 BR-49). readOnly, blocked, closed는 늘 false다.
- ALLIANCE 방은 연합마다 하나고 두 클럽의 클럽장과 운영진만 쓴다 (PRD v2 BR-52). 운영진이 되면 들어가고, 운영진에서 빠지거나 클럽을 떠나면 목록에서 빠지고 이전 기록도 볼 수 없다. 연합이 풀리면 닫히고 목록에서 빠지고, 원문은 30일 뒤 지운다 (PRD v2 BR-53). readOnly, blocked, closed는 늘 false다.
  - alliance는 { allianceId, clubs: [ { clubId, name, imageUrl }, { clubId, name, imageUrl } ] }이고 다른 방에서는 null이다. ALLIANCE 방의 post, club, peer는 null이다.
- lastMessage의 hidden이 true면 AI 검사에서 가려진 메시지라 content가 null이다. 앱은 '가려진 메시지'로 보여준다.
- 차단 관계인 두 사람이 같은 클럽 방에 있어도 그대로 대화할 수 있다. 모임 단체 채팅방과 같다.
- DIRECT 방의 blocked가 true면 차단으로 막힌 상태라 보낼 수 없다 (PRD BR-25). 방은 목록에 남고 이전 기록도 계속 볼 수 있다. 차단이 풀리면 다시 false가 된다.
- DIRECT 방의 closed가 true면 상대가 나가서 닫힌 방이라 둘 다 보낼 수 없다. 이전 기록은 계속 볼 수 있다. 나간 사람의 목록에서는 방이 빠진다. 새 메시지 요청이 수락되면 같은 방이 이전 기록과 함께 다시 열린다 (PRD BR-20).

### GET /v1/chat/unread-count

응답 200

```json
{ "total": 5 }
```

- 채팅 메시지 알림은 이 수와 방별 unreadCount로만 보여준다. 알림 목록에는 쌓지 않는다.

### POST /v1/chat/message-requests

요청

```json
{ "receiverId": 12, "content": "안녕하세요! 토요일 배드민턴 모임 보고 연락드려요." }
```

응답 201

```json
{
  "requestId": 501,
  "receiverId": 12,
  "content": "안녕하세요! 토요일 배드민턴 모임 보고 연락드려요.",
  "status": "PENDING",
  "createdAt": "2026-12-17T21:00:00+09:00",
  "expiresAt": "2026-12-24T21:00:00+09:00"
}
```

- 회원 누구에게나 보낼 수 있다. 프로필과 모집글 화면에서 부른다 (PRD BR-20).
- content는 첫 메시지다. 1~1000자이고 꼭 넣는다.
- 7일 동안 수락·거절이 없으면 EXPIRED가 된다. 만료된 뒤에는 다시 보낼 수 있다.
- 거절당한 상대에게는 다시 보낼 수 없다 (REQUEST_REJECTED).
- 두 사람 사이에 열린 1:1 방이 있으면 요청 대신 그 방을 쓴다 (DIRECT_ROOM_EXISTS, details에 roomId). 나가서 닫힌 방이면 요청할 수 있다.
- Nest가 Spring 내부 API로 차단 관계를 확인하고, 받은 사람에게 MESSAGE_REQUEST_RECEIVED 알림을 만들어 달라고 요청한다. 받은 사람에게는 request:received도 보낸다.

에러: CANNOT_REQUEST_SELF (400), USER_NOT_FOUND (404), BLOCKED_USER (403), REQUEST_ALREADY_PENDING (409), REQUEST_REJECTED (409), DIRECT_ROOM_EXISTS (409), MESSAGE_EMPTY (400), MESSAGE_TOO_LONG (400), USER_TIMED_OUT (403)

- 타임아웃 중에는 보낼 수 없다. 받은 요청을 수락하거나 거절하는 것은 된다 (PRD v2 BR-80).

### GET /v1/chat/message-requests/received

쿼리: cursor, size

응답 200: 커서 응답. 대기 중인 요청만, 최신순

```json
{
  "content": [
    {
      "requestId": 501,
      "sender": { "userId": 7, "nickname": "셔틀콕", "profileImageUrl": null },
      "content": "안녕하세요! 토요일 배드민턴 모임 보고 연락드려요.",
      "createdAt": "2026-12-17T21:00:00+09:00",
      "expiresAt": "2026-12-24T21:00:00+09:00"
    }
  ],
  "nextCursor": null,
  "hasNext": false
}
```

### GET /v1/chat/message-requests/received/count

응답 200

```json
{ "count": 3 }
```

- 채팅 탭의 받은 요청 수에 쓴다.

### GET /v1/chat/message-requests/sent

쿼리: cursor, size

응답 200: 커서 응답. 항목은 { requestId, receiver: { userId, nickname, profileImageUrl }, content, status, createdAt, expiresAt }

- status로 대기 중(PENDING), 수락됨(ACCEPTED), 거절됨(REJECTED), 만료(EXPIRED)를 보여준다 (PRD BR-20).

### GET /v1/chat/message-requests/{requestId}

응답 200: 요청 하나. { requestId, sender, receiver, content, status, roomId (수락됐을 때만 값이 있고, 그 밖에는 null), createdAt, expiresAt }

- 보낸 사람과 받은 사람만 볼 수 있다.

에러: REQUEST_NOT_FOUND (404)

### POST /v1/chat/message-requests/{requestId}/accept

응답 200

```json
{ "requestId": 501, "status": "ACCEPTED", "roomId": 91 }
```

- 받은 사람만 할 수 있다. 1:1 방이 열리고 content가 보낸 사람의 메시지로 방의 첫 메시지가 된다.
- 나가서 닫혔던 방이 있으면 같은 방을 이전 기록과 함께 다시 연다.
- 보낸 사람에게 MESSAGE_REQUEST_ACCEPTED 알림과 request:accepted를 보낸다.

에러: REQUEST_NOT_FOUND (404), REQUEST_NOT_PENDING (409, 이미 처리됐거나 만료됨), BLOCKED_USER (403), USER_NOT_FOUND (404, 보낸 사람이 탈퇴함)

### POST /v1/chat/message-requests/{requestId}/reject

응답 200

```json
{ "requestId": 501, "status": "REJECTED" }
```

- 받은 사람만 할 수 있다. 보낸 사람은 같은 상대에게 다시 요청할 수 없다 (PRD BR-20).
- 거절 알림은 보내지 않는다. 보낸 사람의 보낸 요청 목록에 REJECTED로 보인다.

에러: REQUEST_NOT_FOUND (404), REQUEST_NOT_PENDING (409)

### POST /v1/chat/rooms/{roomId}/leave

응답 200

```json
{ "roomId": 91, "closed": true }
```

- 1:1 방만 나갈 수 있다. 모임 채팅방은 참가 취소로, 클럽 채팅방은 클럽 나가기(DELETE /v1/clubs/{clubId}/members/me)로만 나간다. 연합 채팅방은 운영진에서 빠지거나 연합이 풀려야 나간다.
- 한 사람이 나가면 방이 닫히고 둘 다 보낼 수 없다. 상대에게 direct:closed를 보낸다. 다시 대화하려면 새로 요청한다 (PRD BR-20).
- 나간 사람의 채팅방 목록에서는 방이 빠진다. 남은 사람의 목록에는 closed가 true로 남고 이전 기록을 볼 수 있다.

에러: ROOM_NOT_FOUND (404), NOT_ROOM_MEMBER (403), NOT_DIRECT_ROOM (400)

### GET /v1/chat/rooms/{roomId}/messages

쿼리: cursor (생략하면 가장 최근부터), size (기본 50)

응답 200: 커서 응답, 최신순으로 내려주고 다음 커서는 더 오래된 쪽

```json
{
  "content": [
    {
      "messageId": 5021,
      "roomId": 88,
      "clientMessageId": "c1f4e0b2-7a3d-4c55-9d0e-2f6b8a1c9e77",
      "sender": { "userId": 7, "nickname": "셔틀콕", "profileImageUrl": null, "withdrawn": false },
      "content": "내일 봬요!",
      "deleted": false,
      "hidden": false,
      "createdAt": "2026-12-12T21:00:00+09:00"
    },
    {
      "messageId": 5019,
      "roomId": 88,
      "clientMessageId": "8b2d...",
      "sender": { "userId": null, "nickname": "탈퇴한 사용자", "profileImageUrl": null, "withdrawn": true },
      "content": null,
      "deleted": true,
      "hidden": false,
      "createdAt": "2026-12-12T20:50:00+09:00"
    }
  ],
  "nextCursor": "eyJpZCI6NTAxOX0",
  "hasNext": true
}
```

- 삭제된 메시지는 deleted true, content null. 앱은 '삭제된 메시지'로 보여준다. 원문은 서버에만 30일 보관한 뒤 지운다 (PRD BR-22).
- AI 검사에서 걸린 메시지는 hidden true, content null이다. 앱은 '가려진 메시지'로 보여준다 (PRD v2 BR-77). 보낸 사람에게도 가린다. 보낸 사람은 GET /v1/me/moderation에서 원문을 본다. 방에 다시 들어와도 원문은 나오지 않는다.
- deleted와 hidden이 둘 다 true면 앱은 '삭제된 메시지'로 보여준다.
- 탈퇴한 사람의 메시지는 '탈퇴한 사용자'로 준다.
- 참가를 취소한 사람은 단체방 기록을 볼 수 없다 (NOT_ROOM_MEMBER). 클럽에서 나가거나 강퇴된 사람도 클럽 방 기록을 볼 수 없다. 운영진에서 빠진 사람은 연합 방 기록을 볼 수 없다.

에러: ROOM_NOT_FOUND (404), NOT_ROOM_MEMBER (403)

---

## Socket.IO

### 연결

```js
const socket = io("https://{chat-host}/chat", {
  auth: { token: accessToken }
});
```

- 연결할 때 JWT를 검사한다. 실패하면 connect_error의 data가 { code: "UNAUTHORIZED" } 또는 { code: "TOKEN_EXPIRED" }.
- 연결 중에 토큰이 만료되면 서버가 auth:expired를 보내고 연결을 끊는다. 앱은 토큰을 재발급받아 다시 연결한다.
- 다시 연결되면 보고 있던 방에 room:join을 다시 보내고, 끊긴 동안의 메시지는 REST로 받아 채운다.

### 앱 → 서버

모든 이벤트는 ack 콜백으로 결과를 받는다. 실패하면 { "error": { "code": "...", "message": "..." } }.

| 이벤트 | 보내는 데이터 | 성공 ack | 설명 |
| --- | --- | --- | --- |
| room:join | { roomId } | { readOnly, timeoutUntil, members: [ { userId, lastReadMessageId } ] } | 방 화면에 들어옴. Nest가 Spring 내부 API로 최신 권한을 확인 |
| room:leave | { roomId } | {} | 방 화면에서 나감 (방을 나가는 것은 아님) |
| message:send | { roomId, clientMessageId, content } | { message } | 메시지 보내기 |
| message:read | { roomId, lastReadMessageId } | {} | 어디까지 읽었는지 갱신 |
| message:delete | { messageId } | {} | 내 메시지 삭제 |

message:send 예시

```json
{ "roomId": 88, "clientMessageId": "c1f4e0b2-7a3d-4c55-9d0e-2f6b8a1c9e77", "content": "내일 봬요!" }
```

- clientMessageId는 앱이 만드는 UUID다. 같은 값으로 다시 보내면 새로 저장하지 않고 처음 메시지를 돌려준다 (PRD FR-CHAT-07).
- content는 1~1000자, 텍스트만.
- 메시지는 DB 저장이 끝난 뒤에 방 멤버에게 message:new로 보낸다.
- 타임아웃 중이면 USER_TIMED_OUT이다. 단체 채팅과 1:1 채팅 모두 막힌다. 클럽장이 풀어 줬으면 그 클럽 방과 그 클럽 모집글의 방에서는 보낼 수 있다 (PRD v2 BR-80, BR-82).
- 방 화면을 보고 있는 동안 받은 메시지는 앱이 바로 message:read를 보낸다. 그래서 보고 있는 방은 안 읽은 수가 늘지 않는다.

### 서버 → 앱

| 이벤트 | 데이터 | 설명 |
| --- | --- | --- |
| message:new | { message } | 새 메시지 (REST 메시지와 같은 형식) |
| message:deleted | { roomId, messageId } | '삭제된 메시지'로 바꿈 |
| message:hidden | { roomId, messageId } | AI 검사에 걸려 '가려진 메시지'로 바꿈 |
| room:read | { roomId, userId, lastReadMessageId } | 누가 어디까지 읽었는지 |
| room:member-joined | { roomId, user } | 참가 확정, 클럽 가입, 연합 클럽의 운영진 지정으로 들어옴 |
| room:member-left | { roomId, userId } | 참가 취소, 클럽 나가기, 강퇴, 운영진 해제로 나감. 강퇴인지는 알려주지 않는다 |
| room:removed | { roomId, reason } | 내가 방에서 빠짐. reason: PARTICIPATION_CANCELLED, CLUB_LEFT, CLUB_KICKED, ALLIANCE_LEFT |
| room:closed | { roomId, reason } | 방이 닫힘. reason: POST_CANCELLED, POST_DELETED, CLUB_DISBANDED, ALLIANCE_ENDED |
| room:read-only | { roomId, reason } | 읽기 전용이 됨. reason: POST_ENDED |
| direct:blocked | { roomId } | 차단으로 1:1이 막힘 |
| direct:unblocked | { roomId } | 차단이 풀려 다시 보낼 수 있음 |
| direct:closed | { roomId } | 상대가 1:1 방을 나가서 방이 닫힘 |
| request:received | { requestId } | 메시지 요청을 받음 (받은 요청 수 갱신) |
| request:accepted | { requestId, roomId } | 내가 보낸 요청이 수락됨 |
| timeout:changed | {} | 내 타임아웃이 생기거나 클럽에서 풀림 |
| auth:expired | {} | 토큰 만료로 연결을 끊음 |

### 단체 채팅 검사와 타임아웃

- 모임, 클럽, 연합 방의 메시지만 검사한다. 1:1 방의 메시지와 메시지 요청은 검사하지 않고 Spring에도 보내지 않는다 (PRD v2 BR-77).
- 메시지는 바로 message:new로 나가고, Nest가 뒤에서 모아 Spring 내부 API(POST /internal/v1/moderation/chat-messages)로 검사한다. 걸리면 message:hidden을 방 멤버에게 보낸다. 검사 전 잠깐 보일 수 있다.
- AI가 답하지 않으면 그대로 두고, 돌아오면 오래된 메시지부터 검사한다.
- 보낸 사람이 지운 메시지도 검사한다. 지워도 횟수에서 빠지지 않는다.
- room:join ack의 timeoutUntil은 이 방에서 내가 메시지를 보낼 수 없는 끝 시간이다. 보낼 수 있으면 null이다. 앱은 입력창을 막고 남은 시간을 보여준다. 그 시간이 지나면 앱이 스스로 푼다.
- timeout:changed를 받으면 앱은 보고 있던 방에 room:join을 다시 보내 timeoutUntil을 새로 받는다.

### 안 읽은 사람 수

- 메시지마다 '방 멤버 중 lastReadMessageId가 그 메시지보다 작은 사람 수'를 앱이 계산한다. 보낸 사람은 뺀다.
- 처음 값은 room:join ack의 members, 이후는 room:read로 갱신한다.
- 1:1 방은 상대가 읽으면 0이 되어 표시가 사라진다 (PRD BR-22).

### 소켓 에러 코드

NOT_ROOM_MEMBER, ROOM_READ_ONLY, ROOM_CLOSED, DIRECT_BLOCKED, MESSAGE_EMPTY, MESSAGE_TOO_LONG, NOT_MESSAGE_SENDER, USER_TIMED_OUT, UNAUTHORIZED, TOKEN_EXPIRED
