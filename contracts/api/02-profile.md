# 2. 프로필

> Spring 메인 서버 · 공통 규칙, 공통 값(enum), UserPublic 객체는 상위 페이지 'OWN API 명세서' 참고

| 메서드 | 경로 | 권한 | 설명 |
| --- | --- | --- | --- |
| GET | /v1/me | 회원 | 내 정보 전체 |
| PATCH | /v1/me/profile | 회원 | 닉네임·자기소개 수정 |
| POST | /v1/me/profile-image | 회원 | 프로필 사진 올리기 |
| PUT | /v1/me/preferences | 회원 | 활동 지역, 관심 종목·수준, 선호 시간 조합 |
| PATCH | /v1/me/visibility | 회원 | 성별·나이대·활동 지역 공개 여부 |
| GET | /v1/users/{userId} | 공개 | 다른 사람 공개 프로필 |
| POST | /v1/users/{userId}/follow | 회원 | 팔로우 |
| DELETE | /v1/users/{userId}/follow | 회원 | 팔로우 취소 |
| GET | /v1/users/{userId}/followers | 회원 | 팔로워 목록 |
| GET | /v1/users/{userId}/followings | 회원 | 팔로잉 목록 |
| GET | /v1/users/{userId}/hosted-posts | 공개 | 그 사람이 주최한 모임 |
| GET | /v1/sports | 공개 | 운동 종목 목록 |
| GET | /v1/regions | 공개 | 활동 지역 목록 |

---

## GET /v1/me

응답 200

```json
{
  "userId": 7,
  "email": "ownuser@example.com",
  "nickname": "셔틀콕",
  "profileImageUrl": null,
  "bio": "주말마다 칩니다",
  "birthDate": "2008-03-15",
  "gender": "FEMALE",
  "visibility": { "genderPublic": true, "agePublic": true, "regionPublic": true },
  "regions": ["BUK_GU", "GWANGSAN_GU"],
  "sports": [
    { "sport": "BADMINTON", "sportOther": null, "level": "BEGINNER" },
    { "sport": "OTHER", "sportOther": "클라이밍", "level": "ENTRY" }
  ],
  "preferredTimes": ["WEEKEND_AFTERNOON", "WEEKDAY_EVENING"],
  "followerCount": 8,
  "followingCount": 3,
  "onboardingCompleted": true
}
```

- 본인에게는 이메일, 생년월일, 성별을 공개 설정과 상관없이 보여준다.

## PATCH /v1/me/profile

요청 (보낸 필드만 바뀐다)

```json
{ "nickname": "셔틀콕왕", "bio": "주말마다 칩니다" }
```

응답 200: GET /v1/me 와 같다.

- 닉네임 2~12자, 한글·영문·숫자·밑줄(_)만, 중복 불가 (PRD BR-14). 영문 대소문자만 달라도 중복이다. 자기소개 150자 이하.
- 필드를 빼거나 null을 보내면 그 필드는 그대로다. 닉네임은 지울 수 없다.
- 자기소개는 빈 문자열("")을 보내면 지운다. 지운 뒤 응답의 bio는 null이다.
- 자기 닉네임의 영문 대소문자만 바꾸는 것은 된다 (예: Banana → banana).
- 자기소개 글자 수는 UTF-16 길이로 센다 (JavaScript의 string.length와 같다). 이모지는 보통 2자다.

에러: NICKNAME_DUPLICATED (409), INVALID_REQUEST (400)

## POST /v1/me/profile-image

요청: multipart/form-data, 파일 필드 이름은 file

응답 200

```json
{ "profileImageUrl": "https://{s3-host}/profile/7_1733148000.jpg" }
```

- jpg·png, 5MB 이하. Spring이 받아 AWS S3에 저장하고 주소를 돌려준다.
- 사진의 촬영 위치(EXIF GPS)와 XMP 정보는 지우고 저장한다. 회전 정보(EXIF Orientation)와 픽셀은 그대로다. 앱이 따로 지우지 않아도 된다.
- 사진 올리기는 사용자당 하루 30번까지다. 모집글 사진(POST /v1/posts/images), 클럽 사진(POST /v1/clubs/images)과 합쳐서 세고, 한국 시간 자정에 다시 센다. 넘으면 RATE_LIMITED를 준다. 형식·크기에서 걸린 요청은 세지 않는다.
- file이 없거나 빈 파일이면 INVALID_REQUEST.

에러: FILE_TOO_LARGE (413), UNSUPPORTED_FILE_TYPE (415), RATE_LIMITED (429), INVALID_REQUEST (400)

## PUT /v1/me/preferences

요청 (전체를 덮어쓴다)

```json
{
  "regions": ["BUK_GU", "GWANGSAN_GU"],
  "sports": [
    { "sport": "BADMINTON", "sportOther": null, "level": "BEGINNER" },
    { "sport": "OTHER", "sportOther": "클라이밍", "level": "ENTRY" }
  ],
  "preferredTimes": ["WEEKEND_AFTERNOON", "WEEKDAY_EVENING"]
}
```

응답 200: GET /v1/me 와 같다.

- 활동 지역은 광주 5개 구 중 여러 개 (PRD BR-17).
- 관심 종목마다 운동 수준을 하나씩 정한다. 같은 종목을 두 번 넣을 수 없다 (PRD BR-19).
- sport가 OTHER면 sportOther가 필수다. sportOther는 2~20자 (PRD BR-18).
- 선호 시간은 평일·주말과 시간대를 묶은 조합(PreferredTime 8가지) 중 여러 개를 고른다 (PRD BR-19a).

에러: INVALID_REQUEST (400)

## PATCH /v1/me/visibility

요청

```json
{ "genderPublic": false, "agePublic": true, "regionPublic": true }
```

- 처음에는 셋 다 공개다 (PRD BR-16). 보낸 필드만 바뀐다.

응답 200

```json
{ "genderPublic": false, "agePublic": true, "regionPublic": true }
```

## GET /v1/users/{userId}

응답 200: UserPublic

```json
{
  "userId": 7,
  "nickname": "셔틀콕",
  "profileImageUrl": null,
  "bio": "주말마다 칩니다",
  "regions": ["BUK_GU"],
  "sports": [ { "sport": "BADMINTON", "sportOther": null, "level": "BEGINNER" } ],
  "gender": null,
  "ageGroup": 10,
  "followerCount": 8,
  "followingCount": 3,
  "isFollowing": true
}
```

- gender, ageGroup, regions는 본인이 비공개로 하면 null (PRD BR-16). ageGroup은 10살 단위 (10 = 10대).
- followerCount, followingCount는 팔로워·팔로잉 수, isFollowing은 내가 이 사람을 팔로우 중인지다 (PRD BR-27). 로그인하지 않았거나 본인 프로필이면 isFollowing은 false.
- 이메일, 생년월일은 절대 주지 않는다.

에러: USER_NOT_FOUND (404, 탈퇴한 사용자 포함)

## POST /v1/users/{userId}/follow

승인 없이 바로 팔로우된다 (PRD BR-27). 이미 팔로우 중이면 같은 결과를 돌려준다.

응답 200

```json
{ "userId": 12, "following": true, "followerCount": 9 }
```

- 팔로우했다는 알림은 보내지 않는다.
- 차단 관계인 사람은 팔로우할 수 없다 (PRD BR-25).

에러: CANNOT_FOLLOW_SELF (400), USER_NOT_FOUND (404), BLOCKED_USER (403)

## DELETE /v1/users/{userId}/follow

응답 200

```json
{ "userId": 12, "following": false, "followerCount": 8 }
```

- 팔로우하지 않은 상태여도 같은 결과를 돌려준다.

## GET /v1/users/{userId}/followers · GET /v1/users/{userId}/followings

쿼리: cursor, size

응답 200

```json
{
  "content": [
    { "userId": 12, "nickname": "스매시", "profileImageUrl": null, "isFollowing": false }
  ],
  "nextCursor": null,
  "hasNext": false
}
```

- 회원 누구나 볼 수 있다 (PRD BR-27). isFollowing은 내가 그 사람을 팔로우 중인지다.
- 최근에 팔로우한 순.
- 나와 어느 쪽으로든 차단 관계인 사람은 목록에서 뺀다 (PRD BR-25). 차단 관계인 상대의 목록 자체는 볼 수 있다.
- followerCount, followingCount는 차단으로 줄이지 않는다. 그래서 보는 사람에 따라 수와 목록 길이가 다를 수 있다.

에러: USER_NOT_FOUND (404)

## GET /v1/users/{userId}/hosted-posts

쿼리: page, size

응답 200: PostSummary 목록 (상위 페이지 공통 객체)

- 그 사람이 만든 모임 중 모집 중, 모집 완료, 종료인 글. 모집 취소된 글은 뺀다 (PRD BR-28).
- 시작 시간이 늦은 순.
- 로그인한 사람이 그 사람과 어느 쪽으로든 차단 관계면 빈 목록을 준다 (PRD BR-25). 오류가 아니다.

에러: USER_NOT_FOUND (404)

## GET /v1/sports

응답 200

```json
[
  { "code": "BADMINTON", "name": "배드민턴" },
  { "code": "SOCCER", "name": "축구" },
  { "code": "FUTSAL", "name": "풋살" },
  { "code": "BASKETBALL", "name": "농구" },
  { "code": "BASEBALL", "name": "야구" },
  { "code": "VOLLEYBALL", "name": "배구" },
  { "code": "TABLE_TENNIS", "name": "탁구" },
  { "code": "TENNIS", "name": "테니스" },
  { "code": "BOWLING", "name": "볼링" },
  { "code": "RUNNING", "name": "러닝" },
  { "code": "CYCLING", "name": "자전거" },
  { "code": "HIKING", "name": "등산" },
  { "code": "FITNESS", "name": "헬스" },
  { "code": "SWIMMING", "name": "수영" },
  { "code": "CLIMBING", "name": "클라이밍" },
  { "code": "OTHER", "name": "기타" }
]
```

- 고정 목록 15개와 OTHER를 이 순서로 준다 (PRD BR-18).

## GET /v1/regions

응답 200

```json
[
  { "code": "DONG_GU", "name": "동구" },
  { "code": "SEO_GU", "name": "서구" },
  { "code": "NAM_GU", "name": "남구" },
  { "code": "BUK_GU", "name": "북구" },
  { "code": "GWANGSAN_GU", "name": "광산구" }
]
```
