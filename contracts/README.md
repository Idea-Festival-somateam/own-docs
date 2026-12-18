# 계약 문서

레포끼리 맞춰야 하는 약속이다. 노션 'OWN API 명세서'를 페이지별로 옮겼다 (2026-12-17, PRD v0.4 기준).

| 파일 | 내용 | 누가 맞춰야 하나 |
| --- | --- | --- |
| `api/00-common.md` | 서버 주소, 공통 규칙, 페이지네이션, 권한 표기, 공통 값(enum), 공통 객체, 정한 세부 값 | 세 레포 모두 |
| `api/01-auth.md` | 회원·인증 REST, 토큰 | 앱 ↔ Spring |
| `api/02-profile.md` | 프로필, 팔로우, 주최 모임 REST | 앱 ↔ Spring |
| `api/03-posts.md` | 모집글, 참가, 모집글 사진 REST | 앱 ↔ Spring |
| `api/04-recommendation-ai.md` | 조건 추천, AI 챗봇 REST | 앱 ↔ Spring |
| `api/05-mypage-notification.md` | 마이페이지, 알림, 알림 설정, 차단 REST | 앱 ↔ Spring |
| `api/06-chat.md` | 채팅 REST, 메시지 요청, Socket.IO 이벤트 | 앱 ↔ Nest |
| `api/07-server-to-server.md` | Redis 이벤트 (Spring → Nest), Spring 내부 API (Nest → Spring) | Spring ↔ Nest |
| `api/08-error-codes.md` | 에러 응답 형식과 코드 목록 | 세 레포 모두 |

## 아직 없는 계약

- **JWT 설정**: Access 30분, Refresh 14일, 재발급마다 Refresh 회전은 정했다 (`api/00-common.md` 정한 세부 값). 서명 알고리즘, 클레임 이름, 키 공유 방식은 정하지 않았다. Spring과 Nest가 같은 토큰을 검증하므로 정하면 여기에 `jwt.md`로 추가한다.
