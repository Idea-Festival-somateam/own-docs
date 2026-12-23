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
| PATCH | /v1/posts/{postId} | 글 관리자 | 제목·설명·정원·참가 조건·사진 수정 |
| PATCH | /v1/posts/{postId}/schedule | 글 관리자 | 일정·장소 변경 |
| POST | /v1/posts/{postId}/extend | 글 관리자 | 모집 연장 (마감만 미루기) |
| DELETE | /v1/posts/{postId} | 글 관리자 | 삭제 (참가자 없을 때) |
| POST | /v1/posts/{postId}/cancel | 글 관리자 | 모집 취소 (참가자 있을 때) |
| POST | /v1/posts/{postId}/participations | 회원 | 참가 신청 |
| DELETE | /v1/posts/{postId}/participations/me | 참가자 | 참가 취소 |
| GET | /v1/posts/{postId}/participants | 공개 | 참가자 목록 |

---

## 클럽 모집글

기준은 `PRD-v2-club.md`(팀 합의 전 초안)다. 아래의 'PRD v2 BR-n'은 그 문서의 규칙이다.

- 모집글은 개인 이름이나 클럽 이름으로 쓴다 (PRD v2 BR-29). 경로와 객체는 같고, 클럽 모집글은 club과 joinScope에 값이 있다.
- joinScope가 MEMBERS_ONLY면 그 클럽 멤버와 연합 클럽 멤버만 참가할 수 있다 (PRD v2 BR-30, BR-51). 연합은 9. 클럽의 '연합'에 있다.
  - 신청하는 순간의 연합으로 본다. 연합이 풀리면 새로 신청할 수 없고, 이미 확정된 참가는 그대로다 (PRD v2 BR-53).
  - 강퇴된 사람은 연합 클럽 멤버여도 참가할 수 없다.
- MEMBERS_ONLY 글도 목록, 검색, 상세는 누구에게나 보인다. 조건 추천과 AI 챗봇 후보에서는 참가할 수 없는 사람에게 빠진다.
- 강퇴된 사람은 그 클럽의 모집글에 참가할 수 없다. ANYONE 글도 같다. 강퇴 목록에서 풀리면 다시 신청할 수 있다 (PRD v2 BR-46).
- 끝난 뒤의 출석, 활약 평가, MVP, 댓글은 10. 출석·활약 평가에 있다. 클럽 모집글에만 남긴다.
- 인원 부족 알림과 홍보는 12. 홍보에 있다. 개인 모집글에도 쓴다.

### 글 관리자

수정, 일정 변경, 모집 연장, 삭제, 모집 취소를 할 수 있는 사람이다. 홍보는 다르다 (12. 홍보). 서버가 요청마다 지금 역할로 다시 확인한다. 아니면 NOT_POST_AUTHOR (403).

| 글 | 글 관리자 |
| --- | --- |
| 개인 모집글 | 작성자 |
| 클럽 모집글 | 클럽장, 그리고 지금도 운영진인 작성자 (PRD v2 BR-113). 다른 운영진은 안 된다 |
| 해체된 클럽의 글 | 작성자. 끝났거나 취소된 글만 남아 있다 |

- 작성자가 클럽을 나가거나 강퇴되거나 운영진에서 해제되면 클럽장만 관리한다 (PRD v2 BR-113).
  - author는 바뀌지 않는다. 원래 작성자는 participants와 confirmedCount에 그대로 들어가고, 모임 채팅방에 남고, 작성자 알림도 받는다. 강퇴된 작성자도 같다.
- 클럽장을 넘긴 사람은 일반 멤버가 되므로, 자기가 쓴 글도 관리할 수 없다.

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
      "conditions": { "levelMin": "ENTRY", "levelMax": "BEGINNER", "gender": null, "ageMin": null, "ageMax": null, "levelBasis": "SELF", "attendanceRateMin": null },
      "thumbnailUrl": null,
      "author": { "userId": 7, "nickname": "셔틀콕", "profileImageUrl": null },
      "club": null,
      "joinScope": null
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
  "viaAlliance": false,
  "chatRoomId": null,
  "createdAt": "2026-12-02T21:00:00+09:00"
}
```

- imageUrls: 모집글 사진 주소, 최대 3개. 없으면 빈 배열이다. 목록의 thumbnailUrl은 첫 번째 사진이다.
- myParticipation: NONE, CONFIRMED, CANCELLED, AUTHOR. 로그인 안 했으면 null.
- joinable.reason: 참가 신청 에러 코드 중 하나. 앱은 신청 버튼을 끄고 이유를 보여준다.
  - 클럽 모집글이면 CLUB_KICKED, CLUB_MEMBERS_ONLY도 나온다.
  - 로그인 안 했으면 회원에 따라 달라지는 검사(참가 조건, 클럽, 차단)는 하지 않는다. MEMBERS_ONLY 글도 available이 true일 수 있으니 앱은 joinScope를 같이 본다.
- viaAlliance: MEMBERS_ONLY 글인데 내가 그 클럽 멤버는 아니고 연합 클럽 멤버라서 참가할 수 있는 자격이 있으면 true. 그 밖에는 false다. 앱은 연합 클럽이라 참가할 수 있다고 보여준다.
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
  "conditions": { "levelMin": "ENTRY", "levelMax": "BEGINNER", "gender": null, "ageMin": null, "ageMax": null, "levelBasis": "SELF", "attendanceRateMin": null },
  "imageUrls": ["https://{s3-host}/post/7_1734400000.jpg"],
  "description": "라켓 빌려드려요.",
  "clubId": null,
  "joinScope": null
}
```

응답 201: PostDetail

- startAt은 현재 이후, 30일 이내. endAt은 startAt보다 뒤 (PRD BR-03).
- deadlineAt은 startAt 이하. null이면 startAt에 마감된다 (PRD BR-04). 응답의 deadlineCustom이 false가 된다.
- capacity는 작성자 포함 2~50 (PRD BR-01).
- region은 Region(시·군·구 코드) 하나다 (PRD BR-17). 없는 코드면 INVALID_REQUEST.
- sport가 OTHER면 sportOther가 필수다. sportOther는 2~20자 (PRD BR-18).
- conditions: 각 값은 null이면 조건 없음. levelMin ≤ levelMax, ageMin ≤ ageMax. 한쪽만 보내도 된다 (예: ageMin만 = 그 나이 이상). 나이는 모임 날짜 기준 만 나이로 판단한다.
  - levelBasis: 수준 조건을 비교할 기준 (LevelBasis). 보내지 않거나 null이면 SELF다. 기타 종목에는 OWN 등급이 없어서 OWN_LEVEL을 보내면 INVALID_CONDITION (PRD v2 BR-102, BR-106).
  - attendanceRateMin: 50, 70, 90 중 하나. null이면 조건 없음. 다른 값이면 INVALID_CONDITION (PRD v2 BR-69). 개인 모집글과 클럽 모집글 모두 걸 수 있다.
- 제목 40자, 설명 1000자 이하.
- imageUrls는 선택, 최대 3개. 먼저 POST /v1/posts/images로 올리고 받은 주소를 넣는다.
- 저장되면 post.created 이벤트가 나가고 Nest가 단체 채팅방을 만든다 (PRD BR-21).

클럽 모집글은 clubId와 joinScope를 같이 보낸다.

```json
{ "sport": "BADMINTON", "clubId": 15, "joinScope": "MEMBERS_ONLY" }
```

(나머지 필드는 위와 같다)

- 그 클럽의 클럽장과 운영진만 쓸 수 있다 (PRD v2 BR-41). 아니면 NOT_CLUB_STAFF.
- 둘 중 하나만 보내면 INVALID_REQUEST. details는 { "field": "joinScope", "reason": "INVALID" }다. 둘 다 빼거나 null이면 개인 모집글이다.
- sport는 클럽 종목과 같아야 한다. OTHER면 sportOther도 같아야 한다 (PRD v2 BR-31). 다르면 CLUB_SPORT_MISMATCH.
- region은 클럽 지역과 비교하지 않는다. 달라도 된다.
- clubId와 joinScope는 만든 뒤에 바꿀 수 없다.

에러: INVALID_SCHEDULE (400), INVALID_CAPACITY (400), INVALID_CONDITION (400), INVALID_REQUEST (400), TOO_MANY_IMAGES (400), CLUB_NOT_FOUND (404), NOT_CLUB_STAFF (403), CLUB_SPORT_MISMATCH (400)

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

- 바꿀 수 있는 필드: title, description, capacity, conditions, imageUrls. 일정·장소는 /schedule을 쓴다. clubId, joinScope 같은 다른 필드는 보내도 무시한다.
- imageUrls에 이미 그 글에 있던 사진은 누가 올렸든 그대로 둘 수 있다. 새로 넣는 사진은 고치는 사람이 올린 것이어야 한다. 아니면 INVALID_REQUEST.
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
- 확정 참가자에게 SCHEDULE_CHANGED 알림을 보낸다. 클럽장이 다른 사람이 쓴 글을 바꿨으면 작성자에게도 보낸다 (PRD v2 BR-113). 바꾼 본인에게는 보내지 않는다.
- 정원이 차서 닫힌 글(CLOSED + CAPACITY)은 마감 뒤 강퇴로 자리가 비었어도 reopen을 묻지 않는다 (PRD v2 BR-46).

에러: NOT_POST_AUTHOR (403), POST_NOT_EDITABLE (409), INVALID_SCHEDULE (400), REOPEN_DECISION_REQUIRED (409), INVALID_REQUEST (400)

## POST /v1/posts/{postId}/extend

마감만 미룬다 (PRD v2 BR-87). 모임 날짜를 미루려면 PATCH /v1/posts/{postId}/schedule을 쓴다.

요청

```json
{ "deadlineAt": "2026-12-14T13:00:00+09:00" }
```

응답 200: PostDetail

- deadlineAt은 지금 마감 시간보다 뒤이고, 현재 이후이고, startAt 이하다. 아니면 INVALID_SCHEDULE. details의 reason은 DEADLINE_NOT_LATER (지금 마감 시간보다 뒤가 아니거나 이미 지난 시간), DEADLINE_AFTER_START다.
- 마감 시간을 따로 정하지 않은 글(deadlineCustom이 false)은 마감이 이미 시작 시간이라 연장할 수 없다. DEADLINE_NOT_EXTENDABLE. 앱은 날짜 미루기만 보여준다.
- 모집 중(OPEN)인 글과, 마감 시간이 지나 닫힌 글(CLOSED + DEADLINE) 중 아직 시작하지 않은 글만 된다. 정원이 차서 닫힌 글, 종료되거나 취소된 글이면 DEADLINE_NOT_EXTENDABLE.
- 마감 시간이 지나 닫힌 글은 자리가 남으면 다시 OPEN이 된다. 연장은 더 모집하려는 것이므로 재모집할지 따로 묻지 않는다.
- 모임 시간이 바뀌지 않으므로 SCHEDULE_CHANGED 알림을 보내지 않는다.
- 인원 부족 알림이 없어도 언제든 쓸 수 있다 (PRD v2 BR-86). 횟수 제한은 없다.

에러: NOT_POST_AUTHOR (403), DEADLINE_NOT_EXTENDABLE (409), INVALID_SCHEDULE (400), INVALID_REQUEST (400), POST_NOT_FOUND (404)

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
- 확정 참가자에게 POST_CANCELLED 알림 (reason 포함), post.cancelled 이벤트로 단체 채팅방이 닫힌다. 클럽장이 다른 사람이 쓴 글을 취소했으면 작성자에게도 알린다 (PRD v2 BR-113). 취소한 본인에게는 보내지 않는다.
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
- 클럽 모집글은 OWN_POST 다음, 참가 조건 앞에서 CLUB_KICKED, CLUB_MEMBERS_ONLY 순으로 확인한다.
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

- field는 level, gender, age, attendanceRate 중 하나다. 이 순서로 확인하고 처음 어긋난 것 하나를 준다.
- levelBasis가 OWN_LEVEL이면 신청자의 그 종목 OWN 등급으로 비교한다. 본인 수준을 정하지 않았으면 똑같이 LEVEL_NOT_SET이다 (PRD v2 BR-106).
- 출석률이 아직 표시되지 않는 사람(기록 5번 미만)은 attendanceRateMin을 통과한다 (PRD v2 BR-69). 모자라면 field는 attendanceRate, reason은 OUT_OF_RANGE다.

에러: POST_NOT_FOUND (404), POST_NOT_OPEN (409), DEADLINE_PASSED (409), OWN_POST (409), CONDITION_NOT_MET (403), LEVEL_NOT_SET (409, 앱은 그 종목 수준을 입력받아 저장한 뒤 다시 신청), CAPACITY_FULL (409), BLOCKED_USER (403, 작성자와 차단 관계), CLUB_KICKED (403, 강퇴된 클럽의 글), CLUB_MEMBERS_ONLY (403, 멤버만 글인데 그 클럽이나 연합 클럽의 멤버가 아님)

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
- 클럽에서 강퇴되면 서버가 그 클럽 모집글의 확정 참가를 자동으로 취소한다. 9. 클럽의 강퇴를 본다. 스스로 클럽을 나가면 참가는 그대로다 (PRD v2 BR-46).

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
- 모집글 작성자가 부르면 항목마다 attendance가 더 있다. 형식은 상위 페이지의 '경기 기록'과 같다 (PRD v2 BR-67). 다른 사람이 부르면 null이다.
