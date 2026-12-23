# 4. 추천·AI

> Spring 메인 서버 · PostSummary 객체와 공통 값은 상위 페이지 'OWN API 명세서' 참고

| 메서드 | 경로 | 권한 | 설명 |
| --- | --- | --- | --- |
| GET | /v1/recommendations | 회원 | 조건 추천 |
| POST | /v1/ai/recommendations | 회원 | AI 챗봇 추천 |

비회원은 추천을 쓸 수 없다 (PRD 3.2).

---

## GET /v1/recommendations

쿼리: sort (SCORE 기본, START_SOON, LATEST), page, size

응답 200: 페이지 응답

```json
{
  "content": [
    {
      "post": { "postId": 42, "title": "주말 배드민턴 초보 모임", "sport": "BADMINTON", "region": "12300", "startAt": "2026-12-13T14:00:00+09:00", "capacity": 6, "confirmedCount": 3, "status": "OPEN" },
      "score": 2,
      "matched": { "level": true, "dayType": true, "timeSlot": false }
    }
  ],
  "page": 0, "size": 20, "totalElements": 1, "totalPages": 1, "hasNext": false
}
```

(post는 실제로는 PostSummary 전체)

- 후보: 내 활동 지역과 관심 종목이 모두 맞는 모집 중인 글 (PRD BR-23).
- 제외: 종목이 기타인 글, 내가 쓴 글, 참가 조건에 안 맞는 글, 차단 관계인 사람의 글, 강퇴된 클럽의 글, 내가 그 클럽이나 연합 클럽의 멤버가 아닌 MEMBERS_ONLY 글 (PRD v2 BR-30, BR-46, BR-51).
- score: 운동 수준, 평일·주말, 시간대 중 맞는 항목 수 (0~3). 같으면 일정이 가까운 순 (PRD BR-23).
- 선호 시간 조합은 나눠서 센다. 모임 날짜가 고른 조합 중 하나의 평일·주말과 같으면 dayType이 맞고, 모임 시작 시각이 고른 조합 중 하나의 시간대에 들어가면 timeSlot이 맞는다. 예: '평일 저녁'만 고른 사람에게 주말 저녁 모임은 timeSlot만 맞는다.
- 수준 조건이 없는 글은 누구나 참가할 수 있으므로 level을 맞은 것으로 본다.
- 결과가 없으면 content가 빈 배열이다. 앱은 조건 바꾸기, 다른 종목, 전체 모집글 보기를 안내한다 (PRD FR-REC-03).

## POST /v1/ai/recommendations

요청

```json
{ "message": "이번 주말에 광주에서 하는 배드민턴 초보 모임 추천해줘" }
```

응답 200

```json
{
  "reply": "이번 주말 북구에 초보 배드민턴 모임이 있어요.",
  "recommendations": [
    {
      "post": { "postId": 42, "title": "주말 배드민턴 초보 모임", "startAt": "2026-12-13T14:00:00+09:00", "status": "OPEN" },
      "reason": "토요일 오후이고 입문~초급 조건이라 잘 맞아요."
    }
  ]
}
```

(post는 실제로는 PostSummary 전체)

- 서버가 먼저 후보를 고른다: 모집 중이고, 차단 관계가 없고, 내가 참가할 수 있는 글 중 최대 20개 (PRD BR-24). 강퇴된 클럽의 글과 내가 그 클럽이나 연합 클럽의 멤버가 아닌 MEMBERS_ONLY 글은 참가할 수 없는 글이다.
  - 내 활동 지역의 글을 일정이 가까운 순으로 먼저 넣고, 20개가 안 되면 다른 지역 글을 일정이 가까운 순으로 채운다.
  - 활동 지역이 없으면 전국 글을 일정이 가까운 순으로 넣는다.
- Claude는 후보 중에서 고르고 이유를 쓴다. 서버는 Claude가 고른 글이 후보 목록에 있는지 확인하고, 없으면 버린다.
- post 내용은 Claude가 쓴 것이 아니라 DB 값이다.
- 추천할 글이 없으면 recommendations가 빈 배열이고 reply로 안내한다.
- 대화 기록은 저장하지 않는다. 요청마다 따로 처리한다.
- message는 500자 이하. 사용 횟수 제한은 없다.

에러: MESSAGE_TOO_LONG (400), AI_TIMEOUT (504), AI_UNAVAILABLE (503)

- Claude 응답이 비었거나 형식이 틀려도 AI_UNAVAILABLE로 준다. 조건 추천으로 대신하지 않는다 (PRD BR-24).
