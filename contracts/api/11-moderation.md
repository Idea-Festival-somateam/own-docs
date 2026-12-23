# 11. AI 검사·타임아웃

> Spring 메인 서버 · 공통 규칙과 공통 값은 상위 페이지 'OWN API 명세서' 참고 · 기준 문서: `PRD-v2-club.md` (팀 합의 전 초안). 아래의 'PRD v2 BR-n'은 그 문서의 규칙이다.

참가자 댓글과 단체 채팅의 AI 검사, 걸린 횟수, 타임아웃, 해제 요청을 다룬다.

| 메서드 | 경로 | 권한 | 설명 |
| --- | --- | --- | --- |
| GET | /v1/me/moderation | 회원 | 내 걸린 횟수, 타임아웃, 해제 요청 |
| POST | /v1/clubs/{clubId}/timeout-release-requests | 클럽 멤버 | 해제 요청 보내기 |
| GET | /v1/clubs/{clubId}/timeout-release-requests | 클럽장 | 대기 중인 해제 요청 목록 |
| GET | /v1/clubs/{clubId}/timeout-release-requests/{requestId} | 클럽장 | 해제 요청 상세 (걸린 글 원문) |
| POST | /v1/clubs/{clubId}/timeout-release-requests/{requestId}/release | 클럽장 | 풀기 |
| POST | /v1/clubs/{clubId}/timeout-release-requests/{requestId}/keep | 클럽장 | 그대로 |

## 서버가 맡는 일

| 일 | 맡는 서버 |
| --- | --- |
| AI(Claude) 부르기 | Spring. 댓글도 채팅도 Spring만 부른다 |
| 댓글 검사 | Spring. 저장하기 전에 한다 (10. 출석·활약 평가의 PUT /v1/posts/{postId}/reviews/{userId}) |
| 단체 채팅 검사 | Nest가 보낸 메시지를 모아 Spring 내부 API(POST /internal/v1/moderation/chat-messages)에 넘긴다 |
| 걸린 횟수 세기, 타임아웃, 해제 요청 | Spring. 댓글과 채팅을 합쳐서 센다 |
| 걸린 글 원문 30일 보관 | 해제 요청 판단용 원문은 Spring. Nest도 가린 메시지의 원문을 30일 뒤 지운다 |
| 메시지 가리기, 채팅 막기 | Nest. 타임아웃인지는 보낼 때마다 Spring에 확인한다 (7. 서버 간 통신) |
| 입력창 막기, 남은 시간 보여주기 | 앱 |

## 검사 규칙

- 걸리는 항목은 ModerationCategory 네 가지다 (PRD v2 BR-75). 한 글이 여러 항목에 걸릴 수 있다.
- 1:1 채팅은 검사하지 않고 AI에 보내지도 않는다 (PRD v2 BR-77).
- 해제 요청 글은 검사하지 않는다 (PRD v2 BR-83).
- AI에는 검사할 글만 보낸다. 쓴 사람과 받은 사람의 닉네임, userId는 보내지 않는다 (PRD v2 BR-109).
- 검사하는 글의 원문은 두 서버 모두 로그에 남기지 않는다. 알림 글에도 넣지 않는다.

| | 참가자 댓글 | 단체 채팅 (모임, 클럽, 연합) |
| --- | --- | --- |
| 언제 | 저장하기 전. 고칠 때도 다시 | 보낸 뒤 |
| 걸리면 | 저장하지 않고 CONTENT_FLAGGED | 모두에게 '가려진 메시지'로 바뀐다 |
| AI가 답하지 않으면 | 저장하지 않고 MODERATION_UNAVAILABLE. 횟수에 넣지 않는다 | 그대로 두고, AI가 돌아오면 밀린 메시지를 검사한다 |

## 걸린 횟수와 타임아웃

| 걸린 횟수 | 조치 |
| --- | --- |
| 1번째 | 경고 |
| 2번째 | 24시간 타임아웃 |
| 3번째 | 7일 타임아웃 |
| 4번째부터 | 30일 타임아웃 |

- 댓글과 단체 채팅을 합쳐서 센다 (PRD v2 BR-79).
- 한 번의 검사에서 같은 사람의 메시지가 여러 개 걸리면 1번으로 센다. 메시지는 모두 가린다.
- 마지막으로 횟수가 오른 시간보다 먼저 보낸 메시지가 나중에 걸리면 가리기만 하고 횟수에 넣지 않는다. 밀린 메시지를 여러 번에 나눠 검사해도 1번이 된다.
- 마지막으로 걸린 뒤 30일 동안 걸리지 않으면 0이 된다. 타임아웃을 받았으면 끝난 때부터, 경고만 받았으면 경고를 받은 때부터 센다 (PRD v2 BR-81).
- 걸리면 본인에게 MODERATION_WARNED (경고) 또는 USER_TIMED_OUT (타임아웃) 알림이 간다. 필수 알림이다.

### 타임아웃 동안

| 막는 것 | 그대로 할 수 있는 것 |
| --- | --- |
| 참가자 댓글 새로 쓰기와 고치기 | 활약도·수준 비교·MVP 투표, 내 댓글 지우기 |
| 단체 채팅과 1:1 채팅 메시지 보내기 | 채팅 읽기, 내 메시지 지우기 |
| 메시지 요청 보내기 | 받은 메시지 요청 수락·거절 |
| | 모집글 쓰기, 참가 신청, 클럽 가입, 해제 요청 (PRD v2 BR-80, BR-83) |

- 타임아웃을 받으면 user.timeout-changed 이벤트로 Nest가 앱에 알린다. 앱은 채팅 입력창을 막는다.
- 막힌 동작은 USER_TIMED_OUT (403)이다. details에 끝나는 시간이 있다.

```json
{
  "code": "USER_TIMED_OUT",
  "message": "지금은 댓글과 채팅을 쓸 수 없어요.",
  "details": [ { "field": "timeoutUntil", "reason": "2026-12-24T18:00:00+09:00" } ]
}
```

### 클럽 안에서만 풀기

- 클럽장이 풀면 아래 세 곳에서만 다시 쓸 수 있다 (PRD v2 BR-82). 다른 곳은 그대로 막힌다. 연합 채팅방도 그대로 막힌다.
  - 그 클럽 채팅방
  - 그 클럽 모집글의 단체 채팅방
  - 그 클럽 모임의 참가자 댓글
- 풀어도 걸린 횟수는 줄지 않는다.
- 푼 것은 그 타임아웃 하나에만 쓰인다. 풀린 곳에서 다시 걸려 새 타임아웃을 받으면 거기서도 다시 막힌다.
- 타임아웃 중에 새 타임아웃을 받으면 둘 중 늦게 끝나는 시간까지 막힌다.

---

## GET /v1/me/moderation

응답 200

```json
{
  "strikeCount": 2,
  "strikeResetAt": "2027-01-22T18:00:00+09:00",
  "timeout": {
    "timeoutId": 31,
    "startedAt": "2026-12-23T18:00:00+09:00",
    "until": "2026-12-24T18:00:00+09:00",
    "releasedClubIds": [15],
    "releaseRequests": [
      { "requestId": 81, "clubId": 15, "status": "RELEASED", "createdAt": "2026-12-23T18:10:00+09:00" }
    ]
  },
  "lastFlagged": [
    { "source": "COMMENT", "content": "걸린 글 원문", "categories": ["INSULT"], "flaggedAt": "2026-12-23T18:00:00+09:00" }
  ]
}
```

- strikeCount: 지금 걸린 횟수. 30일이 지나 초기화됐으면 0이다. strikeResetAt은 이대로 걸리지 않으면 0이 되는 시간이고, strikeCount가 0이면 null이다.
- timeout: 지금 걸려 있는 타임아웃. 없으면 null이다.
  - releasedClubIds: 클럽장이 풀어 준 클럽. 없으면 빈 배열.
  - releaseRequests: 이 타임아웃에서 내가 보낸 해제 요청. 앱은 여기에 있는 클럽에는 요청 버튼을 끈다.
- lastFlagged: 마지막으로 횟수가 오른 검사에서 걸린 내 글. 원문을 지웠으면(30일 뒤) 빈 배열이다 (PRD v2 BR-85).
  - source: FlaggedSource. categories: ModerationCategory 배열.

## POST /v1/clubs/{clubId}/timeout-release-requests

요청

```json
{ "message": "화가 나서 심하게 썼어요. 앞으로 조심할게요." }
```

응답 201

```json
{ "requestId": 81, "clubId": 15, "status": "PENDING", "createdAt": "2026-12-23T18:10:00+09:00" }
```

- message: 1~200자. 앞뒤 공백을 뺀 뒤 센다. AI로 검사하지 않는다 (PRD v2 BR-83).
- 타임아웃 한 번에 클럽마다 한 번만 보낼 수 있다. '그대로'로 끝났어도 다시 보낼 수 없다. 새 타임아웃을 받으면 다시 보낼 수 있다.
- 클럽장은 자기 클럽에 요청할 수 없다. CANNOT_TARGET_LEADER.
- 클럽장에게 TIMEOUT_RELEASE_REQUESTED 알림이 간다.

에러: NOT_CLUB_MEMBER (403), NOT_TIMED_OUT (409), RELEASE_REQUEST_ALREADY_SENT (409), CANNOT_TARGET_LEADER (400), INVALID_REQUEST (400), CLUB_NOT_FOUND (404)

## GET /v1/clubs/{clubId}/timeout-release-requests

쿼리: page, size

응답 200: 페이지 응답

```json
{
  "content": [
    {
      "requestId": 81,
      "user": { "userId": 12, "nickname": "스매시", "profileImageUrl": null },
      "message": "화가 나서 심하게 썼어요. 앞으로 조심할게요.",
      "timeoutUntil": "2026-12-24T18:00:00+09:00",
      "createdAt": "2026-12-23T18:10:00+09:00"
    }
  ],
  "page": 0, "size": 20, "totalElements": 1, "totalPages": 1, "hasNext": false
}
```

- 대기 중인 요청만, 먼저 보낸 순.
- 타임아웃이 끝나거나 요청한 사람이 클럽을 떠나면 EXPIRED가 되고 목록에서 빠진다.
- 클럽장이 바뀌면 새 클럽장이 본다. 전 클럽장은 볼 수 없다.

에러: NOT_CLUB_LEADER (403), CLUB_NOT_FOUND (404)

## GET /v1/clubs/{clubId}/timeout-release-requests/{requestId}

응답 200: 목록 항목의 필드 + 아래 필드

```json
{
  "status": "PENDING",
  "flagged": [
    { "source": "GROUP_CHAT", "content": "걸린 글 원문", "categories": ["INSULT", "HATE"], "flaggedAt": "2026-12-23T18:00:00+09:00" }
  ]
}
```

- flagged: 이 타임아웃을 받게 한 글의 원문과 AI가 고른 항목 (PRD v2 BR-83). 다른 클럽이나 모임에서 쓴 글일 수도 있다. 어디에서 썼는지는 주지 않는다.
- 요청을 받은 클럽의 지금 클럽장만 본다 (PRD v2 BR-85). 걸린 지 30일이 지나면 원문을 지우고 빈 배열을 준다.
- 다른 클럽의 requestId면 RELEASE_REQUEST_NOT_FOUND.

에러: NOT_CLUB_LEADER (403), RELEASE_REQUEST_NOT_FOUND (404), CLUB_NOT_FOUND (404)

## POST /v1/clubs/{clubId}/timeout-release-requests/{requestId}/release · /keep

요청 본문 없음. 응답 200

```json
{ "requestId": 81, "status": "RELEASED" }
```

- release는 RELEASED(풀기), keep은 KEPT(그대로)가 된다. 정한 뒤에는 바꿀 수 없다.
- 요청한 사람에게 TIMEOUT_RELEASE_DECIDED 알림이 간다.
- 풀면 user.timeout-changed 이벤트로 Nest가 앱에 알린다.
- 요청한 사람이 그 사이에 클럽장이 됐으면 자기 요청을 처리할 수 없다 (PRD v2 BR-82). CANNOT_TARGET_LEADER.

에러: NOT_CLUB_LEADER (403), RELEASE_REQUEST_NOT_FOUND (404), RELEASE_REQUEST_NOT_PENDING (409, 이미 처리했거나 만료됨), CANNOT_TARGET_LEADER (400), CLUB_NOT_FOUND (404)
