# 12. 홍보

> Spring 메인 서버 · 공통 규칙과 공통 값은 상위 페이지 'OWN API 명세서' 참고 · 기준 문서: `PRD-v2-club.md` (팀 합의 전 초안). 아래의 'PRD v2 BR-n'은 그 문서의 규칙이다.

인원 부족 알림, 홍보 문구, 홍보 보내기, 자동 홍보를 다룬다. 개인 모집글과 클럽 모집글 모두에 쓴다. 모집 연장은 3. 모집글·참가의 POST /v1/posts/{postId}/extend에 있다.

| 메서드 | 경로 | 권한 | 설명 |
| --- | --- | --- | --- |
| GET | /v1/posts/{postId}/promotion | 홍보 담당 | 홍보 상태와 고를 수 있는 대상 |
| POST | /v1/posts/{postId}/promotion/draft | 홍보 담당 | AI 문구 초안 받기 |
| POST | /v1/posts/{postId}/promotion | 홍보 담당 | 홍보 보내기 |
| PUT | /v1/posts/{postId}/promotion/auto | 홍보 담당 | 자동 홍보 켜기·끄기 |

## 공통 규칙

- 홍보 담당은 개인 모집글이면 작성자, 클럽 모집글이면 그 클럽의 클럽장과 운영진이다 (PRD v2 BR-88). 글 관리자와 다르다. 글을 쓰지 않은 운영진도 홍보할 수 있다.
  - 아니면 개인 모집글은 NOT_POST_AUTHOR (403), 클럽 모집글은 NOT_CLUB_STAFF (403).
- 모집 중(OPEN)인 글만 홍보한다. 아니면 POST_NOT_OPEN (409).
- 모집글 하나로 홍보는 한 번만 보낸다. 자동 홍보와 직접 홍보를 합쳐서 센다 (PRD v2 BR-92). 동시에 요청해도 한 번만 나간다.

### 인원 부족 알림

- 마감 24시간 전에 confirmedCount가 capacity의 절반보다 적으면 작성자에게 POST_SHORTAGE 알림을 보낸다 (PRD v2 BR-86). 딱 절반이면 보내지 않는다.
- 글 하나에 한 번만 보낸다. 마감이나 일정을 미뤄도 다시 보내지 않는다.
- 마감까지 24시간이 남지 않은 채로 쓴 글에는 보내지 않는다. 자동 홍보도 하지 않는다.
- 앱은 알림을 누르면 '기간 연장만', '연장 + 홍보', '그대로'를 보여준다. '연장 + 홍보'는 연장 API와 홍보 API를 차례로 부른다. '그대로'는 부르는 API가 없다.

### 대상 (PromotionAudience)

| 값 | 대상 | 고를 수 있는 글 |
| --- | --- | --- |
| SIMILAR_CLUBS | 같은 종목의 다른 클럽. 그 클럽의 클럽장과 운영진이 받는다 | 개인 모집글, '누구나' 클럽 모집글. 기타 종목은 안 된다 |
| MATCHING_USERS | 활동 지역과 관심 종목이 맞는 개인 (조건 추천과 같은 기준) | 개인 모집글, '누구나' 클럽 모집글. 기타 종목은 안 된다 |
| CLUB_MEMBERS | 그 클럽 멤버 중 아직 참가하지 않은 사람 | 클럽 모집글 |
| FOLLOWERS | 보내는 사람의 팔로워. 자동 홍보면 작성자의 팔로워 | 개인 모집글, '누구나' 클럽 모집글 |

- 대상은 서버가 규칙으로 고른다. AI는 고르지 않는다 (PRD v2 BR-89).
- 개인(MATCHING_USERS, CLUB_MEMBERS, FOLLOWERS)은 합쳐서 30명까지다. 여러 대상에 들어가는 사람도 한 번만 받는다.
  - 조건 추천의 score가 높은 순, 같으면 출석률이 높은 순이다. 출석률이 아직 표시되지 않는 사람은 같은 score의 맨 뒤다.
  - 보내는 사람, 작성자, 이미 참가한 사람, 참가 조건에 맞지 않는 사람, 그 클럽에서 강퇴된 사람, 작성자나 보내는 사람과 차단 관계인 사람은 뺀다.
  - 오늘 추천 모임 알림을 이미 3개 받은 사람과 알림을 끈 사람은 빼고, 다음 순위로 30명을 채운다 (PRD v2 BR-91). 하루는 한국 시간 자정에 바뀐다.
- 클럽(SIMILAR_CLUBS)은 10개까지다. 연합 클럽, 같은 시·군·구, 같은 시·도의 다른 시·군·구 순이다 (PRD v2 BR-88).
  - 종목이 다른 연합 클럽과 자기 클럽은 뺀다. 같은 시·도의 다른 시·군·구는 앞의 클럽으로 10개가 안 될 때만 넣는다.
  - 받는 사람 중 작성자나 보내는 사람과 차단 관계인 사람은 뺀다. 클럽 홍보 알림은 하루 3개에 넣지 않는다.

### 받는 알림

| 받는 사람 | 알림 | 누르면 |
| --- | --- | --- |
| 개인 | PROMOTED_POST (추천 모임) | 모집글 상세 |
| 클럽장, 운영진 | CLUB_PROMOTED (클럽 홍보) | 모집글 상세 |

- 알림의 body가 홍보 문구다. AI가 쓴 문구면 알림의 aiGenerated가 true이고, 앱은 AI가 썼다고 표시한다 (PRD v2 BR-114).
- 클럽 채팅방에 공유할지는 받은 사람이 정한다 (PRD v2 BR-90). 공유하는 API는 따로 없다. 채팅 메시지로 보낸다.

---

## GET /v1/posts/{postId}/promotion

응답 200

```json
{
  "postId": 42,
  "autoEnabled": false,
  "sent": null,
  "audiences": [
    { "type": "SIMILAR_CLUBS", "available": true, "expectedCount": 4 },
    { "type": "MATCHING_USERS", "available": true, "expectedCount": 18 },
    { "type": "CLUB_MEMBERS", "available": false, "expectedCount": 0 },
    { "type": "FOLLOWERS", "available": true, "expectedCount": 6 }
  ]
}
```

- sent: 이미 보냈으면 POST /v1/posts/{postId}/promotion의 응답과 같은 객체, 아니면 null이다. null이 아니면 앱은 다시 보낼 수 없다고 보여준다.
- audiences: 네 가지를 모두 준다. available은 이 글에서 고를 수 있는 대상인지다.
- expectedCount: 그 대상만 골랐을 때 지금 받을 수. 개인은 30, 클럽은 10이 최대다. 참고용이다. 보낼 때 다시 고르므로 달라질 수 있다.
- 모집 중이 아닌 글도 볼 수 있다. 이때 available은 모두 false다.

에러: NOT_POST_AUTHOR (403), NOT_CLUB_STAFF (403), POST_NOT_FOUND (404)

## POST /v1/posts/{postId}/promotion/draft

요청 본문 없음. 응답 200

```json
{ "message": "토요일 오후 2시 운암동에서 배드민턴 치실 분! 초급까지 환영하고 3자리 남았어요.", "aiGenerated": true }
```

- AI는 종목, 일정, 장소, 남은 자리, 참가 조건만 보고 쓴다. 200자 이하다 (PRD v2 BR-94).
- AI가 쓰지 못하면 오류 대신 종목, 날짜, 장소, 남은 자리로 채운 정해진 문구를 준다. 이때 aiGenerated가 false다 (PRD v2 BR-93).
- 몇 번이든 다시 받을 수 있다. 서버는 마지막 초안을 기억해 두고, 보낼 때 고쳤는지 비교한다.
- 저장이나 홍보는 하지 않는다.

에러: NOT_POST_AUTHOR (403), NOT_CLUB_STAFF (403), POST_NOT_OPEN (409), PROMOTION_ALREADY_SENT (409), POST_NOT_FOUND (404)

## POST /v1/posts/{postId}/promotion

요청

```json
{
  "audiences": ["SIMILAR_CLUBS", "MATCHING_USERS"],
  "message": "토요일 오후 2시 운암동에서 배드민턴 치실 분! 초급까지 환영하고 3자리 남았어요."
}
```

응답 201

```json
{
  "sentAt": "2026-12-23T19:00:00+09:00",
  "auto": false,
  "message": "토요일 오후 2시 운암동에서 배드민턴 치실 분! 초급까지 환영하고 3자리 남았어요.",
  "aiGenerated": true,
  "userCount": 18,
  "clubCount": 4
}
```

- audiences: 하나 이상. 이 글에서 고를 수 없는 대상이 있으면 PROMOTION_AUDIENCE_NOT_ALLOWED.
- message: 1~200자. 앞뒤 공백을 뺀 뒤 센다.
  - 마지막 초안과 같으면 검사하지 않고 보낸다. 다르면 AI가 검사한다 (PRD v2 BR-93).
  - 걸리면 CONTENT_FLAGGED, 검사하지 못하면 MODERATION_UNAVAILABLE이고 보내지 않는다. 둘 다 한 번 보낸 것으로 치지 않고, 걸린 횟수(타임아웃)에도 넣지 않는다.
- aiGenerated: AI가 쓴 초안을 고치지 않고 보냈으면 true.
- userCount는 받은 개인 수, clubCount는 받은 클럽 수다.
- 받을 사람과 클럽이 하나도 없으면 PROMOTION_NO_TARGET이다. 한 번 보낸 것으로 치지 않는다.
- 타임아웃 중에도 보낼 수 있다 (PRD v2 BR-80).

에러: NOT_POST_AUTHOR (403), NOT_CLUB_STAFF (403), POST_NOT_OPEN (409), PROMOTION_ALREADY_SENT (409), PROMOTION_AUDIENCE_NOT_ALLOWED (400), PROMOTION_NO_TARGET (409), CONTENT_FLAGGED (400), MODERATION_UNAVAILABLE (503), INVALID_REQUEST (400), POST_NOT_FOUND (404)

## PUT /v1/posts/{postId}/promotion/auto

요청

```json
{ "enabled": true }
```

응답 200: GET /v1/posts/{postId}/promotion 과 같다.

- 처음에는 꺼져 있다. 모집글을 쓴 뒤에 켠다.
- 켜 두면 인원 부족 알림 조건이 될 때 서버가 AI 문구로 바로 보낸다 (PRD v2 BR-93). 확인을 다시 묻지 않는다.
  - 대상은 이 글에서 고를 수 있는 것 전부다.
  - AI가 문구를 쓰지 못하면 정해진 문구로 보낸다.
  - 작성자에게 POST_SHORTAGE와 PROMOTION_SENT 알림이 간다. PROMOTION_SENT의 body에는 보낸 문구와 받은 수가 있다.
  - 받을 사람이 없으면 보내지 않고 PROMOTION_SENT도 보내지 않는다. 나중에 직접 보낼 수 있다.
- 자동 홍보는 마감이나 일정을 미루지 않는다.
- 인원 부족 알림이 이미 나간 뒤에 켜면 자동으로 보내지 않는다. 직접 보낸다.
- 이미 홍보를 보낸 글에서 켜면 PROMOTION_ALREADY_SENT다. 끄는 것은 언제나 된다.

에러: NOT_POST_AUTHOR (403), NOT_CLUB_STAFF (403), POST_NOT_OPEN (409, 켤 때만), PROMOTION_ALREADY_SENT (409, 켤 때만), INVALID_REQUEST (400), POST_NOT_FOUND (404)
