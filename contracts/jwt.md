# JWT 설정 (Spring ↔ Nest)

> 2026-12-18 정함 (`DECISIONS.md` 14장). Nest 담당자 확인 전이다. Nest 구현 중 바꿀 것이 생기면 이 문서를 먼저 고친다.
>
> Spring이 토큰을 만들고, Spring과 Nest가 같은 Access 토큰을 검증한다. 만료 시간과 회전 규칙은 `api/00-common.md` 정한 세부 값, 엔드포인트는 `api/01-auth.md`, Socket.IO 연결 인증은 `api/06-chat.md`에 있다.

## 한눈에

| 항목 | 값 |
| --- | --- |
| 서명 알고리즘 | RS256 (RSA 2048비트 이상) |
| 토큰을 만드는 곳 | Spring만 |
| 검증하는 곳 | Access 토큰: Spring, Nest · Refresh 토큰: Spring만 |
| Access 토큰 만료 | 30분 |
| Refresh 토큰 만료 | 14일, 재발급마다 회전 |
| 앱이 보내는 방법 | REST: `Authorization: Bearer {accessToken}` · Socket.IO: `auth: { token: accessToken }` |
| 로그아웃 뒤 Access 토큰 | 따로 막지 않는다. 만료(최대 30분)까지 유효하다 |

## 왜 RS256인가

- Spring만 개인 키를 갖고 토큰을 만든다. Nest는 공개 키로 검증만 한다.
- Nest 환경 변수가 새어도 토큰을 위조할 수 없다. HS256처럼 비밀 키 하나를 두 서버가 나눠 가지면, 어느 한쪽만 새도 누구나 토큰을 만들 수 있다.

## 키

| 환경 변수 | 넣는 곳 | 내용 |
| --- | --- | --- |
| `JWT_PRIVATE_KEY` | Spring만 | RSA 개인 키, PEM (PKCS#8) |
| `JWT_PUBLIC_KEY` | Spring, Nest | RSA 공개 키, PEM |
| `JWT_KEY_ID` | Spring, Nest | 키 이름. 토큰 헤더의 `kid`와 같아야 한다. 예: `own-2026-12` |

- 키는 코드, 레포, 로그에 넣지 않는다. 개인 키는 Spring 서버 밖으로 보내지 않는다.
- 키 만드는 방법:

  ```bash
  openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out jwt-private.pem
  openssl pkey -in jwt-private.pem -pubout -out jwt-public.pem
  ```

- MVP는 키 하나만 쓴다. 키를 바꾸면 모든 사용자가 다시 로그인한다. 두 키를 함께 받아 주는 교체 절차는 MVP 이후에 정한다. 그때를 위해 `kid`는 처음부터 넣는다.

## Access 토큰

헤더

```json
{ "alg": "RS256", "typ": "JWT", "kid": "own-2026-12" }
```

클레임

```json
{
  "iss": "own-spring",
  "aud": "own",
  "sub": "7",
  "token_use": "access",
  "jti": "5b0e7a52-0c55-4a8e-9a43-2f3f7e2b6d11",
  "iat": 1796220000,
  "exp": 1796221800
}
```

| 클레임 | 뜻 |
| --- | --- |
| `iss` | 만든 곳. 항상 `own-spring` |
| `aud` | 쓰는 곳. 항상 `own` |
| `sub` | 사용자 ID (`userId`). JWT 표준에 따라 문자열이다 |
| `token_use` | `access` 또는 `refresh`. Access 자리에 Refresh 토큰을 넣는 것을 막는다 |
| `jti` | 토큰 ID (UUID) |
| `iat`, `exp` | 만든 시각, 만료 시각 (초 단위 Unix 시간). `exp` = `iat` + 1800. 예시는 `api/01-auth.md` 로그인 응답과 같은 2026-12-02 23:00~23:30 (+09:00) |

- 닉네임, 이메일, 생년월일 같은 정보는 넣지 않는다. JWT는 누구나 열어 볼 수 있고, 바뀌어도 만료 때까지 옛 값이 남는다. 필요하면 `userId`로 조회한다.
- 역할(권한) 클레임은 넣지 않는다. 관리자 기능은 MVP 이후다 (PRD 2.2).

## 검증 규칙 (Spring, Nest 같음)

아래를 모두 통과해야 한다. 하나라도 어기면 거부한다.

1. 헤더 `alg`가 `RS256`이다. `none`, `HS256` 같은 다른 값은 거부한다.
2. `kid`가 `JWT_KEY_ID`와 같고, `JWT_PUBLIC_KEY`로 서명이 맞다.
3. `iss`가 `own-spring`, `aud`가 `own`이다.
4. `token_use`가 `access`다.
5. `sub`가 숫자로 된 문자열이다.
6. 서버 시간이 `exp` 전이다. 시간 허용 오차는 두지 않는다. 그래서 Spring과 Nest 서버의 시계는 NTP로 맞춰 둔다. 시계가 어긋나면 만료 직전 토큰을 한 서버는 받고 다른 서버는 거부한다.

토큰 안에 사용자 ID가 있어도, 탈퇴했거나 차단된 사용자인지 같은 업무 판단은 각 서버가 DB나 내부 API로 따로 한다.

### 실패했을 때

| 경우 | REST (Spring, Nest) | Socket.IO 연결 (Nest) |
| --- | --- | --- |
| 헤더나 토큰이 없음 | 401 `UNAUTHORIZED` | `connect_error` data `{ code: "UNAUTHORIZED" }` |
| 1~5번 실패 (위조, 형식 오류, Refresh 토큰을 넣음 등) | 401 `UNAUTHORIZED` | `{ code: "UNAUTHORIZED" }` |
| 1~5번은 통과하고 6번만 실패 (만료) | 401 `TOKEN_EXPIRED` | `{ code: "TOKEN_EXPIRED" }` |
| 연결 중에 만료됨 | (해당 없음) | `auth:expired` 보내고 연결 끊기 (`api/06-chat.md`) |

- `TOKEN_EXPIRED`는 서명이 맞는 토큰에만 준다. 서명이 틀린 토큰에 만료 여부를 알려 주지 않는다.
- 앱은 `TOKEN_EXPIRED`를 받으면 `/v1/auth/reissue`를 한 번만 부르고 새 토큰으로 다시 보낸다 (`api/01-auth.md`).

## Refresh 토큰 (Spring만)

Nest는 Refresh 토큰을 받지도 검증하지도 않는다.

클레임

```json
{
  "iss": "own-spring",
  "aud": "own",
  "sub": "7",
  "token_use": "refresh",
  "jti": "c1a4f0e2-6f0b-4d7e-8a51-3b9b8d0e2f77",
  "fam": "9d3e6b1a-2c4f-4b8e-a0d7-51c6e8f4a2b3",
  "iat": 1796220000,
  "exp": 1797429600
}
```

- `fam`: 토큰 묶음 ID. 로그인할 때 새로 만들고, 재발급으로 이어지는 토큰들은 같은 값을 갖는다. 기기 하나의 로그인 하나가 묶음 하나다.
- `exp` = `iat` + 14일 (1,209,600초). 재발급하면 새 토큰의 만료도 그때부터 다시 14일이다.

### 서버가 기억하는 것

Spring은 발급한 Refresh 토큰을 Redis에 기록한다. 토큰마다 사용자, 묶음, 사용 여부를 남기고 만료 시각에 맞춰 자동으로 지워지게 한다. 어떤 키 이름을 쓸지는 Spring 내부 구현이다.

- 쓴 토큰의 기록도 그 토큰의 만료 때까지 남긴다. 지우면 재사용을 알아챌 수 없다.
- Redis 데이터가 사라지면 모든 Refresh 토큰이 '서버 기록에 없음'이 되어 모든 사용자가 다시 로그인한다. 이미 발급한 Access 토큰은 만료까지 그대로 쓸 수 있다.

### 재발급 (`POST /v1/auth/reissue`)

| 경우 | 처리 | 응답 |
| --- | --- | --- |
| 서명·클레임이 틀림, `token_use`가 `refresh`가 아님 | | 401 `REFRESH_TOKEN_INVALID` |
| 서명은 맞고 만료됨 | | 401 `REFRESH_TOKEN_EXPIRED` |
| 서버 기록에 없음 (로그아웃됨, 이미 폐기됨) | | 401 `REFRESH_TOKEN_INVALID` |
| 이미 쓴 토큰, 쓴 지 10초 안 (다시 보낸 요청) | 그 묶음만 폐기한다 | 401 `REFRESH_TOKEN_INVALID` |
| 이미 쓴 토큰, 쓴 지 10초 넘음 (재사용) | 그 사용자의 모든 묶음(Refresh 토큰)을 폐기한다 | 401 `REFRESH_TOKEN_INVALID` |
| 정상 | 이 토큰을 '사용함'으로 바꾸고, 같은 묶음으로 새 Access·Refresh 토큰을 만든다 | 200, 토큰 필드 4개 |

- '사용함'으로 바꾸는 일은 한 번에(원자적으로) 하고, 쓴 시각을 같이 남긴다. 같은 토큰으로 동시에 두 요청이 와도 하나만 성공한다.
- **10초 구분의 이유**: 모바일에서 재발급 응답이 사라지면 앱은 같은 토큰으로 다시 보낸다. 이것까지 도난으로 보면 사용자가 모든 기기에서 로그아웃된다. 쓴 지 10초 안의 재사용은 다시 보낸 요청으로 보고, 그 기기(묶음)만 로그아웃시킨다. 다른 기기는 그대로다.
  - 대가: 그 10초 동안에는 도난이어도 다른 기기의 토큰을 지우지 않는다. 훔친 사람이 먼저 쓴 경우에도 진짜 사용자의 묶음은 폐기되므로, 훔친 사람이 그 묶음으로 계속 재발급할 수는 없다.
  - 기준은 서버가 남긴 '쓴 시각'과 Spring 서버 시간이다.
- 앱은 여전히 재발급 요청을 하나로 모아야 한다 (`api/01-auth.md`). 동시에 두 번 보내면 하나는 실패하고 그 기기는 로그아웃된다.
- PRD 13장과 `api/01-auth.md`의 '그 사용자의 토큰을 모두 폐기'는 Refresh 토큰을 뜻한다. 이미 발급한 Access 토큰은 막지 않으므로(로그아웃과 같은 이유), 토큰을 훔친 사람도 들고 있는 Access 토큰은 만료까지 최대 30분 쓸 수 있다.

### 로그아웃 (`POST /v1/auth/logout`)

- 보낸 Refresh 토큰의 묶음을 폐기한다. 그 기기만 로그아웃되고 다른 기기는 그대로다.
- 응답은 항상 204다. 아래 경우에도 에러를 주지 않는다. 로그아웃의 목적(그 토큰을 못 쓰게 하기)은 이미 이뤄진 상태다.
  - 이미 폐기됐거나, 만료됐거나, 형식·서명이 잘못된 Refresh 토큰
  - 다른 사람의 Refresh 토큰 (`sub`가 Access 토큰의 사용자와 다름). 이때는 **폐기하지 않는다.** 남의 로그인을 끊을 수 없어야 한다.
- 폐기는 Refresh 토큰의 서명이 맞고 `sub`가 요청한 사용자와 같을 때만 한다.
- 로그아웃 권한은 '회원'이라 Access 토큰이 만료됐으면 `TOKEN_EXPIRED`를 받는다. 앱은 재발급한 뒤 로그아웃을 다시 보낸다. 재발급도 실패하면 앱은 저장한 토큰만 지운다.
- 이미 발급한 Access 토큰은 따로 막지 않는다. 만료까지 최대 30분 동안 유효하다 (PRD 13장).
  - 바로 막으려면 폐기된 `jti` 목록을 Redis에 두고 Spring과 Nest가 요청마다 확인해야 한다. 두 서버가 같은 저장소에 매번 의존하게 되므로 MVP에서는 하지 않는다.

## 하지 않는 것

- 토큰을 로그, 예외 메시지, 에러 응답에 넣지 않는다 (PRD 10.4).
- 토큰을 URL 쿼리로 받지 않는다.
- Access 토큰으로 재발급하지 않는다. Refresh 토큰으로 API를 부를 수 없다.
- Nest는 토큰을 만들지 않는다.

## 영향받는 레포

| 레포 | 할 일 |
| --- | --- |
| Spring | 토큰 만들기와 검증, 401 에러 코드 구분, Refresh 회전·재사용 감지, 키 환경 변수 |
| Nest | REST와 Socket.IO 연결에서 Access 토큰 검증 (위 검증 규칙과 실패 응답), `JWT_PUBLIC_KEY`·`JWT_KEY_ID` 환경 변수 |
| 앱 | 바뀌는 것 없음. 토큰은 문자열로만 다루고, 재발급 요청을 하나로 모은다 |
