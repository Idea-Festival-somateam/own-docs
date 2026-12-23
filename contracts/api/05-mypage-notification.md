# 5. 마이페이지·알림

> Spring 메인 서버 · 공통 규칙과 PostSummary 객체는 상위 페이지 'OWN API 명세서' 참고

| 메서드 | 경로 | 권한 | 설명 |
| --- | --- | --- | --- |
| GET | /v1/me/posts | 회원 | 내 모집글 |
| GET | /v1/me/participations | 회원 | 내 참가 모임 |
| GET | /v1/me/activities | 회원 | 활동 내역 |
| GET | /v1/notifications | 회원 | 알림 목록 |
| GET | /v1/notifications/unread-count | 회원 | 안 읽은 알림 수 |
| PATCH | /v1/notifications/{notificationId}/read | 회원 | 알림 하나 읽음 |
| POST | /v1/notifications/read-all | 회원 | 모두 읽음 |
| GET | /v1/me/notification-settings | 회원 | 알림 설정 조회 |
| PUT | /v1/me/notification-settings | 회원 | 알림 설정 변경 |
| POST | /v1/blocks | 회원 | 차단하기 |
| GET | /v1/blocks | 회원 | 차단 목록 |
| DELETE | /v1/blocks/{userId} | 회원 | 차단 해제 |

---

## GET /v1/me/posts

쿼리: status (OPEN, CLOSED, CANCELLED, ENDED, 생략하면 전체), page, size

응답 200: 페이지 응답, content는 PostSummary 배열

## GET /v1/me/participations

쿼리: scope (UPCOMING 기본, PAST, CANCELLED), page, size

- UPCOMING: 확정 상태이고 종료 전인 모임
- PAST: 확정 상태로 끝난 모임
- CANCELLED: 내가 취소했거나 모집이 취소된 모임

응답 200: 페이지 응답

```json
{
  "content": [
    {
      "participationId": 301,
      "status": "CONFIRMED",
      "post": { "postId": 42, "title": "주말 배드민턴 초보 모임", "startAt": "2026-12-13T14:00:00+09:00", "place": "운암동 국민체육센터", "status": "OPEN" },
      "chatRoomId": 88
    }
  ],
  "page": 0, "size": 20, "totalElements": 1, "totalPages": 1, "hasNext": false
}
```

(post는 실제로는 PostSummary 전체)

- chatRoomId: 단체 채팅방으로 들어가는 ID. 참가를 취소했거나 모집이 취소된 모임이면 null.

## GET /v1/me/activities

쿼리: cursor, size

응답 200: 커서 응답

```json
{
  "content": [
    { "activityId": 77, "type": "JOINED", "post": { "postId": 42, "title": "주말 배드민턴 초보 모임", "startAt": "2026-12-13T14:00:00+09:00" }, "occurredAt": "2026-12-02T22:10:00+09:00" },
    { "activityId": 76, "type": "POST_CREATED", "post": { "postId": 40, "title": "평일 저녁 러닝", "startAt": "2026-12-05T19:00:00+09:00" }, "occurredAt": "2026-12-01T20:00:00+09:00" }
  ],
  "nextCursor": "eyJpZCI6NzZ9",
  "hasNext": true
}
```

- type: POST_CREATED, POST_CANCELLED, JOINED, PARTICIPATION_CANCELLED, ENDED
- 최신순. 삭제된 모집글의 내역은 남기지 않는다.

## GET /v1/notifications

쿼리: cursor, size

응답 200: 커서 응답

```json
{
  "content": [
    {
      "notificationId": 900,
      "type": "SCHEDULE_CHANGED",
      "title": "일정이 바뀌었어요",
      "body": "주말 배드민턴 초보 모임이 12/14(일) 14:00로 바뀌었어요.",
      "postId": 42,
      "requestId": null,
      "clubId": null,
      "analysisId": null,
      "aiGenerated": false,
      "read": false,
      "createdAt": "2026-12-02T22:30:00+09:00"
    }
  ],
  "nextCursor": "eyJpZCI6OTAwfQ",
  "hasNext": false
}
```

- type과 받는 사람: PARTICIPATION_CONFIRMED (새 참가자 확정, 작성자), PARTICIPATION_CANCELLED (참가자가 취소하거나 클럽 강퇴로 자동 취소, 작성자), POST_CLOSED (정원이 다 차거나 마감 시간이 돼서 모집 완료, 작성자), SCHEDULE_CHANGED (일정 변경, 확정 참가자. 클럽장이 다른 사람의 글을 바꿨으면 작성자도), POST_CANCELLED (모집 취소, 확정 참가자. 클럽장이 다른 사람의 글을 취소했으면 작성자도), MESSAGE_REQUEST_RECEIVED (메시지 요청을 받음, 받은 사람), MESSAGE_REQUEST_ACCEPTED (보낸 요청이 수락됨, 보낸 사람)
- 클럽 알림의 type과 받는 사람 (PRD v2 BR-108): CLUB_JOIN_REQUESTED (가입 신청이 옴, 클럽장과 운영진), CLUB_JOIN_APPROVED (가입 승인, 신청한 사람), CLUB_JOIN_REJECTED (가입 거절, 신청한 사람), CLUB_KICKED (강퇴, 강퇴된 사람), CLUB_ROLE_CHANGED (클럽장을 넘겨받거나 운영진·대리인으로 지정·해제됨, 본인)
- 경기 기록 알림의 type과 받는 사람 (PRD v2 BR-108): ATTENDANCE_REQUESTED (모임이 끝남. 기한 12시간 전까지 기록하지 않았으면 한 번 더, 출석 기록 담당. 대리인이 없으면 클럽장), ATTENDANCE_NO_SHOW (노쇼로 기록됨, 본인. 고칠 수 있는 기한을 body에 적는다), REVIEW_OPENED (평가가 열림, 출석한 참가자), MVP_SELECTED (평가가 끝나고 MVP로 뽑힘, 본인), OWN_LEVEL_CHANGED (OWN 등급이 오르거나 내림, 본인)
- AI 검사 알림의 type과 받는 사람 (PRD v2 BR-108): MODERATION_WARNED (댓글이나 단체 채팅이 걸려 경고, 본인), USER_TIMED_OUT (타임아웃, 본인. 걸린 항목과 끝나는 시간을 body에 적는다), TIMEOUT_RELEASE_REQUESTED (해제 요청이 옴, 클럽장), TIMEOUT_RELEASE_DECIDED (클럽장이 풀기나 그대로를 고름, 요청한 사람). body에 걸린 글 원문은 넣지 않는다.
- 홍보 알림의 type과 받는 사람 (PRD v2 BR-108): POST_SHORTAGE (마감 24시간 전 인원 부족, 작성자), PROMOTION_SENT (자동 홍보를 보냄, 작성자), PROMOTED_POST (추천 모임, 홍보 대상 개인), CLUB_PROMOTED (클럽 홍보, 대상 클럽의 클럽장과 운영진)
- 연합 알림의 type과 받는 사람 (PRD v2 BR-108): ALLIANCE_REQUESTED (연합 요청이 옴, 상대 클럽장), ALLIANCE_ACCEPTED (보낸 요청이 수락됨, 요청한 클럽의 클럽장), ALLIANCE_ENDED (연합이 풀리거나 상대 클럽이 해체됨, 상대 클럽장)
- 영상 분석 알림의 type과 받는 사람 (PRD v2 BR-108): VIDEO_ANALYSIS_FINISHED (분석이 끝나거나 실패함, 본인)
- 메시지 요청 알림은 postId가 null이고 requestId가 있다. 알림을 누르면 앱은 요청 상세나 1:1 방으로 간다.
- 경기 기록 알림은 postId와 clubId가 있다. 앱은 ATTENDANCE_REQUESTED와 ATTENDANCE_NO_SHOW면 출석 화면으로, REVIEW_OPENED면 평가 화면으로, MVP_SELECTED면 경기 결과로 간다. OWN_LEVEL_CHANGED는 셋 다 null이고 내 프로필로 간다.
- 대리인 지정·해제의 CLUB_ROLE_CHANGED는 postId와 clubId가 있다. 앱은 출석 화면으로 간다.
- MODERATION_WARNED와 USER_TIMED_OUT은 postId, requestId, clubId가 모두 null이다. 앱은 내 타임아웃 화면(GET /v1/me/moderation)으로 간다.
- TIMEOUT_RELEASE_REQUESTED와 TIMEOUT_RELEASE_DECIDED는 clubId가 있다. 앱은 앞의 것이면 그 클럽의 해제 요청 목록으로, 뒤의 것이면 내 타임아웃 화면으로 간다.
- 홍보 알림은 postId가 있다. 앱은 POST_SHORTAGE면 연장과 홍보를 고르는 화면으로, 나머지는 모집글 상세로 간다. CLUB_PROMOTED에는 홍보를 받은 클럽의 clubId도 있다.
- 연합 알림의 clubId는 받는 사람의 클럽이다. 앱은 그 클럽의 연합 화면으로 간다.
- VIDEO_ANALYSIS_FINISHED는 analysisId가 있다. 앱은 분석 결과로 간다. 다른 알림은 analysisId가 null이다.
- aiGenerated: body에 AI가 쓴 문구가 들어 있으면 true. PROMOTED_POST, CLUB_PROMOTED, PROMOTION_SENT에서만 true가 될 수 있다. 앱은 AI가 썼다고 표시한다 (PRD v2 BR-114).
- 그 밖의 클럽 알림은 clubId만 있고 postId와 requestId는 null이다. 알림을 누르면 앱은 CLUB_JOIN_REQUESTED면 가입 신청 목록으로, 나머지는 클럽 상세로 간다. 그 사이에 해체된 클럽이면 CLUB_NOT_FOUND가 온다.
- 최신순.
- 채팅 메시지는 알림 목록에 쌓지 않는다. 채팅 탭의 안 읽은 수로 보여준다 (채팅 페이지의 GET /v1/chat/unread-count). 다른 화면에 있을 때는 앱이 새 메시지를 배너로 띄우고, 알림 설정의 chatBanner로 끌 수 있다.
- MVP는 앱 내 알림만. 푸시는 MVP 이후 (PRD BR-26).

## GET /v1/notifications/unread-count

응답 200

```json
{ "count": 3 }
```

## PATCH /v1/notifications/{notificationId}/read

응답 204

- 본인 알림만 된다. 남의 알림 ID면 NOTIFICATION_NOT_FOUND (404).

## POST /v1/notifications/read-all

응답 204

## GET /v1/me/notification-settings

응답 200

```json
{
  "participationConfirmed": true,
  "scheduleChanged": true,
  "postCancelled": true,
  "participationCancelled": true,
  "postClosed": true,
  "messageRequest": true,
  "chatBanner": true,
  "clubJoinRequest": true,
  "clubJoinResult": true,
  "clubKicked": true,
  "clubRoleChanged": true,
  "attendanceRequested": true,
  "attendanceNoShow": true,
  "gameReview": true,
  "ownLevelChanged": true,
  "moderation": true,
  "timeoutRelease": true,
  "postShortage": true,
  "autoPromotionSent": true,
  "promotedPost": true,
  "clubPromotion": true,
  "alliance": true,
  "videoAnalysis": true
}
```

## PUT /v1/me/notification-settings

요청: 위와 같은 형식. 모든 칸을 보낸다. 응답 200: 바뀐 설정.

- 필수 알림은 끌 수 없다. 필수는 참가 확정(작성자), 일정 변경, 클럽 강퇴(clubKicked), 클럽 역할 변경(clubRoleChanged), 출석 기록 요청(attendanceRequested), 노쇼 기록(attendanceNoShow), 경고와 타임아웃(moderation)이다. 나머지(모집 취소, 참가 취소, 모집 마감, 메시지 요청, 채팅 배너, 클럽 가입 신청, 클럽 가입 결과, 경기 평가와 MVP, OWN 등급 변경, 타임아웃 해제 요청과 결과, 인원 부족, 자동 홍보 보냄, 추천 모임, 클럽 홍보, 클럽 연합, 영상 분석)는 끌 수 있다 (PRD BR-26, PRD v2 BR-108).
- clubJoinRequest는 CLUB_JOIN_REQUESTED, clubJoinResult는 CLUB_JOIN_APPROVED와 CLUB_JOIN_REJECTED를 켜고 끈다.
- gameReview는 REVIEW_OPENED와 MVP_SELECTED, ownLevelChanged는 OWN_LEVEL_CHANGED를 켜고 끈다.
- moderation은 MODERATION_WARNED와 USER_TIMED_OUT, timeoutRelease는 TIMEOUT_RELEASE_REQUESTED와 TIMEOUT_RELEASE_DECIDED의 설정이다.
- postShortage는 POST_SHORTAGE, autoPromotionSent는 PROMOTION_SENT, promotedPost는 PROMOTED_POST, clubPromotion은 CLUB_PROMOTED를 켜고 끈다. promotedPost를 끈 사람은 홍보 대상에서 빠진다 (PRD v2 BR-91).
- alliance는 연합 알림 세 가지, videoAnalysis는 VIDEO_ANALYSIS_FINISHED를 켜고 끈다.
- 필수 알림을 false로 보내면 REQUIRED_NOTIFICATION (400).
- chatBanner는 앱이 쓰는 설정이다. 다른 화면에 있을 때 message:new가 오면 앱 안 배너를 띄울지 정한다. 채팅은 여전히 알림 목록에 쌓지 않는다.

## POST /v1/blocks

요청

```json
{ "userId": 12 }
```

응답 201

```json
{ "userId": 12, "nickname": "스매시", "profileImageUrl": null, "blockedAt": "2026-12-17T21:00:00+09:00" }
```

- 서로의 모집글과 추천에서 숨기고, 상대가 만든 모임에는 참가할 수 없다 (PRD BR-25).
- 서로의 팔로우가 끊기고, 둘 사이에 대기 중인 메시지 요청은 없어진다. 차단 중에는 팔로우와 메시지 요청을 할 수 없다.
- user.blocked 이벤트로 Nest가 둘 사이 1:1 방을 막는다. 방은 목록에 남고 기록은 보이지만 메시지는 보낼 수 없다. 같은 단체 채팅방은 그대로 둔다.
- 이미 차단했으면 같은 결과를 돌려준다.

에러: CANNOT_BLOCK_SELF (400), USER_NOT_FOUND (404)

## GET /v1/blocks

쿼리: cursor, size

응답 200: 커서 응답, content 항목은 POST /v1/blocks 응답과 같다. 최근에 차단한 순.

## DELETE /v1/blocks/{userId}

응답 204

- user.unblocked 이벤트로 Nest가 차단 때문에 막혔던 1:1 방을 다시 열어 바로 대화할 수 있다 (PRD BR-25).
- 차단하지 않은 상대여도 204를 준다.
