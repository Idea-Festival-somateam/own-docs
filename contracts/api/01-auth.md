# 1. 회원·인증

> Spring 메인 서버 · 공통 규칙과 에러 형식은 상위 페이지 'OWN API 명세서' 참고

| 메서드 | 경로 | 권한 | 설명 |
| --- | --- | --- | --- |
| POST | /v1/auth/email-codes | 공개 | 인증코드 발송·재발송 |
| POST | /v1/auth/email-codes/verify | 공개 | 인증코드 확인 |
| GET | /v1/auth/nicknames/availability | 공개 | 닉네임 중복 확인 |
| GET | /v1/terms | 공개 | 가입 약관 목록 |
| POST | /v1/auth/signup | 공개 | 회원가입 |
| POST | /v1/auth/login | 공개 | 로그인 |
| POST | /v1/auth/reissue | 공개 | 토큰 재발급 |
| POST | /v1/auth/logout | 회원 | 로그아웃 |

MVP 이후: 비밀번호 재설정, 비밀번호 변경, 회원 탈퇴 (PRD 2.2).

---

## POST /v1/auth/email-codes

가입할 이메일로 6자리 인증코드를 보낸다. 재발송도 같은 API를 쓴다.

요청

```json
{ "email": "ownuser@example.com" }
```

응답 200

```json
{
  "expiresAt": "2026-12-02T23:10:00+09:00",
  "resendAvailableAt": "2026-12-02T23:06:00+09:00"
}
```

- 코드는 5분 뒤 만료되고, 재발송은 1분 뒤부터 된다 (PRD BR-14).
- 새 코드를 보내면 이전 코드는 쓸 수 없다.
- 같은 이메일로는 1시간에 5번까지 보낸다. 넘으면 RATE_LIMITED를 준다.

에러: EMAIL_ALREADY_REGISTERED (409), CODE_RESEND_TOO_SOON (429), RATE_LIMITED (429), INVALID_REQUEST (400)

## POST /v1/auth/email-codes/verify

요청

```json
{ "email": "ownuser@example.com", "code": "482913" }
```

응답 200

```json
{
  "verificationToken": "evt_8f2c1a9d",
  "expiresAt": "2026-12-02T23:35:00+09:00"
}
```

- verificationToken은 회원가입 요청에 그대로 넣는다. 유효 시간은 30분.
- 5번 틀리면 코드가 무효가 되고 새 코드를 받아야 한다.

틀렸을 때 응답 400

```json
{
  "code": "CODE_INVALID",
  "message": "인증코드가 맞지 않아요. (남은 횟수 3번)",
  "details": [ { "field": "code", "reason": "MISMATCH", "remainingAttempts": 3 } ]
}
```

에러: CODE_INVALID (400), CODE_EXPIRED (400), CODE_ATTEMPTS_EXCEEDED (400)

## GET /v1/auth/nicknames/availability?nickname=셔틀콕

응답 200

```json
{ "available": false }
```

- 화면 안내용이다. 실제 중복은 가입·프로필 수정 때 다시 검사한다.
- 영문 대소문자만 다른 닉네임이 이미 있으면 false다.

에러: INVALID_REQUEST (400). 2~12자가 아니거나 한글, 영문, 숫자, 밑줄(_)이 아닌 글자가 있을 때

## GET /v1/terms

응답 200

```json
[
  { "termsCode": "SERVICE", "version": 1, "title": "서비스 이용약관", "required": true, "url": "https://..." },
  { "termsCode": "PRIVACY", "version": 1, "title": "개인정보 수집·이용 동의", "required": true, "url": "https://..." }
]
```

## POST /v1/auth/signup

요청

```json
{
  "verificationToken": "evt_8f2c1a9d",
  "email": "ownuser@example.com",
  "password": "Own!2026pw",
  "nickname": "셔틀콕",
  "birthDate": "2008-03-15",
  "gender": "FEMALE",
  "agreements": [
    { "termsCode": "SERVICE", "version": 1, "agreed": true },
    { "termsCode": "PRIVACY", "version": 1, "agreed": true }
  ]
}
```

응답 201: 로그인 응답과 같다. 가입하면 바로 로그인된다.

- 모든 필드가 필수다 (PRD BR-14).
- 비밀번호는 8~16자이고 영문, 숫자, 특수문자를 모두 넣어야 한다. 한글과 공백은 쓸 수 없다.
- 생년월일 기준 만 14세 미만은 거부한다 (PRD BR-13).
- 닉네임은 2~12자, 한글·영문·숫자·밑줄(_)만, 중복 불가. 영문 대소문자만 달라도 중복이다.
- 성별·나이대 공개는 기본값 공개로 만든다 (PRD BR-16).

에러: EMAIL_NOT_VERIFIED (400), EMAIL_ALREADY_REGISTERED (409), NICKNAME_DUPLICATED (409), PASSWORD_POLICY_VIOLATION (400), UNDER_AGE (400), REQUIRED_TERMS_NOT_AGREED (400), INVALID_REQUEST (400)

## POST /v1/auth/login

요청

```json
{ "email": "ownuser@example.com", "password": "Own!2026pw" }
```

응답 200

```json
{
  "accessToken": "eyJhbGciOi...",
  "accessTokenExpiresAt": "2026-12-02T23:30:00+09:00",
  "refreshToken": "eyJhbGciOi...",
  "refreshTokenExpiresAt": "2026-12-16T23:00:00+09:00",
  "user": {
    "userId": 7,
    "nickname": "셔틀콕",
    "profileImageUrl": null,
    "onboardingCompleted": false
  }
}
```

- onboardingCompleted: 관심 종목과 활동 지역을 설정했는지. false면 앱이 설정 화면으로 보낸다.
- 이메일과 비밀번호 중 무엇이 틀렸는지 구분하지 않는다.
- 로그인 실패 잠금은 없다 (PRD BR-14). 대신 같은 IP에서 1분에 30번까지 받고, 넘으면 RATE_LIMITED를 준다.
- Access 토큰은 30분, Refresh 토큰은 14일 뒤 만료된다.

에러: LOGIN_FAILED (401), RATE_LIMITED (429), INVALID_REQUEST (400)

## POST /v1/auth/reissue

요청

```json
{ "refreshToken": "eyJhbGciOi..." }
```

응답 200: 로그인 응답의 토큰 필드 4개 (accessToken, accessTokenExpiresAt, refreshToken, refreshTokenExpiresAt)

- API가 TOKEN_EXPIRED를 주면 호출한다. 여러 요청이 동시에 만료돼도 앱은 재발급을 한 번만 보내고, 나머지 요청은 새 토큰으로 다시 보낸다.
- 재발급할 때마다 Refresh 토큰도 새로 주고, 쓴 토큰은 바로 폐기한다. 이미 쓴 Refresh 토큰이 다시 오면 그 사용자의 Refresh 토큰을 모두 폐기한다 (PRD 13장). 단, 쓴 지 10초 안에 다시 온 것은 응답을 못 받고 다시 보낸 요청으로 보고 그 기기의 토큰만 폐기한다 (contracts/jwt.md).

에러: REFRESH_TOKEN_INVALID (401), REFRESH_TOKEN_EXPIRED (401)

## POST /v1/auth/logout

요청

```json
{ "refreshToken": "eyJhbGciOi..." }
```

응답 204

- 보낸 Refresh 토큰을 더 이상 쓸 수 없게 한다. 그 기기만 로그아웃되고 다른 기기는 그대로다.
- 이미 폐기됐거나 만료됐거나 잘못된 Refresh 토큰, 다른 사람의 Refresh 토큰을 보내도 204다. 다른 사람의 토큰은 폐기하지 않는다.
- Access 토큰이 만료됐으면 TOKEN_EXPIRED를 받는다. 재발급한 뒤 다시 보낸다.
- 이미 발급한 Access 토큰은 만료(최대 30분)까지 유효하다. 자세한 규칙은 contracts/jwt.md.
