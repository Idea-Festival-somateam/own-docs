# 8. 에러 코드

> 세 레포(Spring, Nest, 앱)가 같이 쓰는 에러 코드 목록이다. 안내 문구는 초안이고 앱이 그대로 보여줘도 되는 말로 썼다.

## 에러 응답 형식

```json
{
  "code": "CAPACITY_FULL",
  "message": "정원이 다 찼어요.",
  "details": []
}
```

- code로 분기하고, message는 화면에 그대로 보여준다.
- details는 입력값 오류일 때 필드별 이유를 담는다. 예: [ { "field": "nickname", "reason": "DUPLICATED" } ]
- 서버 내부 예외나 개인정보는 message에 넣지 않는다 (PRD 10.4).
- Socket.IO는 ack의 error에 같은 형식으로 준다.

## 공통

| 코드 | HTTP | 언제 | 안내 문구 |
| --- | --- | --- | --- |
| INVALID_REQUEST | 400 | 입력값 형식·길이·필수값 오류 | 입력한 내용을 다시 확인해 주세요. |
| UNAUTHORIZED | 401 | 토큰이 없거나 잘못됨 | 다시 로그인해 주세요. |
| TOKEN_EXPIRED | 401 | Access 토큰 만료. 앱이 재발급 후 다시 요청 | (보여주지 않음) |
| FORBIDDEN | 403 | 권한 없음 | 권한이 없어요. |
| RATE_LIMITED | 429 | 요청이 너무 많음 | 잠시 후 다시 시도해 주세요. |
| INTERNAL_ERROR | 500 | 서버 오류 | 일시적인 오류가 생겼어요. 잠시 후 다시 시도해 주세요. |

## 회원·인증

| 코드 | HTTP | 언제 | 안내 문구 |
| --- | --- | --- | --- |
| EMAIL_ALREADY_REGISTERED | 409 | 이미 가입된 이메일 | 이미 가입된 이메일이에요. |
| CODE_RESEND_TOO_SOON | 429 | 1분 안에 재발송 | 1분 뒤에 다시 받을 수 있어요. |
| CODE_INVALID | 400 | 인증코드 불일치 | 인증코드가 맞지 않아요. (남은 횟수 n번) |
| CODE_EXPIRED | 400 | 5분 지남 | 인증코드가 만료됐어요. 새 코드를 받아 주세요. |
| CODE_ATTEMPTS_EXCEEDED | 400 | 5번 틀림 | 5번 틀려서 새 코드를 받아야 해요. |
| EMAIL_NOT_VERIFIED | 400 | 인증 없이 가입 시도 | 이메일 인증을 먼저 해 주세요. |
| NICKNAME_DUPLICATED | 409 | 닉네임 중복 | 이미 쓰고 있는 닉네임이에요. |
| PASSWORD_POLICY_VIOLATION | 400 | 비밀번호 규칙 위반 | 비밀번호는 8~16자로 영문, 숫자, 특수문자를 모두 넣어 주세요. |
| UNDER_AGE | 400 | 만 14세 미만 | 만 14세 이상만 가입할 수 있어요. |
| REQUIRED_TERMS_NOT_AGREED | 400 | 필수 약관 미동의 | 필수 약관에 동의해 주세요. |
| LOGIN_FAILED | 401 | 이메일·비밀번호 불일치 | 이메일 또는 비밀번호가 맞지 않아요. |
| REFRESH_TOKEN_INVALID | 401 | 잘못되거나 로그아웃된 Refresh 토큰 | 다시 로그인해 주세요. |
| REFRESH_TOKEN_EXPIRED | 401 | Refresh 토큰 만료 | 다시 로그인해 주세요. |

## 프로필

| 코드 | HTTP | 언제 | 안내 문구 |
| --- | --- | --- | --- |
| USER_NOT_FOUND | 404 | 없거나 탈퇴한 사용자 | 사용자를 찾을 수 없어요. |
| FILE_TOO_LARGE | 413 | 사진 5MB 초과 | 5MB 이하 사진만 올릴 수 있어요. |
| UNSUPPORTED_FILE_TYPE | 415 | jpg·png 아님 | jpg, png 사진만 올릴 수 있어요. |
| CANNOT_FOLLOW_SELF | 400 | 자기 자신을 팔로우 | 자기 자신은 팔로우할 수 없어요. |
| CANNOT_BLOCK_SELF | 400 | 자기 자신을 차단 | 자기 자신은 차단할 수 없어요. |
| BLOCKED_USER | 403 | 차단 관계라 팔로우·메시지 요청·참가 불가 | 이 사용자와는 할 수 없는 동작이에요. |

## 모집글

| 코드 | HTTP | 언제 | 안내 문구 |
| --- | --- | --- | --- |
| POST_NOT_FOUND | 404 | 없거나 삭제된 글 | 삭제됐거나 없는 모집글이에요. |
| NOT_POST_AUTHOR | 403 | 글 관리자가 아님 (개인 모집글은 작성자, 클럽 모집글은 클럽장과 지금도 운영진인 작성자) | 작성자만 할 수 있어요. |
| INVALID_SCHEDULE | 400 | 시간 규칙 위반. details의 reason: START_IN_PAST, START_TOO_FAR, END_BEFORE_START, DEADLINE_AFTER_START, DEADLINE_NOT_LATER (모집 연장) | 일정을 다시 확인해 주세요. |
| INVALID_CAPACITY | 400 | 정원 2~50 밖 | 정원은 2~50명으로 정해 주세요. |
| INVALID_CONDITION | 400 | 참가 조건 범위 오류 | 참가 조건을 다시 확인해 주세요. |
| CAPACITY_BELOW_CONFIRMED | 409 | 확정 인원보다 적게 줄임 | 지금 참가한 인원보다 적게 줄일 수 없어요. |
| POST_NOT_EDITABLE | 409 | 종료·취소된 글 수정 | 종료되거나 취소된 모집글은 바꿀 수 없어요. |
| REOPEN_DECISION_REQUIRED | 409 | 일정 변경 시 재모집 여부 필요 | (앱이 재모집할지 물어봄) |
| POST_HAS_PARTICIPANTS | 409 | 참가자 있는데 삭제 | 참가자가 있어서 삭제 대신 모집 취소를 해야 해요. |
| POST_HAS_NO_PARTICIPANTS | 409 | 참가자 없는데 모집 취소 | 참가자가 없으면 삭제할 수 있어요. |
| POST_ALREADY_STARTED | 409 | 시작 후 삭제·취소 | 이미 시작한 모임은 취소할 수 없어요. |
| TOO_MANY_IMAGES | 400 | 모집글 사진 4장 이상 | 사진은 3장까지 올릴 수 있어요. |
| DEADLINE_NOT_EXTENDABLE | 409 | 마감만 미룰 수 없는 글 (마감 시간을 정하지 않음, 정원이 참, 시작·종료·취소됨) | 마감 시간을 미룰 수 없는 모임이에요. |

## 참가

| 코드 | HTTP | 언제 | 안내 문구 |
| --- | --- | --- | --- |
| POST_NOT_OPEN | 409 | 모집 중이 아님 | 지금은 신청을 받지 않는 모임이에요. |
| DEADLINE_PASSED | 409 | 마감 시간 지남 | 신청이 마감됐어요. |
| OWN_POST | 409 | 내 글에 신청 | 내가 만든 모임이에요. |
| CONDITION_NOT_MET | 403 | 참가 조건 미충족. details의 field: level, gender, age, attendanceRate | 참가 조건에 맞지 않아요. |
| LEVEL_NOT_SET | 409 | 이 종목의 수준을 설정 안 함. 앱이 수준을 입력받아 저장한 뒤 다시 신청 | 이 종목의 운동 수준을 먼저 설정해 주세요. |
| CAPACITY_FULL | 409 | 정원 참 | 정원이 다 찼어요. |
| NOT_PARTICIPATING | 404 | 참가하지 않은 모임 취소 | 참가하지 않은 모임이에요. |
| CANCEL_DEADLINE_PASSED | 409 | 마감 후 참가 취소 | 마감 시간이 지나 취소할 수 없어요. |

## 클럽

| 코드 | HTTP | 언제 | 안내 문구 |
| --- | --- | --- | --- |
| CLUB_NOT_FOUND | 404 | 없거나 해체된 클럽 | 없어졌거나 찾을 수 없는 클럽이에요. |
| CLUB_NAME_DUPLICATED | 409 | 클럽 이름 중복 | 이미 있는 클럽 이름이에요. |
| INVALID_CLUB_CAPACITY | 400 | 클럽 정원 2~100 밖 | 클럽 정원은 2~100명으로 정해 주세요. |
| CLUB_CAPACITY_BELOW_MEMBERS | 409 | 현재 인원보다 적게 줄임 | 지금 인원보다 적게 줄일 수 없어요. |
| NOT_CLUB_MEMBER | 403 | 클럽 멤버가 아님 | 클럽 멤버만 할 수 있어요. |
| NOT_CLUB_STAFF | 403 | 클럽장·운영진이 아님 | 클럽장과 운영진만 할 수 있어요. |
| NOT_CLUB_LEADER | 403 | 클럽장이 아님. 운영진이 운영진을 강퇴할 때도 | 클럽장만 할 수 있어요. |
| CLUB_FULL | 409 | 클럽 정원 참 (바로 가입, 가입 승인) | 클럽 정원이 다 찼어요. |
| CLUB_KICKED | 403 | 강퇴된 클럽에 가입, 그 클럽 모집글에 참가 | 강퇴된 클럽이라 가입하거나 참가할 수 없어요. |
| CLUB_LEADER_CANNOT_LEAVE | 409 | 클럽장이 나가려 함 | 클럽장을 넘기거나 클럽을 해체해야 나갈 수 있어요. |
| CANNOT_TARGET_LEADER | 400 | 클럽장을 강퇴하거나 역할을 바꾸려 함. 클럽장이 자기 클럽에 타임아웃 해제를 요청하거나 자기 요청을 처리함 | 클럽장에게는 할 수 없는 동작이에요. |
| CLUB_MEMBER_NOT_FOUND | 404 | 대상이 클럽 멤버가 아님 | 클럽에 없는 멤버예요. |
| CLUB_JOIN_REQUEST_NOT_FOUND | 404 | 없는 가입 신청, 취소할 신청이 없음 | 가입 신청을 찾을 수 없어요. |
| CLUB_JOIN_REQUEST_NOT_PENDING | 409 | 이미 처리·만료·취소된 신청 | 이미 처리된 가입 신청이에요. |
| CLUB_MEMBERS_ONLY | 403 | 멤버만 모집글에 그 클럽이나 연합 클럽의 멤버가 아닌 사람이 신청 | 클럽 멤버만 참가할 수 있는 모임이에요. |
| CLUB_SPORT_MISMATCH | 400 | 클럽 모집글의 종목이 클럽과 다름 | 클럽 종목으로만 모집글을 쓸 수 있어요. |
| CLUB_HAS_ACTIVE_POSTS | 409 | 모집 중·모집 완료인 클럽 모집글이 있는데 해체 | 끝나지 않은 클럽 모집글이 있어서 해체할 수 없어요. |
| CLUB_HAS_OPEN_RECORDS | 409 | 출석 기록 기한이나 평가 기한이 남은 모임이 있는데 해체 | 출석이나 평가가 끝나지 않은 모임이 있어서 해체할 수 없어요. |

## 연합

| 코드 | HTTP | 언제 | 안내 문구 |
| --- | --- | --- | --- |
| CANNOT_ALLY_SELF | 400 | 자기 클럽에 연합 요청 | 자기 클럽과는 연합할 수 없어요. |
| ALREADY_ALLIED | 409 | 이미 연합한 클럽에 요청 | 이미 연합한 클럽이에요. |
| ALLIANCE_REQUEST_ALREADY_PENDING | 409 | 두 클럽 사이에 대기 중인 요청이 있음 (상대가 보낸 것 포함) | 이미 대기 중인 연합 요청이 있어요. |
| ALLIANCE_REQUEST_NOT_FOUND | 404 | 없거나 받은 요청이 아님 | 연합 요청을 찾을 수 없어요. |
| ALLIANCE_REQUEST_NOT_PENDING | 409 | 이미 처리됐거나 만료된 요청 | 이미 처리된 연합 요청이에요. |
| ALLIANCE_NOT_FOUND | 404 | 없거나 풀린 연합 | 연합을 찾을 수 없어요. |

## 출석·활약 평가

| 코드 | HTTP | 언제 | 안내 문구 |
| --- | --- | --- | --- |
| NO_GAME_RECORD | 409 | 개인 모집글이나 모집 취소된 글 | 기록을 남기지 않는 모임이에요. |
| NOT_ATTENDANCE_RECORDER | 403 | 출석 기록 담당이 아님 | 출석을 고칠 권한이 없어요. |
| POST_NOT_ENDED | 409 | 모임이 끝나기 전에 출석 기록 | 모임이 끝난 뒤에 기록할 수 있어요. |
| ATTENDANCE_DEADLINE_PASSED | 409 | 모임 종료 48시간 뒤에 출석 기록, 대리인 지정·해제 | 출석을 기록할 수 있는 기한이 지났어요. |
| LEADER_IS_PARTICIPANT | 409 | 클럽장이 참가한 모임에 대리인 지정 | 클럽장이 참가한 모임에는 대리인을 정할 수 없어요. |
| INVALID_DEPUTY | 400 | 대리인이 경기 참가자이면서 클럽 멤버인 사람이 아님 | 이 모임에 참가하는 클럽 멤버만 대리인이 될 수 있어요. |
| QR_NOT_AVAILABLE | 409 | 시작 30분 전부터 종료까지가 아닐 때, 취소된 글 | 지금은 QR 출석을 할 수 없어요. |
| QR_TOO_FAR | 409 | 방장이 모임 좌표에서 300m 밖 | 모임 장소에서 300m 안에 있어야 QR을 만들 수 있어요. |
| INVALID_QR | 400 | 틀렸거나 아직 만들지 않은 QR | 이 모임의 출석 QR이 아니에요. |
| ATTENDANCE_QR_NOT_OPENED | 409 | QR을 만들지 않은 모임의 출석 수정 | QR 출석을 하지 않은 모임은 출석을 기록할 수 없어요. |
| HOST_ABSENT_NOT_AVAILABLE | 409 | 시작 15분 전, QR이 있음, 기한 지남 | 지금은 방장이 안 왔다고 알릴 수 없어요. |
| HOST_ABSENT_CONFIRMED | 409 | 방장 노쇼 처리 뒤에 QR 만들기 | 방장이 오지 않은 것으로 처리된 모임이에요. |
| NOT_ATTENDED | 403 | 출석하지 않은 사람이 평가·투표 | 이 모임에 출석한 사람만 할 수 있어요. |
| REVIEW_NOT_OPEN | 409 | 출석이 기록되기 전에 평가·투표 | 출석이 기록되면 평가할 수 있어요. |
| REVIEW_DEADLINE_PASSED | 409 | 평가 기한이 지남 | 평가할 수 있는 기한이 지났어요. |
| CANNOT_REVIEW_SELF | 400 | 자기 자신을 평가·투표 | 자기 자신은 평가하거나 투표할 수 없어요. |
| REVIEW_TARGET_NOT_FOUND | 404 | 대상이 경기 참가자가 아님 | 이 모임에 참가하지 않은 사람이에요. |
| REVIEW_TARGET_ABSENT | 409 | 불참한 사람에게 활약 평가·투표 | 불참한 사람에게는 댓글만 남길 수 있어요. |

## AI 검사·타임아웃

| 코드 | HTTP | 언제 | 안내 문구 |
| --- | --- | --- | --- |
| CONTENT_FLAGGED | 400 | 댓글이나 고친 홍보 문구가 AI 검사에 걸림. details의 field: comment, message. reason: ModerationCategory | 쓸 수 없는 표현이 있어요. 고쳐서 다시 시도해 주세요. |
| MODERATION_UNAVAILABLE | 503 | AI 검사가 답하지 않아서 저장하거나 보내지 않음 | 잠시 뒤 다시 시도해 주세요. |
| USER_TIMED_OUT | 403 | 타임아웃 중에 댓글, 채팅, 메시지 요청을 씀. details의 timeoutUntil에 끝나는 시간 | 지금은 댓글과 채팅을 쓸 수 없어요. |
| NOT_TIMED_OUT | 409 | 타임아웃이 아닌데 해제 요청 | 지금은 타임아웃 중이 아니에요. |
| RELEASE_REQUEST_ALREADY_SENT | 409 | 이 타임아웃에서 그 클럽에 이미 해제 요청을 보냄 | 이 클럽에는 이미 해제를 요청했어요. |
| RELEASE_REQUEST_NOT_FOUND | 404 | 없거나 다른 클럽의 해제 요청 | 해제 요청을 찾을 수 없어요. |
| RELEASE_REQUEST_NOT_PENDING | 409 | 이미 처리했거나 만료된 해제 요청 | 이미 처리된 해제 요청이에요. |

## 홍보

| 코드 | HTTP | 언제 | 안내 문구 |
| --- | --- | --- | --- |
| PROMOTION_ALREADY_SENT | 409 | 이미 홍보를 보낸 글 (자동 홍보 포함) | 홍보는 모집글마다 한 번만 보낼 수 있어요. |
| PROMOTION_AUDIENCE_NOT_ALLOWED | 400 | 이 글에서 고를 수 없는 대상 | 이 모집글은 고른 대상에게 홍보할 수 없어요. |
| PROMOTION_NO_TARGET | 409 | 홍보를 받을 사람과 클럽이 없음 | 지금은 홍보를 받을 사람이 없어요. |

## 추천·AI

| 코드 | HTTP | 언제 | 안내 문구 |
| --- | --- | --- | --- |
| MESSAGE_TOO_LONG | 400 | AI 500자, 채팅·메시지 요청 1000자 초과 | 글자 수를 줄여 주세요. |
| AI_TIMEOUT | 504 | Claude 응답 지연 | AI 추천이 늦어지고 있어요. 잠시 후 다시 시도해 주세요. |
| AI_UNAVAILABLE | 503 | Claude 장애, 빈 응답, 형식 오류 | 지금은 AI 추천을 쓸 수 없어요. 잠시 후 다시 시도해 주세요. |

## AI 영상 등급

| 코드 | HTTP | 언제 | 안내 문구 |
| --- | --- | --- | --- |
| VIDEO_CONSENT_REQUIRED | 409 | 동의 없이 처음 분석 요청. 앱이 동의 화면을 보여준 뒤 다시 보냄 | AI 영상 분석에 먼저 동의해 주세요. |
| INVALID_FRAME_COUNT | 400 | 사진 수가 정한 범위 밖 | 사진 수가 맞지 않아요. 영상을 다시 골라 주세요. |
| VIDEO_ANALYSIS_NOT_FOUND | 404 | 없거나 지웠거나 남의 분석 | 분석 결과를 찾을 수 없어요. |

분석에 실패한 이유(NO_PERSON 등)는 에러가 아니라 분석 결과의 failureReason이다. 13. AI 영상 등급에 있다.

## 알림

| 코드 | HTTP | 언제 | 안내 문구 |
| --- | --- | --- | --- |
| NOTIFICATION_NOT_FOUND | 404 | 없거나 남의 알림 | 알림을 찾을 수 없어요. |
| REQUIRED_NOTIFICATION | 400 | 필수 알림 끄기 | 필수 알림은 끌 수 없어요. |

## 채팅

| 코드 | HTTP | 언제 | 안내 문구 |
| --- | --- | --- | --- |
| ROOM_NOT_FOUND | 404 | 없는 채팅방 | 채팅방을 찾을 수 없어요. |
| NOT_ROOM_MEMBER | 403 | 방 멤버가 아님 (참가 취소, 클럽 나가기·강퇴, 연합 방에서 운영진 해제 포함) | 이 채팅방에 참여하고 있지 않아요. |
| ROOM_READ_ONLY | 409 | 종료된 모임 방에 전송 | 종료된 모임이라 메시지를 보낼 수 없어요. |
| ROOM_CLOSED | 409 | 모집 취소된 방, 해체된 클럽 방, 풀린 연합 방, 나가서 닫힌 1:1 방 | 닫힌 채팅방이라 메시지를 보낼 수 없어요. |
| DIRECT_BLOCKED | 403 | 차단으로 막힌 1:1 방에 전송 | 이 사용자와는 대화할 수 없어요. |
| NOT_DIRECT_ROOM | 400 | 모임·클럽·연합 채팅방을 나가기로 나가려 함 | 이 채팅방은 모임 참가를 취소하거나 클럽을 나가야 나갈 수 있어요. |
| CANNOT_REQUEST_SELF | 400 | 자기 자신에게 메시지 요청 | 자기 자신에게는 요청할 수 없어요. |
| REQUEST_NOT_FOUND | 404 | 없거나 내 요청이 아님 | 요청을 찾을 수 없어요. |
| REQUEST_ALREADY_PENDING | 409 | 이미 대기 중인 요청이 있음 | 이미 보낸 요청이 있어요. |
| REQUEST_REJECTED | 409 | 거절당해서 다시 요청 불가 | 이 사용자에게는 다시 요청할 수 없어요. |
| REQUEST_NOT_PENDING | 409 | 이미 처리됐거나 만료된 요청 | 이미 처리된 요청이에요. |
| DIRECT_ROOM_EXISTS | 409 | 이미 열린 1:1 방이 있음. details에 roomId | 이미 대화 중이에요. |
| MESSAGE_EMPTY | 400 | 빈 메시지 | 메시지를 입력해 주세요. |
| NOT_MESSAGE_SENDER | 403 | 남의 메시지 삭제 | 내 메시지만 삭제할 수 있어요. |
