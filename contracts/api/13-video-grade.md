# 13. AI 영상 등급

> Spring 메인 서버 · 공통 규칙과 공통 값은 상위 페이지 'OWN API 명세서' 참고 · 기준 문서: `PRD-v2-club.md` (팀 합의 전 초안), `PRD-v2-video-rubric.md` (동작과 채점 기준표). 아래의 'PRD v2 BR-n'은 그 문서의 규칙이다.

운동 영상에서 뽑은 사진을 AI가 보고 동작별 등급을 매긴다. 영상 파일은 받지 않는다.

| 메서드 | 경로 | 권한 | 설명 |
| --- | --- | --- | --- |
| GET | /v1/ai/video-motions | 공개 | 종목별 동작 목록, 사진 장수와 크기 |
| POST | /v1/ai/video-analyses | 회원 | 사진 보내고 분석 시작 |
| GET | /v1/ai/video-analyses/{analysisId} | 본인 | 분석 상태와 결과 |
| GET | /v1/me/video-grades | 회원 | 내 종목 등급과 동작별 결과 |
| DELETE | /v1/me/video-grades/{motion} | 회원 | 동작 하나의 결과 지우기 |

## 흐름

1. 앱이 GET /v1/ai/video-motions로 동작 목록과 사진 기준을 받는다.
2. 종목과 동작을 고르고 15초 이하 영상을 찍거나 고른다 (PRD v2 BR-96).
3. 처음이면 동의를 받는다 (PRD v2 BR-109).
4. 앱이 영상에서 사진을 같은 간격으로 뽑아 POST /v1/ai/video-analyses로 보낸다. 영상 파일은 휴대폰 밖으로 보내지 않는다.
5. 서버가 분석한다. 앱은 분석 중 화면에서 GET /v1/ai/video-analyses/{analysisId}를 몇 초마다 다시 부른다. 화면을 나가도 분석은 계속되고, 끝나면 VIDEO_ANALYSIS_FINISHED 알림이 간다.

## 공통 규칙

- 분석 횟수 제한은 없다 (PRD v2 BR-97). 사진 올리기 하루 30번 제한에도 넣지 않는다.
- 사진은 분석에만 쓴다. S3에도 AI 회사의 파일 보관 기능(Files API)에도 저장하지 않고 주소도 만들지 않는다. AI에는 사진, 종목, 동작만 보낸다. 성공, 실패, 시간 초과 어느 쪽이든 끝나면 바로 지운다 (PRD v2 BR-101).
- AI는 항목 점수, 확신도, 잘하는 점, 고칠 점만 준다. 등급은 서버가 점수로 정한다.
- 앱은 AI 등급을 보여주는 모든 곳에 "AI 분석은 정확하지 않을 수 있어요. 참고만 해 주세요."를 붙인다 (PRD v2 BR-99). 다른 사람 프로필도 같다.

### 점수와 등급

- 항목은 준비(ready), 동작(motion), 균형(balance), 마무리(finish) 4개이고 1~4점 정수다.
- 동작 등급은 4개 항목의 평균으로, 종목 등급은 동작별 최신 결과 평균의 평균으로 정한다 (PRD v2 BR-98, BR-111). 찍지 않은 동작은 넣지 않는다.

| 평균 점수 | Level |
| --- | --- |
| 1.8 미만 | ENTRY |
| 1.8 이상 2.6 미만 | BEGINNER |
| 2.6 이상 3.3 미만 | INTERMEDIATE |
| 3.3 이상 | ADVANCED |

- 등급은 반올림하지 않은 평균으로 정한다. 응답의 average는 소수 둘째 자리까지 반올림한 값이라, 앱은 average로 등급을 다시 계산하지 않는다.

### OWN 등급과의 관계

- 그 종목의 경기 결과가 하나도 반영되지 않았으면 종목 등급이 OWN 등급(ownLevel)의 시작점이 된다. 새 결과가 나오거나 결과를 지우면 시작점도 바뀐다. 남은 결과가 없으면 본인이 정한 수준으로 돌아간다 (PRD v2 BR-103).
- 경기 결과가 하나라도 반영된 뒤에는 영상 결과가 OWN 등급을 바꾸지 않는다.

### 누가 보나

- 종목 등급과 동작별 등급은 누구나 프로필에서 본다 (sportRecords의 videoGrade, PRD v2 BR-107).
- 항목 점수, 평균, 확신도, 잘하는 점, 고칠 점, 실패한 분석은 본인만 본다.

### 동작 (VideoMotion)

동작의 볼 점은 `PRD-v2-video-rubric.md` 3장에 있다. 기준표를 확인하면서 동작이 바뀔 수 있으므로 앱은 목록을 코드에 넣지 않고 GET /v1/ai/video-motions로 받는다 `[미정 Q-08: 기준표 확인]`.

| 종목 | code | name | angle |
| --- | --- | --- | --- |
| 배드민턴 (BADMINTON) | BADMINTON_HIGH_CLEAR | 하이클리어 | 옆 |
| 배드민턴 (BADMINTON) | BADMINTON_SMASH | 스매시 | 옆 |
| 배드민턴 (BADMINTON) | BADMINTON_HAIRPIN | 헤어핀 | 옆 |
| 배드민턴 (BADMINTON) | BADMINTON_BACKHAND_SHORT_SERVE | 백핸드 쇼트 서브 | 앞 또는 옆 |
| 축구 (SOCCER) | SOCCER_INSIDE_PASS | 인사이드 패스 | 앞 또는 옆 |
| 축구 (SOCCER) | SOCCER_INSTEP_SHOT | 인스텝 슛 | 옆 |
| 축구 (SOCCER) | SOCCER_DRIBBLE | 드리블 | 앞 |
| 축구 (SOCCER) | SOCCER_FIRST_TOUCH | 퍼스트 터치 | 앞 또는 옆 |
| 풋살 (FUTSAL) | FUTSAL_INSIDE_PASS | 인사이드 패스 | 앞 또는 옆 |
| 풋살 (FUTSAL) | FUTSAL_SOLE_CONTROL | 발바닥 컨트롤 | 앞 또는 옆 |
| 풋살 (FUTSAL) | FUTSAL_SHOT | 슛 | 옆 |
| 풋살 (FUTSAL) | FUTSAL_TURN_DRIBBLE | 방향 바꾸며 드리블 | 앞 |
| 농구 (BASKETBALL) | BASKETBALL_JUMP_SHOT | 점프슛 | 옆 |
| 농구 (BASKETBALL) | BASKETBALL_LAYUP | 레이업 | 옆 또는 비스듬히 |
| 농구 (BASKETBALL) | BASKETBALL_DRIBBLE | 드리블 | 앞 |
| 농구 (BASKETBALL) | BASKETBALL_CHEST_PASS | 체스트 패스 | 옆 |
| 야구 (BASEBALL) | BASEBALL_BATTING | 타격 스윙 | 옆 (타자의 가슴 쪽) |
| 야구 (BASEBALL) | BASEBALL_THROW | 던지기 | 옆 |
| 야구 (BASEBALL) | BASEBALL_GROUND_BALL | 땅볼 받기 | 앞 |
| 야구 (BASEBALL) | BASEBALL_PITCHING | 투구 | 옆 |
| 배구 (VOLLEYBALL) | VOLLEYBALL_UNDERHAND_RECEIVE | 언더핸드 리시브 | 옆 |
| 배구 (VOLLEYBALL) | VOLLEYBALL_OVERHAND_TOSS | 오버핸드 토스 | 옆 또는 앞 |
| 배구 (VOLLEYBALL) | VOLLEYBALL_SPIKE | 스파이크 | 옆 |
| 배구 (VOLLEYBALL) | VOLLEYBALL_FLOATER_SERVE | 플로터 서브 | 옆 |
| 탁구 (TABLE_TENNIS) | TABLE_TENNIS_FOREHAND_DRIVE | 포핸드 드라이브 | 앞 비스듬히 |
| 탁구 (TABLE_TENNIS) | TABLE_TENNIS_BACKHAND_DRIVE | 백핸드 드라이브 | 앞 |
| 탁구 (TABLE_TENNIS) | TABLE_TENNIS_CUT | 커트 | 옆 |
| 탁구 (TABLE_TENNIS) | TABLE_TENNIS_SERVE | 서브 | 앞 비스듬히 |
| 테니스 (TENNIS) | TENNIS_FOREHAND | 포핸드 | 옆 또는 뒤 |
| 테니스 (TENNIS) | TENNIS_BACKHAND | 백핸드 | 옆 또는 뒤 |
| 테니스 (TENNIS) | TENNIS_SERVE | 서브 | 옆 또는 뒤 |
| 테니스 (TENNIS) | TENNIS_VOLLEY | 발리 | 앞 또는 옆 |
| 볼링 (BOWLING) | BOWLING_FULL_DELIVERY | 투구 전체 | 옆 |
| 볼링 (BOWLING) | BOWLING_RELEASE | 공 놓기 | 뒤 |
| 러닝 (RUNNING) | RUNNING_EASY_RUN | 편한 속도로 달리기 | 옆 |
| 러닝 (RUNNING) | RUNNING_FAST_RUN | 빠르게 달리기 | 옆 |
| 러닝 (RUNNING) | RUNNING_UPHILL_RUN | 오르막 달리기 | 옆 |
| 자전거 (CYCLING) | CYCLING_FLAT_PEDALING | 평지 페달링 | 옆 |
| 자전거 (CYCLING) | CYCLING_STANDING_CLIMB | 서서 오르기 | 옆 또는 앞 |
| 자전거 (CYCLING) | CYCLING_CORNERING | 코너 돌기 | 앞 비스듬히 |
| 등산 (HIKING) | HIKING_UPHILL_WALK | 오르막 걷기 | 옆 |
| 등산 (HIKING) | HIKING_DOWNHILL_WALK | 내리막 걷기 | 옆 |
| 등산 (HIKING) | HIKING_POLE_USE | 스틱 쓰기 | 옆 |
| 헬스 (FITNESS) | FITNESS_SQUAT | 스쿼트 | 옆 비스듬히 |
| 헬스 (FITNESS) | FITNESS_DEADLIFT | 데드리프트 | 옆 |
| 헬스 (FITNESS) | FITNESS_BENCH_PRESS | 벤치프레스 | 옆 또는 발쪽 비스듬히 |
| 헬스 (FITNESS) | FITNESS_PUSH_UP | 푸시업 | 옆 |
| 헬스 (FITNESS) | FITNESS_PULL_UP | 풀업 | 앞 또는 뒤 |
| 수영 (SWIMMING) | SWIMMING_FREESTYLE | 자유형 | 옆 |
| 수영 (SWIMMING) | SWIMMING_BACKSTROKE | 배영 | 옆 |
| 수영 (SWIMMING) | SWIMMING_BREASTSTROKE | 평영 | 옆 또는 앞 |
| 수영 (SWIMMING) | SWIMMING_BUTTERFLY | 접영 | 옆 또는 앞 |
| 클라이밍 (CLIMBING) | CLIMBING_WALL_CLIMB | 벽 오르기 | 뒤 |
| 클라이밍 (CLIMBING) | CLIMBING_FOOTWORK | 발 딛기와 발 바꾸기 | 뒤 |
| 클라이밍 (CLIMBING) | CLIMBING_OVERHANG | 기울어진 벽 오르기 | 옆 또는 뒤 |

---

## GET /v1/ai/video-motions

응답 200

```json
{
  "maxDurationSeconds": 15,
  "frame": { "minCount": 4, "maxCount": 12, "maxLongSide": 1024, "maxBytes": 1048576 },
  "sports": [
    {
      "sport": "BADMINTON",
      "motions": [
        { "code": "BADMINTON_HIGH_CLEAR", "name": "하이클리어", "angle": "옆" },
        { "code": "BADMINTON_SMASH", "name": "스매시", "angle": "옆" }
      ]
    }
  ]
}
```

(종목과 동작 일부)

- 15개 종목을 준다. 기타(OTHER)는 없다 (PRD v2 BR-95). 순서는 위 표와 같다.
- frame: 앱이 사진을 뽑는 기준이다. 앱은 값을 코드에 넣지 않고 이 응답을 쓴다. 영상으로 시험한 뒤 서버에서만 바꿀 수 있게 하기 위해서다.
  - 영상 처음부터 끝까지 같은 간격으로 maxCount장을 뽑는다. 영상이 짧아 그만큼 뽑을 수 없으면 minCount장까지 줄여도 된다.
  - 긴 변이 maxLongSide(px)보다 크면 비율을 지켜 줄인다. 한 장은 maxBytes(1MB) 이하다.

## POST /v1/ai/video-analyses

요청: multipart/form-data

| 필드 | 설명 |
| --- | --- |
| sport | Sport |
| motion | VideoMotion code. 그 종목의 동작이어야 한다 |
| consent | true. 처음 분석할 때 동의했다는 뜻이다. 이미 동의했으면 빼도 된다 |
| frames | 사진 파일 여러 개 (jpg·png). 영상에 나온 순서대로 넣는다 |

응답 202

```json
{ "analysisId": 700, "sport": "BADMINTON", "motion": "BADMINTON_SMASH", "status": "ANALYZING", "createdAt": "2026-12-23T20:00:00+09:00" }
```

- 동의한 적이 없는데 consent가 true가 아니면 VIDEO_CONSENT_REQUIRED다. 사진은 저장하지도 AI에 보내지도 않는다. 앱은 동의 화면을 보여준다.
  - 동의는 한 번만 받는다. 서버가 동의한 시간을 남긴다.
- 사진 수가 minCount~maxCount 밖이면 INVALID_FRAME_COUNT. 긴 변이 maxLongSide보다 크면 INVALID_REQUEST.
- sport가 OTHER이거나 그 종목에 없는 동작이면 INVALID_REQUEST.
- 영상 파일을 보내면 UNSUPPORTED_FILE_TYPE.

에러: VIDEO_CONSENT_REQUIRED (409), INVALID_FRAME_COUNT (400), FILE_TOO_LARGE (413), UNSUPPORTED_FILE_TYPE (415), INVALID_REQUEST (400)

## GET /v1/ai/video-analyses/{analysisId}

응답 200 (분석 완료)

```json
{
  "analysisId": 700,
  "sport": "BADMINTON",
  "motion": "BADMINTON_SMASH",
  "motionName": "스매시",
  "status": "DONE",
  "failureReason": null,
  "result": {
    "scores": { "ready": 3, "motion": 3, "balance": 2, "finish": 3 },
    "average": 2.75,
    "level": "INTERMEDIATE",
    "confidence": "MEDIUM",
    "strengths": ["몸보다 앞에서 치고 있어요."],
    "improvements": ["내려올 때 두 발로 안정되게 디뎌 보세요."]
  },
  "createdAt": "2026-12-23T20:00:00+09:00",
  "finishedAt": "2026-12-23T20:00:20+09:00"
}
```

- status: VideoAnalysisStatus. ANALYZING이면 result, failureReason, finishedAt이 null이다.
- FAILED면 result가 null이고 failureReason에 이유가 있다 (PRD v2 BR-100). 등급을 매기지 않고, 같은 동작의 예전 결과는 그대로 둔다.

| failureReason | 뜻 | 안내 문구 |
| --- | --- | --- |
| NO_PERSON | 사람이 안 보임 | 사람이 잘 보이지 않아요. 머리부터 발끝까지 나오게 다시 찍어 주세요. |
| NOT_EXERCISE | 운동 영상이 아님 | 운동하는 모습을 찾지 못했어요. 동작이 보이게 다시 찍어 주세요. |
| TOO_DARK | 너무 어두움 | 너무 어두워요. 밝은 곳에서 다시 찍어 주세요. |
| AI_ERROR | AI 장애, 시간 초과, 형식이 틀린 응답 | 지금은 분석할 수 없어요. 잠시 후 다시 시도해 주세요. |

- 서버가 다시 시작돼도 ANALYZING으로 계속 남지 않는다. 끝내지 못한 분석은 FAILED (AI_ERROR)가 된다.
- strengths와 improvements는 문장 배열이다. 비어 있을 수 있다.
- 남의 분석이거나 지운 분석이면 VIDEO_ANALYSIS_NOT_FOUND.

에러: VIDEO_ANALYSIS_NOT_FOUND (404)

## GET /v1/me/video-grades

응답 200

```json
{
  "consented": true,
  "sports": [
    {
      "sport": "BADMINTON",
      "average": 2.38,
      "level": "BEGINNER",
      "motions": [
        {
          "analysisId": 700,
          "motion": "BADMINTON_SMASH",
          "motionName": "스매시",
          "result": {
            "scores": { "ready": 3, "motion": 3, "balance": 2, "finish": 3 },
            "average": 2.75,
            "level": "INTERMEDIATE",
            "confidence": "MEDIUM",
            "strengths": ["몸보다 앞에서 치고 있어요."],
            "improvements": ["내려올 때 두 발로 안정되게 디뎌 보세요."]
          },
          "finishedAt": "2026-12-23T20:00:20+09:00"
        }
      ]
    }
  ]
}
```

(motions는 일부)

- consented: AI 영상 분석에 동의한 적이 있는지. false면 앱이 분석 전에 동의 화면을 보여준다.
- sports: 결과가 있는 종목만. 최근에 분석한 순. 없으면 빈 배열이다.
- motions: 동작마다 최신 결과 하나. 최근에 분석한 순.

## DELETE /v1/me/video-grades/{motion}

응답 204

- 그 동작의 결과를 예전 것까지 모두 지운다. 지우면 되돌릴 수 없다 (PRD v2 BR-110).
- 남은 동작으로 종목 등급을 다시 계산한다 (PRD v2 BR-111). 남은 동작이 없으면 그 종목의 AI 영상 등급이 없어진다.
- 경기 결과가 이미 반영됐으면 OWN 등급은 바뀌지 않는다 (PRD v2 BR-103).
- 결과가 없어도 204다. 분석 중인 것은 지우지 않는다.
- 없는 동작 code면 INVALID_REQUEST.

에러: INVALID_REQUEST (400)
