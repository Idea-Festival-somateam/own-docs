# own-docs

OWN(운동 메이트)의 공통 문서 레포다. Spring 메인 서버, Nest 채팅 서버, 앱 레포가 이 레포를 git submodule로 `docs/`에 붙여서 같은 문서를 본다.

| 파일 | 내용 |
| --- | --- |
| `PRD.md` | 제품 규칙의 기준 문서 (v0.4). 규칙(BR), 기능(FR), 상태 전이, 미정 사항 |
| `contracts/` | 레포끼리 맞춰야 하는 약속. REST API, Socket.IO 이벤트, Redis 이벤트, 에러 코드 |
| `HARNESS.md` | 개발 방식. Claude Code 하네스 구성, 감사 진행 방식 |
| `DECISIONS.md` | 정한 순서대로 남긴 결정 기록 |
| `audit/AUDIT.md` | 아키텍처·안정성 감사 지시문 |
| `reviews/` | 디자인 비교 같은 검토 기록 |

## 고치는 방법

- PRD와 계약은 이 레포에서만 고친다. 서버·앱 레포의 `docs/` 안에서 직접 고치지 않는다.
- 계약(`contracts/`)을 바꾸면 영향받는 레포를 같이 고친다. 누가 맞춰야 하는지는 `contracts/README.md`에 있다.
- 노션 'OWN API 명세서'와 이 레포의 `contracts/api/`는 내용이 같아야 한다. 한쪽을 고치면 다른 쪽도 고친다.

## 다른 레포에 붙이기

GitHub에 이 레포를 올린 뒤, 서버·앱 레포에서:

```bash
git submodule add <이 레포 주소> docs
git commit -m "docs 서브모듈 추가"
```

이미 붙어 있는 레포를 처음 받을 때:

```bash
git clone --recurse-submodules <레포 주소>
# 이미 받았으면
git submodule update --init
```

문서가 바뀌었을 때 최신으로 맞추기:

```bash
git submodule update --remote docs
git commit -am "docs 최신으로"
```
