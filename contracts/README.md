# 계약 문서

레포끼리 맞춰야 하는 약속이다. 노션 'OWN API 명세서'를 페이지별로 옮겼다 (2026-12-17, PRD v0.4 기준).

| 파일 | 내용 | 누가 맞춰야 하나 |
| --- | --- | --- |
| `api/00-common.md` | 서버 주소, 공통 규칙, 페이지네이션, 권한 표기, 공통 값(enum), 공통 객체, 정한 세부 값 | 세 레포 모두 |
| `api/01-auth.md` | 회원·인증 REST, 토큰 | 앱 ↔ Spring |
| `api/02-profile.md` | 프로필, 팔로우, 주최 모임, 종목·지역 목록(지역 3단계 포함) REST | 앱 ↔ Spring |
| `api/03-posts.md` | 모집글, 참가, 모집글 사진 REST | 앱 ↔ Spring |
| `api/04-recommendation-ai.md` | 조건 추천, AI 챗봇 REST | 앱 ↔ Spring |
| `api/05-mypage-notification.md` | 마이페이지, 알림, 알림 설정, 차단 REST | 앱 ↔ Spring |
| `api/06-chat.md` | 채팅 REST, 메시지 요청, Socket.IO 이벤트 | 앱 ↔ Nest |
| `api/07-server-to-server.md` | Redis 이벤트 (Spring → Nest), Spring 내부 API (Nest → Spring) | Spring ↔ Nest |
| `api/09-club.md` | 클럽 만들기, 찾기, 가입, 멤버와 역할, 연합 REST. `PRD-v2-club.md`(팀 합의 전 초안) 기준 | 앱 ↔ Spring |
| `api/10-game-record.md` | 클럽 모집글의 출석, 대리인, 활약 평가, MVP, 댓글, 경기 결과 REST. `PRD-v2-club.md`(팀 합의 전 초안) 기준 | 앱 ↔ Spring |
| `api/11-moderation.md` | AI 검사 규칙, 걸린 횟수와 타임아웃, 해제 요청 REST. `PRD-v2-club.md`(팀 합의 전 초안) 기준 | 앱 ↔ Spring. 검사와 막기 규칙은 Nest도 |
| `api/12-promotion.md` | 인원 부족 알림, 홍보 문구, 홍보 보내기, 자동 홍보 REST. `PRD-v2-club.md`(팀 합의 전 초안) 기준 | 앱 ↔ Spring |
| `api/13-video-grade.md` | 영상 동작 목록, 사진 분석, AI 영상 등급 REST. `PRD-v2-club.md`, `PRD-v2-video-rubric.md`(팀 합의 전 초안) 기준 | 앱 ↔ Spring |
| `jwt.md` | JWT 서명(RS256)·클레임·키, 검증과 실패 응답, Refresh 회전·재사용 감지, 로그아웃 | Spring ↔ Nest |
| `api/08-error-codes.md` | 에러 응답 형식과 코드 목록 | 세 레포 모두 |
