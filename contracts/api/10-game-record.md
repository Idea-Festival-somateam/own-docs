# 10. 출석·활약 평가

> Spring 메인 서버 · 공통 규칙과 공통 값은 상위 페이지 'OWN API 명세서' 참고 · 기준 문서: `PRD-v2-club.md` (팀 합의 전 초안). 아래의 'PRD v2 BR-n'은 그 문서의 규칙이다.

끝난 클럽 모집글에 남기는 출석, 활약 평가, MVP 투표, 댓글을 다룬다. 댓글 AI 검사와 타임아웃의 규칙은 11. AI 검사·타임아웃에 있다.

| 메서드 | 경로 | 권한 | 설명 |
| --- | --- | --- | --- |
| GET | /v1/posts/{postId}/attendance | 경기 참가자·클럽 멤버 | 출석 보기 |
| POST | /v1/posts/{postId}/attendance/qr | 방장(작성자) | 출석 QR 만들기 |
| POST | /v1/posts/{postId}/attendance/check-in | 확정 참가자 | QR 찍기 |
| POST | /v1/posts/{postId}/attendance/host-absent | 확정 참가자 | 방장이 안 왔어요 |
| PUT | /v1/posts/{postId}/attendance | 출석 기록 담당 | 출석 기록·수정 |
| PUT | /v1/posts/{postId}/attendance/deputy | 클럽장 | 대리인 지정·변경 |
| DELETE | /v1/posts/{postId}/attendance/deputy | 클럽장 | 대리인 해제 |
| GET | /v1/posts/{postId}/reviews | 출석한 참가자 | 평가할 사람과 내가 남긴 평가 |
| PUT | /v1/posts/{postId}/reviews/{userId} | 출석한 참가자 | 한 사람 평가하기·고치기 |
| DELETE | /v1/posts/{postId}/reviews/{userId}/comment | 회원 | 내가 쓴 댓글 지우기 |
| PUT | /v1/posts/{postId}/mvp-vote | 출석한 참가자 | MVP 투표·변경·취소 |
| GET | /v1/posts/{postId}/results | 경기 참가자·클럽 멤버 | 경기 결과 |

## 공통 규칙

- 경기 참가자는 작성자와 확정 참가자를 합친 말이다. 클럽을 떠난 작성자도 들어간다 (PRD v2 BR-113).
- 출석한 참가자는 출석 상태가 PRESENT나 LATE인 경기 참가자다.
- 출석 기록 담당은 클럽장이 경기 참가자면 클럽장, 아니면 대리인이다 (PRD v2 BR-42, BR-54). 서버가 요청마다 지금 역할과 참가로 다시 확인한다.
- 클럽장이 경기 참가자가 아니고 대리인도 없으면 기록할 사람이 없다. 기한이 지나면 전원 출석이 된다.
- 개인 모집글과 모집 취소된 글에는 기록이 없다. NO_GAME_RECORD (409).
- 없거나 삭제된 글이면 POST_NOT_FOUND (404).
- '경기 참가자·클럽 멤버' API를 다른 사람이 부르면 NOT_CLUB_MEMBER (403).

### 시간

| 단계 | 언제 | 할 수 있는 일 |
| --- | --- | --- |
| 모임이 끝나기 전 | endAt 전 | 대리인 지정·해제 |
| 출석 기록 | endAt부터 48시간 (PRD v2 BR-55) | 출석 기록·수정, 대리인 지정·해제 |
| 평가 | 출석을 처음 저장한 때부터 48시간 (PRD v2 BR-59, BR-62) | 평가, MVP 투표, 댓글 |
| 결과 | 평가가 끝난 뒤 | 결과 보기, 내 댓글 지우기 |

- 출석 기록 기한까지 저장하지 않으면 서버가 전원을 PRESENT로 처리하고, 그때 평가를 연다 (PRD v2 BR-56).
- 출석을 다시 저장해도 평가 기한은 바뀌지 않는다.
- 출석 기록 기한이나 평가 기한이 남은 모임이 있으면 클럽을 해체할 수 없다. CLUB_HAS_OPEN_RECORDS (PRD v2 BR-47).

---

## QR 출석 (2026-12-28)

> 아래 규칙이 이 문서와 PRD v2의 출석 설명 중 어긋나는 부분보다 우선한다. 특히 BR-56(기록하지 않으면 전원 출석)과 '개인 모집글에는 기록이 없다'는 더 이상 적용하지 않는다.

- 출석은 개인 모집글과 클럽 모집글 모두에 있고, 방장(작성자)의 QR을 찍어야 인정된다.
- 방장은 시작 30분 전부터 종료 전까지, 모임 좌표에서 300m 안에 있을 때 QR을 만든다. 좌표 없이 쓴 글은 거리를 보지 않는다. QR을 만들면 방장은 PRESENT다.
- 모임이 끝나면 찍지 않은 참가자는 NO_SHOW가 되고 autoRecorded가 true다. 종료 48시간 안에는 방장(클럽 모집글은 클럽장·대리인)이 PUT으로 고칠 수 있다. QR을 만들지 않은 모임은 고칠 수 없고 기록도 없다.
- 시작 15분 뒤까지 QR이 없으면 참가자가 '방장이 안 왔어요'를 누를 수 있다 (종료 48시간까지). 방장을 뺀 참가자의 절반 이상(올림)이 누르면 방장은 NO_SHOW, 누른 사람은 PRESENT가 된다. 그 뒤에는 QR을 만들 수 없다. 누르지 않은 사람은 기록이 없다.
- 시작 전에 시간이나 장소를 바꾸면 만들어 둔 QR과 그 출석은 지워진다.
- 개인 모집글의 출석 보기는 참가자만 한다 (FORBIDDEN). 평가·대리인은 클럽 모집글에만 있다.
- 모집글 쓰기와 일정 변경 요청에 latitude, longitude(선택)가 더해졌다.

QR 만들기 요청 `{ "latitude": 35.17, "longitude": 126.91 }`, 응답 `{ "token": "…", "expiresAt": "…+09:00" }`.
QR 그림에 담는 글자는 `own-attendance:{postId}:{token}`이다. 찍기 요청은 `{ "token": "…" }`, 신고는 본문이 없다. 둘의 응답은 출석 보기와 같다.

출석 보기 응답에는 `qr`이 더해졌다: opened, hostAbsent, canOpen, canCheckIn, canReportHostAbsent, reported, reportCount, reportsNeeded, myStatus, opensAt, reportableAt, hasLocation.

---

## GET /v1/posts/{postId}/attendance

응답 200

```json
{
  "postId": 42,
  "recordDeadlineAt": "2026-12-15T16:00:00+09:00",
  "recordedAt": "2026-12-13T18:00:00+09:00",
  "autoRecorded": false,
  "canRecord": true,
  "canSetDeputy": false,
  "deputy": null,
  "participants": [
    { "userId": 7, "nickname": "셔틀콕", "profileImageUrl": null, "isAuthor": true, "status": "PRESENT", "deputyCandidate": null },
    { "userId": 12, "nickname": "스매시", "profileImageUrl": null, "isAuthor": false, "status": "NO_SHOW", "deputyCandidate": null }
  ]
}
```

- status: AttendanceStatus. 아직 기록하지 않았으면 전부 null이고 recordedAt도 null이다.
- recordedAt: 처음 저장한 시간. 전원 출석 처리됐으면 그 시간이고 autoRecorded가 true다.
- canRecord: 내가 지금 출석을 기록하거나 고칠 수 있는지. 담당이고 기한 안이면 true.
- canSetDeputy: 내가 지금 대리인을 정할 수 있는지. 클럽장이고, 경기 참가자가 아니고, 기한 안이면 true.
- deputy: { userId, nickname, profileImageUrl }. 없으면 null.
- deputyCandidate: 대리인으로 정할 수 있는 사람인지. canSetDeputy가 true일 때만 값이 있고 아니면 null이다.
- 모임이 끝나기 전에도 볼 수 있다. 대리인을 미리 정할 때 쓴다.

에러: NOT_CLUB_MEMBER (403), NO_GAME_RECORD (409)

## PUT /v1/posts/{postId}/attendance

요청 (경기 참가자 전원을 보낸다. 자기 자신도 넣는다)

```json
{
  "records": [
    { "userId": 7, "status": "PRESENT" },
    { "userId": 12, "status": "NO_SHOW" }
  ]
}
```

응답 200: GET /v1/posts/{postId}/attendance 와 같다.

- 빠진 사람, 참가자가 아닌 사람, 두 번 들어간 사람이 있으면 INVALID_REQUEST. 하나도 저장하지 않는다.
- 처음 저장하면 평가가 열리고, 출석한 참가자에게 REVIEW_OPENED 알림이 간다.
- 새로 NO_SHOW가 된 사람에게 ATTENDANCE_NO_SHOW 알림이 간다. 고칠 수 있는 기한을 같이 알린다.
- 평가가 열린 뒤 EXCUSED나 NO_SHOW로 고치면 그 사람이 한 평가·투표·댓글과 받은 평가·투표를 뺀다. 받은 댓글은 남는다 (PRD v2 BR-59, BR-64). 다시 PRESENT나 LATE로 고치면 돌아온다.
- 평가가 열린 뒤 PRESENT나 LATE로 고치면 그 사람도 남은 기한 동안 평가할 수 있다.
- 저장하면 프로필의 출석률에 바로 반영된다. 고치면 다시 계산한다.

에러: NOT_ATTENDANCE_RECORDER (403), POST_NOT_ENDED (409), ATTENDANCE_DEADLINE_PASSED (409), INVALID_REQUEST (400), NO_GAME_RECORD (409)

## PUT /v1/posts/{postId}/attendance/deputy

요청

```json
{ "userId": 12 }
```

응답 200: GET /v1/posts/{postId}/attendance 와 같다.

- 클럽장이 경기 참가자가 아닐 때만 정할 수 있다 (PRD v2 BR-54). 참가자면 LEADER_IS_PARTICIPANT.
- 대리인은 경기 참가자 중 클럽 멤버 한 명이다. 아니면 INVALID_DEPUTY.
- 이미 대리인이 있으면 바뀐다. 같은 사람이면 그대로 200이고 알림은 다시 가지 않는다.
- 대리인이 참가를 취소하거나 클럽을 떠나거나, 클럽장이 그 모임에 참가하면 대리인은 없어진다.
- 새 대리인과 해제된 대리인에게 CLUB_ROLE_CHANGED 알림이 간다.

에러: NOT_CLUB_LEADER (403), LEADER_IS_PARTICIPANT (409), INVALID_DEPUTY (400), ATTENDANCE_DEADLINE_PASSED (409), NO_GAME_RECORD (409)

## DELETE /v1/posts/{postId}/attendance/deputy

응답 200: GET /v1/posts/{postId}/attendance 와 같다.

- 대리인이 없어도 200이다.
- 이미 저장한 출석은 그대로다.

에러: NOT_CLUB_LEADER (403), ATTENDANCE_DEADLINE_PASSED (409), NO_GAME_RECORD (409)

---

## GET /v1/posts/{postId}/reviews

응답 200

```json
{
  "postId": 42,
  "sport": "BADMINTON",
  "sportOther": null,
  "openedAt": "2026-12-13T18:00:00+09:00",
  "deadlineAt": "2026-12-15T18:00:00+09:00",
  "open": true,
  "mvpVoteUserId": 7,
  "targets": [
    {
      "userId": 7,
      "nickname": "셔틀콕",
      "profileImageUrl": null,
      "attendance": "PRESENT",
      "ownLevel": "BEGINNER",
      "review": { "levelComparison": "HIGHER", "performance": 5, "comment": "수비가 좋았어요." }
    },
    {
      "userId": 15,
      "nickname": "백핸드",
      "profileImageUrl": null,
      "attendance": "NO_SHOW",
      "ownLevel": "ENTRY",
      "review": null
    }
  ]
}
```

- 출석한 참가자만 부를 수 있다. 아니면 NOT_ATTENDED.
- targets에는 나와 차단 관계인 사람이 없다 (PRD v2 BR-58, BR-39).
- attendance가 EXCUSED나 NO_SHOW인 사람에게는 댓글만 남길 수 있다 (PRD v2 BR-64).
- ownLevel: 상대의 그 종목 OWN 등급 (Level). 기타 종목이거나 상대가 그 종목의 수준도 AI 영상 등급도 없으면 null이고, 수준 비교를 하지 않는다 (PRD v2 BR-31, BR-103).
- review: 내가 남긴 평가. 없으면 null. mvpVoteUserId는 내가 투표한 사람이고 없으면 null.
- open: 지금 평가할 수 있는지. 기한이 지나도 이 API는 볼 수 있다. 내 댓글을 지울 때 쓴다.

에러: NOT_ATTENDED (403), REVIEW_NOT_OPEN (409), NO_GAME_RECORD (409)

## PUT /v1/posts/{postId}/reviews/{userId}

요청 (전체를 덮어쓴다)

```json
{ "levelComparison": "HIGHER", "performance": 5, "comment": "수비가 좋았어요." }
```

응답 200: GET /v1/posts/{postId}/reviews 의 targets 항목 하나

- 항목마다 null이면 남기지 않는다 (PRD v2 BR-63). 전부 null이면 그 사람에게 남긴 평가를 지운다.
- levelComparison: LevelComparison. 상대의 OWN 등급과 비교한 실제 실력이다. 상대의 ownLevel이 null인데 보내면 INVALID_REQUEST.
- performance: 1~5 정수.
- comment: 100자 이하 (PRD v2 BR-72). 앞뒤 공백을 뺀 뒤 비었으면 null로 본다.
  - 새로 쓰거나 고친 댓글은 저장하기 전에 AI가 검사한다 (PRD v2 BR-74, BR-76). 저장된 댓글과 같으면 다시 검사하지 않는다.
  - 걸리면 CONTENT_FLAGGED다. details에 걸린 항목이 모두 있다. 걸린 횟수에 들어가 경고나 타임아웃을 받는다.
  - AI가 답하지 않으면 MODERATION_UNAVAILABLE이다 (PRD v2 BR-78). 횟수에 넣지 않는다.
  - 타임아웃 중에 댓글을 새로 쓰거나 고치면 USER_TIMED_OUT이다. AI를 부르지 않는다. 이 클럽의 클럽장이 풀어 줬으면 쓸 수 있다 (PRD v2 BR-82).
  - 세 경우 모두 활약도와 수준 비교까지 하나도 저장하지 않는다. 앱은 쓴 내용을 화면에 남겨 두고 고쳐 쓰게 한다. 댓글을 빼고 보내면 나머지는 저장된다.
- 불참한 사람(EXCUSED, NO_SHOW)에게 levelComparison이나 performance를 보내면 REVIEW_TARGET_ABSENT.
- 기한 안에는 몇 번이든 고칠 수 있다.

댓글이 걸렸을 때 응답 400

```json
{
  "code": "CONTENT_FLAGGED",
  "message": "쓸 수 없는 표현이 있어요. 고쳐서 다시 시도해 주세요.",
  "details": [ { "field": "comment", "reason": "INSULT" } ]
}
```

에러: NOT_ATTENDED (403), REVIEW_NOT_OPEN (409), REVIEW_DEADLINE_PASSED (409), CANNOT_REVIEW_SELF (400), REVIEW_TARGET_NOT_FOUND (404), REVIEW_TARGET_ABSENT (409), BLOCKED_USER (403), CONTENT_FLAGGED (400), USER_TIMED_OUT (403), MODERATION_UNAVAILABLE (503), INVALID_REQUEST (400), NO_GAME_RECORD (409)

## DELETE /v1/posts/{postId}/reviews/{userId}/comment

응답 204

- 내가 그 사람에게 쓴 댓글만 지운다. 기한이 지나도 된다 (PRD v2 BR-73). 활약도와 수준 비교는 남는다.
- 쓴 댓글이 없어도 204다.

## PUT /v1/posts/{postId}/mvp-vote

요청

```json
{ "userId": 7 }
```

응답 200

```json
{ "mvpVoteUserId": 7 }
```

- 출석한 참가자가 자기를 뺀 출석한 참가자 1명에게 투표한다 (PRD v2 BR-61, BR-64). 다시 보내면 바뀐다.
- userId가 null이면 투표를 취소한다.

에러: NOT_ATTENDED (403), REVIEW_NOT_OPEN (409), REVIEW_DEADLINE_PASSED (409), CANNOT_REVIEW_SELF (400), REVIEW_TARGET_NOT_FOUND (404), REVIEW_TARGET_ABSENT (409), BLOCKED_USER (403), NO_GAME_RECORD (409)

---

## GET /v1/posts/{postId}/results

응답 200

```json
{
  "postId": 42,
  "finalized": true,
  "reviewDeadlineAt": "2026-12-15T18:00:00+09:00",
  "mvps": [ { "userId": 7, "nickname": "셔틀콕", "profileImageUrl": null } ],
  "participants": [
    {
      "userId": 7,
      "nickname": "셔틀콕",
      "profileImageUrl": null,
      "attendance": "PRESENT",
      "performanceAverage": 4.3,
      "levelComparison": { "higher": 3, "same": 1, "lower": 0 },
      "comments": ["수비가 좋았어요."]
    }
  ]
}
```

- 활약도, 수준 비교, MVP, 댓글은 평가 기한이 끝난 뒤에 보인다 (PRD v2 BR-62).
  - 그 전에는 finalized가 false이고 mvps와 participants가 빈 배열이다. 평가가 아직 열리지 않았으면 reviewDeadlineAt은 null이다.
- mvps: 동점이면 여러 명이다. 아무도 투표하지 않았으면 빈 배열이다 (PRD v2 BR-61).
- performanceAverage: 이 경기에서 받은 활약도의 평균. 소수 첫째 자리까지 반올림한다. 받은 것이 없으면 null.
- levelComparison: 받은 개수. 없으면 셋 다 0이다.
- comments: 클럽 멤버에게는 모두의 댓글을 준다. 클럽 멤버가 아닌 참가자에게는 자기에게 달린 것만 주고, 다른 사람 것은 null이다 (PRD v2 BR-72).
- 평가하거나 투표하거나 댓글을 쓴 사람의 정보는 어떤 응답에도 넣지 않는다 (PRD v2 BR-60). 댓글을 쓴 시간도 주지 않고, 댓글 순서로 쓴 순서를 알 수 없게 한다.

에러: NOT_CLUB_MEMBER (403), NO_GAME_RECORD (409)
