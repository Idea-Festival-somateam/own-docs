# 1. 회원·인증

> Spring 메인 서버 · 공통 규칙과 에러 형식은 상위 페이지 'OWN API 명세서' 참고

| 메서드 | 경로 | 권한 | 설명 |
| --- | --- | --- | --- |
| GET | /v1/auth/nicknames/availability | 공개 | 닉네임 중복 확인 |
| POST | /v1/auth/signup | 공개 | 회원가입 |
| POST | /v1/auth/login | 공개 | 로그인 |
| POST | /v1/auth/reissue | 공개 | 토큰 재발급 |
| POST | /v1/auth/logout | 회원 | 로그아웃 |

MVP 이후: 비밀번호 재설정, 비밀번호 변경, 회원 탈퇴 (PRD 2.2).

---

## GET /v1/auth/nicknames/availability?nickname=셔틀콕

응답 200

```json
{ "available": false }
```

- 화면 안내용이다. 실제 중복은 가입·프로필 수정 때 다시 검사한다.
- 영문 대소문자만 다른 닉네임이 이미 있으면 false다.

에러: INVALID_REQUEST (400). 2~12자가 아니거나 한글, 영문, 숫자, 밑줄(_)이 아닌 글자가 있을 때

## POST /v1/auth/signup

요청

```json
{
  "password": "Own!2026pw",
  "nickname": "셔틀콕"
}
```

응답 201: 로그인 응답과 같다. 가입하면 바로 로그인된다.

- 닉네임과 비밀번호만 받는다. 둘 다 필수다 (PRD BR-14). 이메일, 인증코드, 생년월일, 성별, 약관 동의는 받지 않는다. 예전 앱이 보내는 agreements 같은 모르는 필드는 무시한다.
- 비밀번호는 8~16자이고 영문, 숫자, 특수문자를 모두 넣어야 한다. 한글과 공백은 쓸 수 없다.
- 닉네임은 2~12자, 한글·영문·숫자·밑줄(_)만, 중복 불가. 영문 대소문자만 달라도 중복이다.
- 성별·나이대 공개는 기본값 공개로 만든다 (PRD BR-16). 성별과 생년월일은 가입할 때 받지 않아서 비어 있다.

에러: NICKNAME_DUPLICATED (409), PASSWORD_POLICY_VIOLATION (400), INVALID_REQUEST (400)

## POST /v1/auth/login

요청

```json
{ "nickname": "셔틀콕", "password": "Own!2026pw" }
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
- 닉네임과 비밀번호 중 무엇이 틀렸는지 구분하지 않는다. 닉네임은 영문 대소문자를 구분하지 않고 찾는다.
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
