# OWN 개발 방식 (하네스·감사)

> 2026-12-02 작성, 2026-12-17 레포 세팅에 맞춰 고침 · 제품 규칙은 PRD.md, 이 문서는 어떻게 개발하고 점검할지를 적는다.

## 1. 레포 구성

| 레포 | 내용 |
| --- | --- |
| own-docs | PRD.md, 이 문서, 계약 문서, 감사 지시문, 결정 기록. 세 레포에 git submodule로 `docs/`에 연결 |
| OWN (로컬 폴더 OWN\OWN) | Spring 메인 서버 (Spring Boot 4.2 + Java 21, 패키지 com.example.own) |
| Nest 채팅 서버 | NestJS + Socket.IO |
| 앱 | React Native (Expo) |

### 계약 문서 (docs/contracts/)

노션 'OWN API 명세서'를 페이지별로 옮긴 것이 `contracts/api/`에 있다. 어떤 파일이 어떤 약속인지는 `contracts/README.md`에 있다.

세 레포가 서로 맞춰야 하는 약속이다. 바꿀 때는 docs 레포에서 바꾸고 관련 레포를 같이 고친다.

| 문서 | 누가 맞춰야 하나 |
| --- | --- |
| REST API | 앱 ↔ Spring |
| Socket.IO 이벤트 | 앱 ↔ Nest |
| Redis 이벤트 (이름, 필드, 이벤트 ID) | Spring → Nest |
| JWT 설정 (알고리즘, 클레임, 만료) | Spring ↔ Nest |
| 에러 코드 | 세 레포 모두 |

## 2. Claude Code 하네스

레포마다 따로 만든다. 공통으로 쓰는 스킬과 서브에이전트(/implement, /audit, prd-checker)는 레포마다 복사한다.

### 원칙

1. **꼭 지켜야 하는 건 훅·권한으로 강제한다.** CLAUDE.md와 rules는 안내라 어길 수 있고, settings.json의 권한과 훅은 동작 자체를 막는다.
2. **규칙은 필요할 때만 읽히게 한다.** CLAUDE.md는 짧게 두고, 도메인 규칙은 `.claude/rules/`에 `paths`를 걸어 그 경로 파일을 만질 때만 불러온다.
3. **만드는 쪽과 검사하는 쪽을 나눈다.** 구현은 메인 세션, 검토는 읽기 전용 서브에이전트가 한다.
4. **PRD의 `[미정 Q]`에 걸리면 구현을 멈추고 묻는다.**

### 구성 (Spring 예시)

```
CLAUDE.md                    레포 역할, 빌드·테스트 명령, 완료 기준
docs/                        ← docs 레포 (submodule)
.claude/
├── settings.json            권한 + 훅
├── rules/                   paths로 필요한 때만 로드
│   ├── participation.md     참가: BR-09~12, DB 수준 정원
│   ├── recruitment-state.md 모집글: PRD 6장 상태 전이표
│   ├── events.md            이벤트: contracts의 Redis 이벤트
│   └── auth.md              인증·보안
├── skills/
│   ├── implement/           /implement FR-JOIN-01
│   ├── concurrency-test/    동시성 테스트 틀
│   └── audit/               감사 지시문 (사람만 실행)
└── agents/
    ├── prd-checker.md       읽기 전용, PRD 위반 검사
    └── backend-reviewer.md  트랜잭션·락·권한 검사
```

### 훅

| 시점 | 하는 일 |
| --- | --- |
| 파일 수정 직전 | `docs/` 수정을 막는다. PRD와 계약은 docs 레포에서 사람이 고친다 |
| 파일 수정 직후 | 포매터를 돌린다 |
| 응답을 끝내려 할 때 | 컴파일 + 단위 테스트. 실패하면 Claude가 끝내지 못하고 계속 고친다. 동시성·통합 테스트는 스킬로 따로 돌린다 |
| 대화가 압축된 뒤 | 핵심 규칙을 다시 넣는다 |

권한: `.env`와 운영 설정 파일 읽기를 막는다.

### Nest·앱 레포

같은 뼈대에 rules만 다르다.

- **Nest**: 메시지를 보낼 때마다 권한을 다시 확인하고 Redis 이벤트만 믿지 않는다. 같은 이벤트가 두 번 와도 한 번만 처리한다.
- **앱**: 토큰 재발급 요청을 하나로 모으고, 참가 버튼 연타를 막는다. 정원 같은 값은 앱에서 계산하지 않고 서버 값만 보여준다. 디자인은 피그마에 있으니 Figma 연결을 넣는다.

## 3. 감사 진행 방식

감사 지시문(12단계, 실제 코드 근거로 점검)은 코드가 아직 없어서 나눠 쓴다.

1. **PRD.md 작성** (완료): 감사의 기준 문서.
2. **설계 감사**: 코드 없이 PRD와 기술 구조만 보고 설계의 허점을 찾는다. 예: Redis Pub/Sub은 메시지를 저장하지 않아서 Nest가 재시작하는 동안의 참가 취소 이벤트가 사라질 수 있다.
3. **코드 감사**: 같은 지시문을 레포마다 `/audit` 스킬로 넣고, 코드가 생기면 실행한다.

감사 지시문의 "마감 시간이 지나면 모집이 종료된다"는 PRD에 맞춰 "모집 완료가 된다"로 고쳐서 넣는다.

## 4. 만드는 순서

docs 레포 → Spring → Nest → 앱 → 설계 감사

설계 감사를 하네스보다 먼저 할지는 아직 정하지 않았다. 먼저 하면 감사에서 바뀐 구조(예: Redis 이벤트 방식)를 하네스의 rules와 계약 문서에 처음부터 반영할 수 있다.
