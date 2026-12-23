# 3. 모집글·참가

> Spring 메인 서버 · PostSummary, PostDetail 객체와 공통 값은 상위 페이지 'OWN API 명세서' 참고

| 메서드 | 경로 | 권한 | 설명 |
| --- | --- | --- | --- |
| GET | /v1/posts | 공개 | 목록·검색·필터 |
| GET | /v1/posts/popular | 공개 | 인기 모집글 |
| GET | /v1/posts/following | 회원 | 팔로잉 모집글 (홈) |
| GET | /v1/posts/{postId} | 공개 | 상세 |
| POST | /v1/posts | 회원 | 작성 |
| POST | /v1/posts/images | 회원 | 모집글 사진 올리기 |
| PATCH | /v1/posts/{postId} | 작성자 | 제목·설명·정원·참가 조건·사진 수정 |
| PATCH | /v1/posts/{postId}/schedule | 작성자 | 일정·장소 변경 |
| DELETE | /v1/posts/{postId} | 작성자 | 삭제 (참가자 없을 때) |
| POST | /v1/posts/{postId}/cancel | 작성자 | 모집 취소 (참가자 있을 때) |
| POST | /v1/posts/{postId}/participations | 회원 | 참가 신청 |
| DELETE | /v1/posts/{postId}/participations/me | 참가자 | 참가 취소 |
| GET | /v1/posts/{postId}/participants | 공개 | 참가자 목록 |

---

## GET /v1/posts

쿼리

| 이름 | 설명 |
| --- | --- |
| q | 검색어 (제목, 종목 이름) |
| region | Region (시·군·구 코드). 여러 개는 쉼표로 (12300,12330). 없는 코드가 있으면 INVALID_REQUEST |
| sport | Sport. 여러 개는 쉼표로 |
| dateFrom, dateTo | 2026-12-13 형식, 둘 다 포함. 그 기간에 시작하는 모임. 하루만 보려면 둘을 같게 보낸다. 오늘·이번 주·주말은 앱이 날짜 범위로 바꿔 보낸다 |
| timeSlot | TimeSlot. 여러 개는 쉼표로 |
| level | Level. 그 수준이 참가할 수 있는 모임 (수준 조건이 없는 모임 포함) |
| status | PostStatus 또는 ALL. 기본 OPEN. ALL은 모집 중·모집 완료·종료 전부 (모집 취소는 빼고) |
| sort | LATEST (최신순, 기본), START_SOON (일정순), REMAINING (남은 자리 많은 순), DEADLINE_SOON (마감 임박순, 마감 시간이 가까운 순) |
| page, size | 페이지 번호 방식 |

응답 200: 페이지 응답, content는 PostSummary 배열

```json
{
  "content": [
    {
      "postId": 42,
      "title": "주말 배드민턴 초보 모임",
      "sport": "BADMINTON",
      "sportOther": null,
      "region": "12300",
      "place": "운암동 국민체육센터",
      "startAt": "2026-12-13T14:00:00+09:00",
      "endAt": "2026-12-13T16:00:00+09:00",
      "deadlineAt": "2026-12-13T14:00:00+09:00",
      "deadlineCustom": false,
      "capacity": 6,
      "confirmedCount": 3,
      "status": "OPEN",
      "closedReason": null,
      "conditions": { "levelMin": "ENTRY", "levelMax": "BEGINNER", "gender": null, "ageMin": null, "ageMax": null },
      "thumbnailUrl": null,
      "author": { "userId": 7, "nickname": "셔틀콕", "profileImageUrl": null }
    }
  ],
  "page": 0, "size": 20, "totalElements": 1, "totalPages": 1, "hasNext": false
}
```

- 결과가 없으면 content가 빈 배열이다. 오류가 아니다.
- 차단 관계인 사람의 글은 빼고 준다 (PRD BR-25).

## GET /v1/posts/popular?size=10

응답 200: PostSummary 배열

- 모집 중인 글 중 확정 인원 / 정원 비율이 높은 순 (PRD BR-24a). 비율이 같으면 일정이 가까운 순.
- 로그인했으면 내 활동 지역의 글 중에서 준다. 로그인하지 않았거나 활동 지역이 없으면 전국 글 중에서 준다.
  - 활동 지역에 모집 중인 글이 없으면 다른 지역 글로 채우지 않고 빈 배열이다.
- 차단 관계인 사람의 글은 빼고 준다 (PRD BR-25).
- 없으면 빈 배열. 앱은 홈의 인기 영역을 숨긴다.

## GET /v1/posts/following

쿼리: page, size

응답 200: 페이지 응답, content는 PostSummary 배열

- 내가 팔로우한 사람들의 모집 중인 글을 최신순으로 준다 (PRD BR-27). 홈의 '팔로잉 모집글' 영역에 쓴다.
- 팔로우한 사람이 없거나 글이 없으면 빈 배열이다.

## GET /v1/posts/{postId}

응답 200: PostDetail (PostSummary 필드 전부 + 아래 필드)

```json
{
  "description": "라켓 빌려드려요.",
  "imageUrls": ["https://{s3-host}/post/7_1734400000.jpg"],
  "participants": [
    { "userId": 7, "nickname": "셔틀콕", "profileImageUrl": null, "isAuthor": true },
    { "userId": 12, "nickname": "스매시", "profileImageUrl": null, "isAuthor": false }
  ],
  "myParticipation": "NONE",
  "joinable": { "available": false, "reason": "CONDITION_NOT_MET" },
  "chatRoomId": null,
  "createdAt": "2026-12-02T21:00:00+09:00"
}
```

- imageUrls: 모집글 사진 주소, 최대 3개. 없으면 빈 배열이다. 목록의 thumbnailUrl은 첫 번째 사진이다.
- myParticipation: NONE, CONFIRMED, CANCELLED, AUTHOR. 로그인 안 했으면 null.
- joinable.reason: 참가 신청 에러 코드 중 하나. 앱은 신청 버튼을 끄고 이유를 보여준다.
- chatRoomId: 작성자나 확정 참가자에게만 단체 채팅방 ID를 준다.
- 모집 취소된 글도 status CANCELLED로 조회된다.

에러: POST_NOT_FOUND (404, 삭제된 글 포함)

## POST /v1/posts

요청

```json
{
  "title": "주말 배드민턴 초보 모임",
  "sport": "BADMINTON",
  "sportOther": null,
  "region": "12300",
  "place": "운암동 국민체육센터",
  "startAt": "2026-12-13T14:00:00+09:00",
  "endAt": "2026-12-13T16:00:00+09:00",
  "deadlineAt": null,
  "capacity": 6,
  "conditions": { "levelMin": "ENTRY", "levelMax": "BEGINNER", "gender": null, "ageMin": null, "ageMax": null },
  "imageUrls": ["https://{s3-host}/post/7_1734400000.jpg"],
  "description": "라켓 빌려드려요."
}
```

응답 201: PostDetail

- startAt은 현재 이후, 30일 이내. endAt은 startAt보다 뒤 (PRD BR-03).
- deadlineAt은 startAt 이하. null이면 startAt에 마감된다 (PRD BR-04). 응답의 deadlineCustom이 false가 된다.
- capacity는 작성자 포함 2~50 (PRD BR-01).
- region은 Region(시·군·구 코드) 하나다 (PRD BR-17). 없는 코드면 INVALID_REQUEST.
- sport가 OTHER면 sportOther가 필수다. sportOther는 2~20자 (PRD BR-18).
- conditions: 각 값은 null이면 조건 없음. levelMin ≤ levelMax, ageMin ≤ ageMax. 한쪽만 보내도 된다 (예: ageMin만 = 그 나이 이상). 나이는 모임 날짜 기준 만 나이로 판단한다.
- 제목 40자, 설명 1000자 이하.
- imageUrls는 선택, 최대 3개. 먼저 POST /v1/posts/images로 올리고 받은 주소를 넣는다.
- 저장되면 post.created 이벤트가 나가고 Nest가 단체 채팅방을 만든다 (PRD BR-21).

에러: INVALID_SCHEDULE (400), INVALID_CAPACITY (400), INVALID_CONDITION (400), INVALID_REQUEST (400), TOO_MANY_IMAGES (400)

## POST /v1/posts/images

요청: multipart/form-data, 파일 필드 이름은 file (한 번에 한 장)

응답 201

```json
{ "imageUrl": "https://{s3-host}/post/7_1734400000.jpg" }
```

- jpg·png, 5MB 이하. 프로필 사진처럼 Spring이 받아 AWS S3에 저장하고 주소를 돌려준다.
- 모집글 하나에 최대 3장 (작성·수정 때 imageUrls로 검사).
- 프로필 사진처럼 촬영 위치(EXIF GPS), XMP, IPTC, EXIF 밖의 카메라 전용 정보는 지우고 저장한다.
- 사진 올리기는 사용자당 하루 30번까지다. 프로필 사진(POST /v1/me/profile-image), 클럽 사진(POST /v1/clubs/images)과 합쳐서 세고, 한국 시간 자정에 다시 센다. 넘으면 RATE_LIMITED를 준다.

에러: FILE_TOO_LARGE (413), UNSUPPORTED_FILE_TYPE (415), RATE_LIMITED (429)

## PATCH /v1/posts/{postId}

요청 (보낸 필드만 바뀐다)

```json
{ "capacity": 8 }
```

응답 200: PostDetail

- 바꿀 수 있는 필드: title, description, capacity, conditions, imageUrls. 일정·장소는 /schedule을 쓴다.
- capacity는 현재 확정 인원 이상 (PRD BR-06). 늘려서 자리가 생기면 마감 전일 때 OPEN, 정원 = 확정 인원이 되면 CLOSED (CAPACITY).
- 참가 조건을 바꿔도 이미 확정된 참가자는 그대로 둔다. 바뀐 조건은 새로 신청하는 사람부터 적용한다.
- 종료되거나 취소된 글은 바꿀 수 없다.

에러: NOT_POST_AUTHOR (403), CAPACITY_BELOW_CONFIRMED (409), POST_NOT_EDITABLE (409), INVALID_CONDITION (400), TOO_MANY_IMAGES (400)

## PATCH /v1/posts/{postId}/schedule

요청

```json
{
  "startAt": "2026-12-14T14:00:00+09:00",
  "endAt": "2026-12-14T16:00:00+09:00",
  "deadlineAt": "2026-12-14T12:00:00+09:00",
  "region": "12300",
  "place": "운암동 국민체육센터",
  "reopen": null
}
```

응답 200

```json
{ "post": { "postId": 42, "status": "OPEN", "closedReason": null }, "reopened": false }
```

(post는 실제로는 PostDetail 전체)

- 모임이 종료되기 전까지 바꿀 수 있다 (PRD BR-05).
- startAt을 바꿀 때만 '현재 이후, 30일 이내'를 검사한다.
- region은 Region(시·군·구 코드) 하나다. 없는 코드면 INVALID_REQUEST.
- 마감 시간이 지나 닫힌 글 (CLOSED + DEADLINE)이 새 마감 시간으로 다시 미래가 되고 자리가 남으면 reopen (true/false)이 필요하다. 안 보내면 REOPEN_DECISION_REQUIRED를 주고, 앱은 작성자에게 재모집할지 물어본 뒤 다시 보낸다.
- 새 마감 시간이 이미 지났으면 CLOSED (DEADLINE)가 된다.
- 확정 참가자에게 SCHEDULE_CHANGED 알림을 보낸다.

에러: NOT_POST_AUTHOR (403), POST_NOT_EDITABLE (409), INVALID_SCHEDULE (400), REOPEN_DECISION_REQUIRED (409), INVALID_REQUEST (400)

## DELETE /v1/posts/{postId}

응답 204

- 모임 시작 전이고 참가자가 없을 때만 된다. DB에서 실제로 지운다 (PRD BR-07).
- post.deleted 이벤트가 나가고 단체 채팅방도 지워진다.

에러: NOT_POST_AUTHOR (403), POST_HAS_PARTICIPANTS (409), POST_ALREADY_STARTED (409)

## POST /v1/posts/{postId}/cancel

요청

```json
{ "reason": "비가 와서 취소해요" }
```

응답 200: PostDetail (status CANCELLED)

- 모임 시작 전이고 참가자가 있을 때 쓴다 (PRD BR-07).
- 확정 참가자에게 POST_CANCELLED 알림 (reason 포함), post.cancelled 이벤트로 단체 채팅방이 닫힌다.
- reason은 선택, 100자 이하.

에러: NOT_POST_AUTHOR (403), POST_HAS_NO_PARTICIPANTS (409), POST_ALREADY_STARTED (409), POST_NOT_EDITABLE (409)

## POST /v1/posts/{postId}/participations

요청 본문 없음

응답 201

```json
{
  "participationId": 301,
  "status": "CONFIRMED",
  "post": { "postId": 42, "status": "OPEN", "closedReason": null, "confirmedCount": 4, "capacity": 6 },
  "chatRoomId": 88
}
```

- PRD BR-09 순서로 검증하고 통과하면 바로 확정한다. 동시에 신청해도 정원을 넘지 않는다 (BR-09a).
- 이미 확정된 사람이 다시 요청하면 200과 기존 참가 정보를 준다. 재시도해도 안전하다.
- 취소했던 사람도 마감 전이고 자리가 있으면 다시 신청할 수 있다 (BR-12).
- 확정되면 participation.confirmed 이벤트 (단체 채팅방 입장), PARTICIPATION_CONFIRMED 알림 (작성자에게).
- 이 확정으로 정원이 다 차서 CLOSED가 되면 작성자에게 POST_CLOSED 알림도 보낸다.

조건이 안 맞을 때 응답 403

```json
{
  "code": "CONDITION_NOT_MET",
  "message": "참가 조건에 맞지 않아요.",
  "details": [ { "field": "level", "reason": "OUT_OF_RANGE" } ]
}
```

에러: POST_NOT_FOUND (404), POST_NOT_OPEN (409), DEADLINE_PASSED (409), OWN_POST (409), CONDITION_NOT_MET (403), LEVEL_NOT_SET (409, 앱은 그 종목 수준을 입력받아 저장한 뒤 다시 신청), CAPACITY_FULL (409), BLOCKED_USER (403, 작성자와 차단 관계)

## DELETE /v1/posts/{postId}/participations/me

응답 200

```json
{
  "status": "CANCELLED",
  "post": { "postId": 42, "status": "OPEN", "closedReason": null, "confirmedCount": 3, "capacity": 6 }
}
```

- 마감 시간 전까지만 된다 (PRD BR-11). 정원 때문에 닫힌 글이면 다시 OPEN이 된다 (BR-12).
- 이미 취소된 상태면 200과 현재 상태를 준다.
- participation.cancelled 이벤트로 단체 채팅방에서 나간다.
- 작성자에게 PARTICIPATION_CANCELLED 알림을 보낸다.

에러: NOT_PARTICIPATING (404), CANCEL_DEADLINE_PASSED (409)

## GET /v1/posts/{postId}/participants

응답 200

```json
[
  { "userId": 7, "nickname": "셔틀콕", "profileImageUrl": null, "isAuthor": true },
  { "userId": 12, "nickname": "스매시", "profileImageUrl": null, "isAuthor": false }
]
```

- 작성자와 확정 참가자만, 최소 정보만 준다 (PRD FR-JOIN-06).
