# OWN API 명세서

> 2026-12-17 · 초안 · 기준 문서: OWN PRD (v0.4) · 코드가 생기면 이 명세와 다른 부분을 여기서 먼저 고친다.

## 서버

| 서버 | 기본 주소 | 담당 |
| --- | --- | --- |
| Spring 메인 서버 | https://{api-host} | 회원, 프로필, 모집글, 참가, 추천, AI, 마이페이지, 알림, 클럽, 경기 기록, AI 검사와 타임아웃, 홍보, AI 영상 등급 |
| Nest 채팅 서버 | https://{chat-host} | 채팅 REST, Socket.IO |

실제 주소는 학교 서버에 배포한 뒤 정한다.

## 공통 규칙

- 경로: /v1/... (예: /v1/auth/login)
- 인증: 로그인이 필요한 API는 헤더에 Authorization: Bearer {accessToken}
- 형식: 요청·응답 모두 JSON, 필드 이름은 camelCase
- ID: 숫자
- 시간: ISO 8601 + 한국 시간대. 예: 2026-12-13T14:00:00+09:00. 날짜만은 2008-03-15
- 성공 응답: 데이터를 그대로 준다. 만들면 201, 본문이 없으면 204
- 실패 응답: HTTP 상태 코드 + 공통 에러 형식 (8. 에러 코드)

```json
{
  "code": "CAPACITY_FULL",
  "message": "정원이 다 찼어요.",
  "details": []
}
```

### 페이지네이션

정렬된 목록 (모집글, 추천, 내 모집글, 내 참가 모임, 클럽과 클럽 멤버·가입 신청·강퇴 목록, 연합 클럽과 연합 요청, 타임아웃 해제 요청): page (0부터), size (기본 20, 최대 50)

```json
{ "content": [], "page": 0, "size": 20, "totalElements": 134, "totalPages": 7, "hasNext": true }
```

계속 쌓이는 목록 (채팅 메시지, 채팅방, 알림, 활동 내역, 팔로워·팔로잉, 차단 목록): cursor, size (기본 20, 최대 50)

```json
{ "content": [], "nextCursor": "eyJpZCI6MTIwfQ", "hasNext": true }
```

첫 요청은 cursor 없이 보내고, 다음 요청에 받은 nextCursor를 그대로 넣는다.

size가 1보다 작거나 50보다 크면 400 INVALID_REQUEST다. 서버가 만들지 않은 cursor도 400 INVALID_REQUEST다. 두 방식 모두 같다.

### 권한 표기

| 표기 | 뜻 |
| --- | --- |
| 공개 | 로그인 없이 가능 |
| 회원 | 로그인한 회원 |
| 작성자 | 해당 모집글을 만든 회원 |
| 참가자 | 해당 모임의 확정 참가자 |
| 방 멤버 | 해당 채팅방에 들어갈 수 있는 회원 (1:1 방은 메시지 요청이 수락된 두 사람) |
| 클럽 멤버 | 해당 클럽에 가입한 회원 (클럽장, 운영진 포함) |
| 클럽장·운영진 | 해당 클럽의 클럽장이나 운영진 |
| 클럽장 | 해당 클럽의 클럽장 |
| 보낸 사람·받은 사람 | 해당 메시지 요청을 보내거나 받은 회원 |
| 내부 | Nest 서버만 (서비스 토큰) |

## 공통 값

| 이름 | 값 |
| --- | --- |
| Region | 시·군·구 행정 코드 5자리 문자열. 예: "11680" (서울 강남구), "11650" (서울 서초구), "12300" (광주 북구), "12330" (광주 광산구), "41281" (경기 고양시 덕양구). 전국 256개, 목록은 GET /v1/regions. 없는 코드는 400 INVALID_REQUEST (PRD BR-17) |
| Sport | BADMINTON (배드민턴), SOCCER (축구), FUTSAL (풋살), BASKETBALL (농구), BASEBALL (야구), VOLLEYBALL (배구), TABLE_TENNIS (탁구), TENNIS (테니스), BOWLING (볼링), RUNNING (러닝), CYCLING (자전거), HIKING (등산), FITNESS (헬스), SWIMMING (수영), CLIMBING (클라이밍), OTHER (기타) (PRD BR-18) |
| Level | ENTRY (입문), BEGINNER (초급), INTERMEDIATE (중급), ADVANCED (고급) |
| Gender | MALE (남성), FEMALE (여성) |
| PreferredTime | WEEKDAY_MORNING, WEEKDAY_AFTERNOON, WEEKDAY_EVENING, WEEKDAY_NIGHT, WEEKEND_MORNING, WEEKEND_AFTERNOON, WEEKEND_EVENING, WEEKEND_NIGHT. 평일은 월~금, 주말은 토·일. 시간대 구간은 TimeSlot과 같다 (PRD BR-19a) |
| TimeSlot | MORNING (6~12시), AFTERNOON (12~18시), EVENING (18~22시), NIGHT (22~6시) |
| PostStatus | OPEN (모집 중), CLOSED (모집 완료), CANCELLED (모집 취소), ENDED (종료) |
| ClosedReason | CAPACITY (정원), DEADLINE (마감 시간). CLOSED일 때만 값이 있음 |
| JoinScope | MEMBERS_ONLY (그 클럽 멤버와 연합 클럽 멤버만), ANYONE (누구나). 클럽 모집글에 참가할 수 있는 사람. 개인 모집글은 null (PRD v2 BR-30) |
| ParticipationStatus | CONFIRMED (확정), CANCELLED (취소) |
| MessageRequestStatus | PENDING (대기), ACCEPTED (수락), REJECTED (거절), EXPIRED (만료) |
| RoomType | GROUP (모임 채팅), CLUB (클럽 채팅), ALLIANCE (연합 채팅), DIRECT (1:1) |
| ClubRole | LEADER (클럽장), STAFF (운영진), MEMBER (멤버) (PRD v2 BR-40) |
| ClubJoinType | INSTANT (바로 가입), APPROVAL (승인 후 가입) (PRD v2 BR-36) |
| AttendanceStatus | PRESENT (출석), LATE (지각), EXCUSED (연락 후 불참), NO_SHOW (노쇼) (PRD v2 BR-57) |
| LevelComparison | HIGHER (높음), SAME (맞음), LOWER (낮음). 상대의 OWN 등급과 비교한 실제 실력 (PRD v2 BR-58) |
| LevelBasis | SELF (본인이 정한 수준), OWN_LEVEL (OWN 등급). 모집글 수준 조건의 기준 (PRD v2 BR-106) |
| ClubJoinRequestStatus | PENDING (대기), APPROVED (승인), REJECTED (거절), EXPIRED (만료), CANCELLED (신청한 사람이 취소) |
| AllianceRequestStatus | PENDING (대기), ACCEPTED (수락), REJECTED (거절), EXPIRED (만료) (PRD v2 BR-50) |
| ModerationCategory | INSULT (욕설·모욕), HATE (비하), SEXUAL (성적인 내용), PERSONAL_INFO (개인정보·사적 접근) (PRD v2 BR-75) |
| FlaggedSource | COMMENT (참가자 댓글), GROUP_CHAT (단체 채팅: 모임, 클럽, 연합) |
| ReleaseRequestStatus | PENDING (대기), RELEASED (풀기), KEPT (그대로), EXPIRED (처리되기 전에 타임아웃이 끝나거나 클럽을 떠남) (PRD v2 BR-83) |
| PromotionAudience | SIMILAR_CLUBS (비슷한 클럽), MATCHING_USERS (조건이 맞는 개인), CLUB_MEMBERS (참가하지 않은 내 클럽 멤버), FOLLOWERS (내 팔로워) (PRD v2 BR-88) |
| VideoMotion | 영상으로 찍는 동작. 목록은 GET /v1/ai/video-motions (PRD v2 BR-95) |
| VideoAnalysisStatus | ANALYZING (분석 중), DONE (끝남), FAILED (분석하지 못함) |
| Confidence | LOW (낮음), MEDIUM (보통), HIGH (높음). AI 영상 분석의 확신도 (PRD v2 BR-98) |

### Region

- 서비스 지역은 전국이다. 기준 데이터는 행정안전부 행정동 경계 2026-10-01 기준이다. 시·도 16개, 시·군·구 256개, 읍·면·동 3,559개다.
- 모집글 region, 활동 지역(regions), 클럽 region, 목록 검색의 region 필터가 모두 이 값을 쓴다.
- JSON에서는 숫자가 아니라 문자열로 주고받는다 (예: "12300").
- 시·도 → 시·군·구 → 읍·면·동으로 고르는 화면은 2. 프로필의 '지역 3단계' API를 쓴다. 시·군·구 code가 Region 값과 같다.
- 2026-12-23에 enum에서 행정 코드로 바뀌었다. 옛 값은 이렇게 바뀐다: DONG_GU → "12210", SEO_GU → "12240", NAM_GU → "12270", BUK_GU → "12300", GWANGSAN_GU → "12330".
- 옛 값(BUK_GU 등)은 더 받지 않는다. 요청 본문이든 쿼리든 보내면 INVALID_REQUEST(400)다. 서버 DB의 옛 값은 변경 SQL로 바꾼다.

## 공통 객체

### PostSummary (목록·카드용)

```json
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
```

- confirmedCount는 작성자를 포함한다 (PRD BR-01).
- deadlineAt은 실제 마감 시간이다. 작성자가 비웠으면 startAt과 같고 deadlineCustom이 false다 (PRD BR-04).
- conditions의 값이 null이면 그 조건은 없다.
  - levelBasis는 수준 조건(levelMin, levelMax)을 무엇과 비교하는지다. 수준 조건이 없으면 뜻이 없고 SELF다.
  - attendanceRateMin은 50, 70, 90 중 하나이거나 null이다. 출석률이 그 값 이상이어야 한다 (PRD v2 BR-69).
- thumbnailUrl은 모집글의 첫 번째 사진이다. 사진이 없으면 null.
- club은 클럽 모집글이면 { "clubId": 15, "name": "북구 셔틀콕" }, 개인 모집글이면 null이다 (PRD v2 BR-29). 클럽이 해체됐으면 null이다.
- joinScope는 클럽 모집글이면 JoinScope, 개인 모집글이면 null이다. 클럽이 해체돼도 값은 남는다. 앱은 joinScope가 null인지로 클럽 모집글인지 구분한다.

### PostDetail (상세)

PostSummary 필드 전부 + description, imageUrls, participants, myParticipation, joinable, viaAlliance, chatRoomId, createdAt. 자세한 예시는 3. 모집글·참가의 GET /v1/posts/{postId}.

### ClubSummary, ClubDetail (클럽)

9. 클럽의 '클럽 객체'에 있다.

### UserPublic (다른 사람 프로필)

```json
{
  "userId": 7,
  "nickname": "셔틀콕",
  "profileImageUrl": null,
  "bio": "주말마다 칩니다",
  "regions": ["12300"],
  "sports": [ { "sport": "BADMINTON", "sportOther": null, "level": "BEGINNER" } ],
  "gender": "FEMALE",
  "ageGroup": 10,
  "attendance": { "recordCount": 15, "attendedCount": 12, "lateCount": 2, "rate": 80 },
  "sportRecords": [
    {
      "sport": "BADMINTON",
      "sportOther": null,
      "ownLevel": "INTERMEDIATE",
      "ratedGameCount": 4,
      "performanceAverage": 4.3,
      "levelComparison": { "higher": 9, "same": 5, "lower": 1 },
      "mvpCount": 2,
      "videoGrade": {
        "level": "BEGINNER",
        "motions": [ { "motion": "BADMINTON_SMASH", "name": "스매시", "level": "INTERMEDIATE" } ]
      }
    }
  ],
  "followerCount": 8,
  "followingCount": 3,
  "isFollowing": false
}
```

- gender, ageGroup, regions는 본인이 비공개로 하면 null (PRD BR-16). ageGroup은 10살 단위 (10 = 10대).
- attendance와 sportRecords는 공개 설정과 상관없이 누구나 본다 (PRD v2 BR-67, BR-70, BR-107). 형식은 아래 '경기 기록'이다.
- followerCount, followingCount는 팔로워·팔로잉 수, isFollowing은 내가 이 사람을 팔로우 중인지다 (PRD BR-27).

### 경기 기록 (출석률, 활약도, OWN 등급, AI 영상 등급)

프로필(UserPublic, GET /v1/me)에 들어간다. videoGrade를 빼고는 클럽 모집글의 기록만 센다.

attendance

- 최근 20번의 기록으로 계산한다. 연락 후 불참(EXCUSED)은 빼고 센다 (PRD v2 BR-65, BR-66).
- recordCount: 센 기록 수 (0~20).
- recordCount가 5보다 작으면 attendedCount, lateCount, rate가 null이다. 앱은 '기록 모으는 중'으로 보여준다 (PRD v2 BR-68).
- attendedCount: 출석과 지각을 합친 수. lateCount: 그중 지각한 수.
- rate: 출석률(%). 소수점 아래를 버린 정수다. 참가 조건도 이 값으로 본다.

sportRecords

- 관심 종목과, 평가나 MVP 기록이나 AI 영상 등급이 있는 종목을 준다. 기타(OTHER)는 sportOther마다 따로 센다. 없으면 빈 배열이다.
- ownLevel: OWN 등급 (Level). 기타 종목이거나, 본인 수준을 정한 적도 AI 영상 등급도 없으면 null (PRD v2 BR-102, BR-103). 본인이 정한 수준은 sports의 level이다.
- ratedGameCount: 활약도나 수준 비교를 한 번이라도 받은 경기 수. 평가 기한이 끝난 경기만 센다.
- ratedGameCount가 3보다 작으면 performanceAverage와 levelComparison이 null이다 (PRD v2 BR-71).
- performanceAverage: 받은 활약도 점수 전부의 평균 (PRD v2 BR-70). 소수 첫째 자리까지 반올림한다. 받은 점수가 없으면 null.
- levelComparison: 받은 개수의 합.
- mvpCount: MVP로 뽑힌 횟수. 공동 MVP도 센다. 처음부터 보여준다.
- videoGrade: AI 영상 등급. 결과가 없거나 기타 종목이면 null이다 (PRD v2 BR-107).
  - level은 종목 등급, motions는 동작별 최신 등급이다. 점수, 확신도, 잘하는 점, 고칠 점은 넣지 않는다. 본인만 13. AI 영상 등급의 API로 본다.
  - 앱은 옆에 "AI 분석은 정확하지 않을 수 있어요. 참고만 해 주세요."를 붙인다 (PRD v2 BR-99).

## 정한 세부 값

2026-12-02, 12-17, 12-19, 12-23에 팀과 정한 세부 값이다. 바뀌면 이 표와 해당 페이지를 같이 고친다.

| 항목 | 정한 값 |
| --- | --- |
| 닉네임 | 2~12자. 한글, 영문, 숫자, 밑줄(_)만. 영문 대소문자만 다르면 중복으로 본다 |
| 비밀번호 | 8~16자. 영문, 숫자, 특수문자를 모두 넣고 이 세 가지만 쓴다. 한글, 공백 불가 |
| 자기소개 길이 | 150자 |
| 모집글 제목·설명 길이 | 제목 40자, 설명 1000자 |
| 모집 취소 사유 길이 | 100자, 선택 |
| AI 요청 메시지 길이 | 500자 |
| 채팅 메시지 길이 | 1000자 |
| 프로필 사진 | jpg·png, 5MB 이하. Spring이 받아 AWS S3에 저장 |
| 이메일 인증 후 가입 유효 시간 | 30분 |
| 인증코드 발송 제한 | 같은 이메일로 1시간에 5번. 넘으면 RATE_LIMITED |
| 로그인 요청 제한 | 같은 IP에서 1분에 30번. 넘으면 RATE_LIMITED |
| 사진 올리기 제한 | 사용자당 하루 30번. 프로필·모집글·클럽 사진 합산, 한국 시간 자정에 다시 셈. 넘으면 RATE_LIMITED |
| 사진 위치 정보 | 촬영 위치(EXIF GPS), XMP, IPTC, EXIF 밖의 카메라 전용 정보는 서버가 지우고 저장. 회전 정보와 색 프로필은 남김 |
| 페이지 크기 | 기본 20, 최대 50 (채팅 메시지는 기본 50) |
| 인기 모집글 동점 처리 | 일정이 가까운 순 |
| 필수 알림 | 참가 확정, 일정 변경, 클럽 강퇴, 클럽 역할 변경, 출석 기록 요청, 노쇼 기록, 경고와 타임아웃은 끌 수 없음. 나머지(모집 취소, 참가 취소, 모집 마감, 메시지 요청, 채팅 배너, 클럽 가입 신청, 클럽 가입 결과, 경기 평가와 MVP, OWN 등급 변경, 타임아웃 해제 요청과 결과, 인원 부족, 자동 홍보 보냄, 추천 모임, 클럽 홍보, 클럽 연합, 영상 분석)는 끌 수 있음 |
| 참가 확정 알림 대상 | 작성자에게만 (새 참가자가 확정되면) |
| 참가 조건을 바꿨을 때 이미 확정된 참가자 | 그대로 유지. 바뀐 조건은 새로 신청하는 사람부터 적용 |
| 조건 추천에서 수준 조건이 없는 글의 수준 점수 | 맞는 것으로 본다 (누구나 참가 가능한 글) |
| 차단으로 막힌 1:1 방의 이전 기록 | 목록에 남고 기록은 보임. 메시지 전송만 불가 |
| 종목 수준 미설정자의 수준 조건 신청 | 앱이 그 자리에서 수준을 입력받아 저장한 뒤 다시 신청 (LEVEL_NOT_SET) |
| 나이 조건 계산 기준 시점 | 모임 날짜 기준 만 나이 |
| 토큰 만료 시간, Refresh 회전 | Access 30분, Refresh 14일. 재발급마다 Refresh도 새로 주고, 쓴 Refresh가 다시 오면 그 사용자 토큰 전부 폐기 |
| 메시지 요청 첫 메시지 | 1~1000자, 꼭 넣어야 함 |
| 메시지 요청 만료 | 7일. 만료되면 다시 요청 가능 |
| 거절된 메시지 요청 | 보낸 사람에게 '거절됨' 표시, 같은 상대에게 다시 요청 불가 |
| 차단 해제 후 1:1 방 | 차단 때문에 막혔던 방에서 바로 다시 대화 가능 |
| 모집글 사진 | 최대 3장, 장당 jpg·png 5MB 이하. 프로필 사진과 같이 Spring을 거쳐 S3에 저장 |
| 기타 종목 이름 길이 | 2~20자 |
| 공개 설정 처음 값 | 성별, 나이대, 활동 지역 모두 공개 |
| 활동 지역 개수 | 시·군·구 최대 3개 |
| 클럽 이름 | 2~20자. 한글, 영문, 숫자, 밑줄(_), 띄어쓰기만. 영문 대소문자나 띄어쓰기만 다르면 중복으로 본다 |
| 클럽 소개·사진 | 소개 150자, 사진 1장 (프로필 사진과 같은 형식·크기). 둘 다 선택 |
| 클럽 정원 | 클럽장 포함 2~100명 |
| 클럽 가입 신청 만료 | 7일. 만료, 거절, 취소 뒤에는 다시 신청 가능 |
| 클럽장을 넘긴 사람 | 일반 멤버가 됨 |
| 가입 방식을 바로 가입으로 바꿨을 때 대기 중인 신청 | 그대로 유지. 신청한 사람이 다시 누르면 바로 가입 |
| 걸린 횟수 세기 | 한 번의 검사에서 여러 개가 걸려도 사람마다 1번. 마지막으로 횟수가 오르기 전에 보낸 메시지는 나중에 걸려도 세지 않음 |
| 해제 요청 글 길이 | 1~200자 |
| 채팅 검사 묶음 | 한 번에 메시지 20개까지 |
| 홍보 문구 길이 | 1~200자 |
| 홍보 받는 수 | 한 번에 개인 30명, 클럽 10개까지. 한 사람은 추천 모임 알림을 하루 3개까지 (한국 시간 자정에 다시 셈) |
| 연합 요청 만료 | 7일. 만료되거나 거절된 뒤에는 다시 요청 가능 |
| AI 영상 분석 사진 | 4~12장, 긴 변 1024px 이하, 한 장 1MB 이하 jpg·png. 영상은 15초 이하이고 서버로 보내지 않음 |

## 페이지

- 1. 회원·인증 (하위 페이지)
- 2. 프로필 (하위 페이지)
- 3. 모집글·참가 (하위 페이지)
- 4. 추천·AI (하위 페이지)
- 5. 마이페이지·알림 (하위 페이지)
- 6. 채팅 (Nest) (하위 페이지)
- 7. 서버 간 통신 (Redis · 내부 API) (하위 페이지)
- 8. 에러 코드 (하위 페이지)
- 9. 클럽 (하위 페이지)
- 10. 출석·활약 평가 (하위 페이지)
- 11. AI 검사·타임아웃 (하위 페이지)
- 12. 홍보 (하위 페이지)
- 13. AI 영상 등급 (하위 페이지)
