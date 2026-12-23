# 9. 클럽

> Spring 메인 서버 · 공통 규칙과 공통 값은 상위 페이지 'OWN API 명세서' 참고 · 기준 문서: `PRD-v2-club.md` (팀 합의 전 초안). 아래의 'PRD v2 BR-n'은 그 문서의 규칙이다.

클럽 만들기, 찾기, 가입, 멤버와 역할, 연합을 다룬다. 클럽 모집글은 3. 모집글·참가의 '클럽 모집글'에 있다. 출석과 활약 평가는 10. 출석·활약 평가에 있다. 타임아웃 해제 요청은 11. AI 검사·타임아웃에 있다.

| 메서드 | 경로 | 권한 | 설명 |
| --- | --- | --- | --- |
| GET | /v1/clubs | 공개 | 클럽 목록·이름 검색 |
| GET | /v1/clubs/recommended | 회원 | 맞춤 추천 |
| GET | /v1/me/clubs | 회원 | 내 클럽 (가입한 클럽, 신청 중인 클럽) |
| POST | /v1/clubs/images | 회원 | 클럽 사진 올리기 |
| POST | /v1/clubs | 회원 | 클럽 만들기 |
| GET | /v1/clubs/{clubId} | 공개 | 클럽 상세 |
| PATCH | /v1/clubs/{clubId} | 클럽장·운영진 | 클럽 정보 수정 |
| DELETE | /v1/clubs/{clubId} | 클럽장 | 해체 |
| POST | /v1/clubs/{clubId}/members | 회원 | 가입 또는 가입 신청 |
| DELETE | /v1/clubs/{clubId}/members/me | 클럽 멤버 | 나가기 |
| GET | /v1/clubs/{clubId}/members | 클럽 멤버 | 멤버 목록 |
| DELETE | /v1/clubs/{clubId}/members/{userId} | 클럽장·운영진 | 강퇴 |
| GET | /v1/clubs/{clubId}/join-requests | 클럽장·운영진 | 대기 중인 가입 신청 목록 |
| POST | /v1/clubs/{clubId}/join-requests/{requestId}/approve | 클럽장·운영진 | 가입 승인 |
| POST | /v1/clubs/{clubId}/join-requests/{requestId}/reject | 클럽장·운영진 | 가입 거절 |
| DELETE | /v1/clubs/{clubId}/join-requests/me | 회원 | 내 가입 신청 취소 |
| GET | /v1/clubs/{clubId}/kicked-members | 클럽장·운영진 | 강퇴 목록 |
| DELETE | /v1/clubs/{clubId}/kicked-members/{userId} | 클럽장·운영진 | 강퇴 목록에서 풀기 |
| PUT | /v1/clubs/{clubId}/staff/{userId} | 클럽장 | 운영진 지정 |
| DELETE | /v1/clubs/{clubId}/staff/{userId} | 클럽장 | 운영진 해제 |
| PUT | /v1/clubs/{clubId}/leader | 클럽장 | 클럽장 넘기기 |
| GET | /v1/clubs/{clubId}/alliances | 공개 | 연합 클럽 목록 |
| DELETE | /v1/clubs/{clubId}/alliances/{allianceId} | 클럽장 | 연합 풀기 |
| POST | /v1/clubs/{clubId}/alliance-requests | 클럽장 | 연합 요청 보내기 |
| GET | /v1/clubs/{clubId}/alliance-requests | 클럽장 | 받은 요청, 보낸 요청 목록 |
| POST | /v1/clubs/{clubId}/alliance-requests/{requestId}/accept | 클럽장 | 연합 수락 |
| POST | /v1/clubs/{clubId}/alliance-requests/{requestId}/reject | 클럽장 | 연합 거절 |

모든 API에 공통이다.

- 없거나 해체된 클럽이면 CLUB_NOT_FOUND (404).
- 권한은 서버가 요청마다 다시 확인한다. 클럽 멤버가 아니면 NOT_CLUB_MEMBER (403), 클럽장·운영진이 아니면 NOT_CLUB_STAFF (403), 클럽장이 아니면 NOT_CLUB_LEADER (403).

---

## 클럽 객체

### ClubSummary (목록·카드용)

```json
{
  "clubId": 15,
  "name": "북구 셔틀콕",
  "sport": "BADMINTON",
  "sportOther": null,
  "region": "12300",
  "imageUrl": null,
  "memberCount": 12,
  "capacity": 30,
  "joinType": "APPROVAL"
}
```

- memberCount와 capacity는 클럽장을 포함한다 (PRD v2 BR-33).
- imageUrl은 사진이 없으면 null.

### ClubDetail (상세)

ClubSummary 필드 전부 + 아래 필드

```json
{
  "description": "주말마다 칩니다. 초보도 환영해요.",
  "leader": { "userId": 7, "nickname": "셔틀콕", "profileImageUrl": null },
  "myRole": "NONE",
  "myJoinRequest": null,
  "joinable": { "available": true, "reason": null },
  "createdAt": "2026-12-23T21:00:00+09:00"
}
```

- description은 소개가 없으면 null.
- myRole: ClubRole 또는 NONE (멤버가 아님). 로그인 안 했으면 null.
- myJoinRequest: 내 대기 중인 신청. 없거나 로그인 안 했으면 null. 형식은 { requestId, status, createdAt, expiresAt }.
- joinable: 지금 가입하거나 신청할 수 있는지. reason은 CLUB_FULL, CLUB_KICKED 중 하나다. 앱은 버튼을 끄고 이유를 보여준다.
  - 로그인 안 했거나, 이미 멤버거나, '승인 후 가입' 클럽에 이미 신청 중이면 null이다. 앱은 myRole과 myJoinRequest를 본다.
  - '승인 후 가입' 클럽은 정원이 차도 신청할 수 있어서 available이 true다 (PRD v2 BR-33, 12장).
- 채팅방 ID는 주지 않는다. Spring은 방 ID를 모른다. 앱은 GET /v1/chat/rooms?type=CLUB에서 club.clubId가 같은 방을 찾는다.
- 멤버 목록은 넣지 않는다. 클럽 멤버만 볼 수 있다 (PRD v2 BR-48).

---

## GET /v1/clubs

쿼리

| 이름 | 설명 |
| --- | --- |
| q | 클럽 이름에 들어 있는 말. 영문 대소문자는 구분하지 않는다 |
| region | Region (시·군·구 코드). 여러 개는 쉼표로 (12300,12330). 없는 코드가 있으면 INVALID_REQUEST |
| sport | Sport. 여러 개는 쉼표로 |
| page, size | 페이지 번호 방식 |

응답 200: 페이지 응답, content는 ClubSummary 배열

- 최근에 만든 순.
- 결과가 없으면 content가 빈 배열이다.
- 차단 관계인 사람의 클럽도 나온다. 차단 관계여도 같은 클럽에 가입할 수 있다 (PRD v2 BR-39).

## GET /v1/clubs/recommended

쿼리: page, size

응답 200: 페이지 응답, content는 ClubSummary 배열

- 종목이 내 관심 종목 중 하나이고 지역이 내 활동 지역 중 하나인 클럽. 최근에 만든 순 (PRD v2 BR-112).
- 이미 가입한 클럽, 강퇴된 클럽, 기타(OTHER) 종목 클럽은 뺀다. 신청 중인 클럽은 나올 수 있다.
- 관심 종목이나 활동 지역이 없으면 빈 배열이다.

## GET /v1/me/clubs

쿼리: status (JOINED 기본, PENDING), page, size

응답 200: 페이지 응답

```json
{
  "content": [
    {
      "club": { "clubId": 15, "name": "북구 셔틀콕" },
      "myRole": "MEMBER",
      "joinedAt": "2026-12-23T21:10:00+09:00",
      "joinRequest": null
    }
  ],
  "page": 0, "size": 20, "totalElements": 1, "totalPages": 1, "hasNext": false
}
```

(club은 실제로는 ClubSummary 전체)

- JOINED: 가입한 클럽. 최근에 가입한 순. joinRequest는 null.
- PENDING: 가입 신청이 대기 중인 클럽. 최근에 신청한 순. myRole은 NONE, joinedAt은 null, joinRequest는 { requestId, status, createdAt, expiresAt }.

## POST /v1/clubs/images

요청: multipart/form-data, 파일 필드 이름은 file (한 장)

응답 201

```json
{ "imageUrl": "https://{s3-host}/club/7_1734400000.jpg" }
```

- 형식, 크기, 위치 정보 지우기는 프로필 사진과 같다 (PRD v2 BR-34).
- 사진 올리기는 사용자당 하루 30번까지다. 프로필·모집글 사진과 합쳐서 센다. 넘으면 RATE_LIMITED.
- 클럽에 붙이는 일은 만들기와 수정의 imageUrl이 맡는다.

에러: FILE_TOO_LARGE (413), UNSUPPORTED_FILE_TYPE (415), RATE_LIMITED (429), INVALID_REQUEST (400)

## POST /v1/clubs

요청

```json
{
  "name": "북구 셔틀콕",
  "sport": "BADMINTON",
  "sportOther": null,
  "region": "12300",
  "description": "주말마다 칩니다. 초보도 환영해요.",
  "imageUrl": null,
  "capacity": 30,
  "joinType": "APPROVAL"
}
```

응답 201: ClubDetail (myRole은 LEADER)

- 회원이면 누구나, 개수 제한 없이 만든다. 만든 사람이 클럽장이 된다 (PRD v2 BR-35).
- name: 2~20자. 한글, 영문, 숫자, 밑줄(_), 띄어쓰기. 앞뒤 띄어쓰기는 지우고 저장한다. 영문 대소문자나 띄어쓰기만 다르면 같은 이름으로 본다 (PRD v2 BR-34).
- sport: 하나만. OTHER면 sportOther(2~20자)가 필수다. 만든 뒤에는 바꿀 수 없다 (PRD v2 BR-31).
- region: 필수, Region(시·군·구 코드) 하나 (PRD v2 BR-32). 없는 코드면 INVALID_REQUEST.
- description: 선택, 150자 이하. 자기소개와 같은 방법으로 센다.
- imageUrl: 선택. 본인이 POST /v1/clubs/images로 올리고 받은 주소만 된다. 아니면 INVALID_REQUEST.
- capacity: 클럽장 포함 2~100 (PRD v2 BR-33).
- joinType: 필수 (PRD v2 BR-36).
- 저장되면 club.created 이벤트가 나가고 Nest가 클럽 채팅방을 만든다 (PRD v2 BR-49).

에러: CLUB_NAME_DUPLICATED (409), INVALID_CLUB_CAPACITY (400), INVALID_REQUEST (400)

## GET /v1/clubs/{clubId}

응답 200: ClubDetail

에러: CLUB_NOT_FOUND (404)

## PATCH /v1/clubs/{clubId}

요청 (보낸 필드만 바뀐다)

```json
{ "capacity": 40, "joinType": "INSTANT" }
```

응답 200: ClubDetail

- 바꿀 수 있는 필드: name, region, description, imageUrl, capacity, joinType (PRD v2 BR-43).
- 필드를 빼거나 null을 보내면 그대로다. description과 imageUrl은 빈 문자열("")을 보내면 지운다.
- sport나 sportOther를 보내면 INVALID_REQUEST.
- capacity는 현재 인원 이상이다. 같은 순간에 가입이 들어와도 인원이 정원을 넘지 않는다.
- joinType을 INSTANT로 바꿔도 대기 중인 신청은 그대로 둔다. 클럽장과 운영진이 계속 승인·거절할 수 있고, 신청한 사람이 가입을 다시 누르면 바로 가입된다.
- 이름만 대소문자나 띄어쓰기를 바꾸는 것은 된다.

에러: NOT_CLUB_STAFF (403), CLUB_NAME_DUPLICATED (409), INVALID_CLUB_CAPACITY (400), CLUB_CAPACITY_BELOW_MEMBERS (409), INVALID_REQUEST (400)

## DELETE /v1/clubs/{clubId}

응답 204

- 클럽장만 한다 (PRD v2 BR-47). 멤버가 남아 있어도 된다.
- 대기 중인 가입 신청도 없어진다. 해체된 클럽의 이름은 다시 쓸 수 있다.
- club.disbanded 이벤트로 클럽 채팅방이 닫힌다.
- 맺고 있던 연합은 모두 풀리고, 대기 중인 연합 요청은 보낸 것도 받은 것도 없어진다. 연합마다 상대 클럽장에게 ALLIANCE_ENDED 알림이 가고 alliance.ended 이벤트로 연합 채팅방이 닫힌다.
- 끝나지 않은 클럽 모집글(모집 중, 모집 완료)이 있으면 CLUB_HAS_ACTIVE_POSTS다. 먼저 취소하거나 삭제하거나, 끝나야 한다. 종료 시간이 지났으면 끝난 것으로 본다.
- 끝났거나 취소된 클럽 모집글은 남는다. 그 글의 club은 null이 된다.
- 끝난 모임의 출석 기록 기한이나 평가 기한이 남았으면 CLUB_HAS_OPEN_RECORDS다. 기한은 10. 출석·활약 평가의 '시간'에 있다.

에러: NOT_CLUB_LEADER (403), CLUB_HAS_ACTIVE_POSTS (409), CLUB_HAS_OPEN_RECORDS (409)

---

## POST /v1/clubs/{clubId}/members

요청 본문 없음

응답 201 ('바로 가입' 클럽)

```json
{ "clubId": 15, "result": "JOINED", "myRole": "MEMBER", "joinRequest": null }
```

응답 201 ('승인 후 가입' 클럽)

```json
{
  "clubId": 15,
  "result": "REQUESTED",
  "myRole": "NONE",
  "joinRequest": { "requestId": 70, "status": "PENDING", "createdAt": "2026-12-23T21:10:00+09:00", "expiresAt": "2026-12-30T21:10:00+09:00" }
}
```

- 앱은 화면에 있던 joinType이 아니라 result를 보고 다음 화면을 정한다. 그 사이에 가입 방식이 바뀔 수 있다.
- INSTANT: 자리가 있으면 바로 멤버가 된다. 동시에 가입해도 정원을 넘지 않는다. 대기 중이던 내 신청이 있으면 같이 끝낸다. 이때 승인 알림은 보내지 않는다.
- APPROVAL: 대기 중인 신청을 만든다. 정원이 차도 신청은 받는다 (PRD v2 BR-33). 클럽장과 운영진에게 CLUB_JOIN_REQUESTED 알림.
- 신청은 7일 뒤 만료된다. 거절되거나 만료되거나 취소한 뒤에는 다시 신청할 수 있다 (PRD v2 BR-38).
- 이미 멤버면 200과 현재 상태를 준다. '승인 후 가입' 클럽에 이미 신청 중이면 200과 그 신청을 준다. 재시도해도 안전하다.
- 차단 관계인 사람이 있는 클럽에도 가입할 수 있다 (PRD v2 BR-39).
- 멤버가 되면 club.joined 이벤트로 클럽 채팅방에 들어간다.

에러: CLUB_FULL (409, INSTANT만), CLUB_KICKED (403)

## DELETE /v1/clubs/{clubId}/members/me

응답 204

- 클럽장은 나갈 수 없다. 클럽장을 넘기거나 해체한다 (PRD v2 BR-45).
- 나간 사람은 강퇴 목록에 들어가지 않는다. 다시 가입할 수 있다.
- club.left 이벤트 (reason LEFT)로 클럽 채팅방에서 나간다.
- 운영진이었으면 연합 채팅방에서도 빠진다 (alliance.left).

에러: NOT_CLUB_MEMBER (403), CLUB_LEADER_CANNOT_LEAVE (409)

## GET /v1/clubs/{clubId}/members

쿼리: page, size

응답 200: 페이지 응답

```json
{
  "content": [
    { "userId": 7, "nickname": "셔틀콕", "profileImageUrl": null, "role": "LEADER", "joinedAt": "2026-12-23T21:00:00+09:00" }
  ],
  "page": 0, "size": 20, "totalElements": 1, "totalPages": 1, "hasNext": false
}
```

- 클럽장, 운영진, 멤버 순. 같은 역할이면 먼저 가입한 순.

에러: NOT_CLUB_MEMBER (403)

## DELETE /v1/clubs/{clubId}/members/{userId}

응답 204

- 운영진은 일반 멤버만, 클럽장은 운영진과 멤버를 내보낼 수 있다 (PRD v2 BR-43, BR-44). 운영진이 운영진을 내보내려 하면 NOT_CLUB_LEADER.
- 클럽장은 내보낼 수 없다 (CANNOT_TARGET_LEADER).
- 강퇴된 사람은 강퇴 목록에 들어가고, 풀어 줄 때까지 다시 가입할 수 없다 (PRD v2 BR-46). 그 클럽의 모집글에도 참가할 수 없다.
- 아직 시작하지 않은 그 클럽 모집글의 확정 참가를 자동으로 취소한다. 정원 때문에 닫힌 글이고 마감 전이면 다시 OPEN이 된다. 마감 뒤면 다시 모집하지 않는다.
  - 취소된 글마다 participation.cancelled 이벤트 (reason KICKED)로 모임 채팅방에서 빠지고, 글 작성자에게 PARTICIPATION_CANCELLED 알림이 간다.
  - 이미 시작한 모임과 개인 모집글의 참가는 그대로다. 강퇴된 사람이 쓴 클럽 모집글도 그대로 열리고, 작성자로 남는다. 관리는 클럽장이 한다 (PRD v2 BR-113).
- club.left 이벤트 (reason KICKED)로 클럽 채팅방에서 빠진다. 강퇴된 사람에게 CLUB_KICKED 알림 (필수).
- 강퇴된 사람이 운영진이었으면 연합 채팅방에서도 빠진다 (alliance.left).

에러: NOT_CLUB_STAFF (403), NOT_CLUB_LEADER (403), CANNOT_TARGET_LEADER (400), CLUB_MEMBER_NOT_FOUND (404)

---

## GET /v1/clubs/{clubId}/join-requests

쿼리: page, size

응답 200: 페이지 응답

```json
{
  "content": [
    {
      "requestId": 70,
      "user": { "userId": 12, "nickname": "스매시", "profileImageUrl": null },
      "createdAt": "2026-12-23T21:10:00+09:00",
      "expiresAt": "2026-12-30T21:10:00+09:00"
    }
  ],
  "page": 0, "size": 20, "totalElements": 1, "totalPages": 1, "hasNext": false
}
```

- 대기 중인 신청만, 먼저 신청한 순. 만료된 신청은 나오지 않는다.

에러: NOT_CLUB_STAFF (403)

## POST /v1/clubs/{clubId}/join-requests/{requestId}/approve

응답 200

```json
{ "requestId": 70, "status": "APPROVED", "memberCount": 13 }
```

- 정원이 차 있으면 승인할 수 없다. 신청은 대기 중으로 남는다 (PRD v2 BR-33). 동시에 승인해도 정원을 넘지 않는다.
- club.joined 이벤트, 신청한 사람에게 CLUB_JOIN_APPROVED 알림.
- 다른 클럽의 requestId면 CLUB_JOIN_REQUEST_NOT_FOUND.

에러: NOT_CLUB_STAFF (403), CLUB_JOIN_REQUEST_NOT_FOUND (404), CLUB_JOIN_REQUEST_NOT_PENDING (409, 이미 처리·만료·취소된 신청), CLUB_FULL (409)

## POST /v1/clubs/{clubId}/join-requests/{requestId}/reject

응답 200

```json
{ "requestId": 70, "status": "REJECTED" }
```

- 신청한 사람에게 CLUB_JOIN_REJECTED 알림. 거절된 사람은 다시 신청할 수 있다 (PRD v2 BR-38).

에러: NOT_CLUB_STAFF (403), CLUB_JOIN_REQUEST_NOT_FOUND (404), CLUB_JOIN_REQUEST_NOT_PENDING (409)

## DELETE /v1/clubs/{clubId}/join-requests/me

응답 204

- 내 대기 중인 신청을 취소한다 (PRD v2 BR-38). 클럽장과 운영진에게 따로 알리지 않는다.
- 대기 중인 신청이 없으면 CLUB_JOIN_REQUEST_NOT_FOUND다. 그 사이에 승인됐을 수 있으니 앱은 클럽 상세를 다시 불러온다.

에러: CLUB_JOIN_REQUEST_NOT_FOUND (404)

---

## GET /v1/clubs/{clubId}/kicked-members

쿼리: page, size

응답 200: 페이지 응답, content 항목은 { userId, nickname, profileImageUrl, kickedAt }. 최근에 강퇴한 순.

에러: NOT_CLUB_STAFF (403)

## DELETE /v1/clubs/{clubId}/kicked-members/{userId}

응답 204

- 풀어 주면 다시 가입하거나 신청할 수 있다. 바로 멤버가 되지는 않는다 (PRD v2 BR-46).
- 강퇴 목록에 없는 사람이어도 204를 준다.

에러: NOT_CLUB_STAFF (403)

## PUT /v1/clubs/{clubId}/staff/{userId}

요청 본문 없음. 응답 200

```json
{ "userId": 12, "role": "STAFF" }
```

- 멤버를 운영진으로 지정한다. 인원 제한은 없다 (PRD v2 BR-40).
- 이미 운영진이면 같은 결과를 준다. 역할이 실제로 바뀔 때만 본인에게 CLUB_ROLE_CHANGED 알림 (필수).
- 이 클럽의 연합 채팅방에 모두 들어간다 (alliance.joined, PRD v2 BR-52).

에러: NOT_CLUB_LEADER (403), CANNOT_TARGET_LEADER (400), CLUB_MEMBER_NOT_FOUND (404)

## DELETE /v1/clubs/{clubId}/staff/{userId}

응답 200: PUT과 같은 형식, role은 MEMBER

- 이미 일반 멤버면 같은 결과를 준다. 알림은 PUT과 같다.
- 이 클럽의 연합 채팅방에서 빠진다 (alliance.left).

에러: NOT_CLUB_LEADER (403), CANNOT_TARGET_LEADER (400), CLUB_MEMBER_NOT_FOUND (404)

## PUT /v1/clubs/{clubId}/leader

요청

```json
{ "userId": 12 }
```

응답 200: ClubDetail (myRole은 MEMBER)

- 운영진이나 멤버 중 한 명에게 넘긴다. 원래 클럽장은 일반 멤버가 된다 (PRD v2 BR-44).
- 새 클럽장에게 CLUB_ROLE_CHANGED 알림 (필수).
- 클럽장은 언제나 한 명이다. 동시에 요청해도 둘이 되지 않는다.
- 원래 클럽장은 연합 채팅방에서 빠지고, 새 클럽장은 들어간다. 운영진이던 사람이 클럽장이 되면 이미 들어가 있다.

에러: NOT_CLUB_LEADER (403), CANNOT_TARGET_LEADER (400, 자기 자신), CLUB_MEMBER_NOT_FOUND (404)

---

## 연합

두 클럽이 맺는다. 종목이 달라도 되고, 연합할 수 있는 클럽 수에는 제한이 없다 (PRD v2 BR-50).

- 연합 클럽 멤버는 '멤버만' 클럽 모집글에 참가할 수 있다. 3. 모집글·참가의 '클럽 모집글'을 본다.
- 홍보의 비슷한 클럽을 고를 때 연합 클럽을 먼저 고른다. 12. 홍보를 본다.
- 연합 클럽 멤버는 그 클럽 모임의 대리인이 될 수 없다 (PRD v2 BR-51).
- 연합이 맺어지면 두 클럽의 클럽장과 운영진이 들어가는 연합 채팅방이 생긴다 (PRD v2 BR-52). 6. 채팅을 본다.
- 경로의 {clubId}는 늘 내가 클럽장인 클럽이다. 상대 클럽의 클럽장은 자기 clubId로 부른다. allianceId와 requestId는 두 클럽이 같은 값을 쓴다.

## GET /v1/clubs/{clubId}/alliances

쿼리: page, size

응답 200: 페이지 응답

```json
{
  "content": [
    {
      "allianceId": 5,
      "club": { "clubId": 22, "name": "광산 스매시" },
      "alliedAt": "2026-12-23T20:00:00+09:00"
    }
  ],
  "page": 0, "size": 20, "totalElements": 1, "totalPages": 1, "hasNext": false
}
```

(club은 실제로는 상대 클럽의 ClubSummary 전체)

- 누구나 본다. 최근에 맺은 순.

에러: CLUB_NOT_FOUND (404)

## DELETE /v1/clubs/{clubId}/alliances/{allianceId}

응답 204

- 두 클럽장 중 누구든 언제든 풀 수 있다 (PRD v2 BR-53). 상대 클럽장에게 ALLIANCE_ENDED 알림이 간다.
- 이미 확정된 참가는 그대로 둔다. 새로 신청하는 것은 막힌다.
- alliance.ended 이벤트로 연합 채팅방이 닫힌다. 다시 연합하면 새 방이 생기고, 예전 기록은 이어지지 않는다.
- 이 클럽의 연합이 아니거나 이미 풀렸으면 ALLIANCE_NOT_FOUND.

에러: NOT_CLUB_LEADER (403), ALLIANCE_NOT_FOUND (404), CLUB_NOT_FOUND (404)

## POST /v1/clubs/{clubId}/alliance-requests

요청

```json
{ "targetClubId": 22 }
```

응답 201

```json
{
  "requestId": 40,
  "club": { "clubId": 22, "name": "광산 스매시" },
  "status": "PENDING",
  "createdAt": "2026-12-23T19:00:00+09:00",
  "expiresAt": "2026-12-30T19:00:00+09:00"
}
```

(club은 실제로는 상대 클럽의 ClubSummary 전체)

- 상대 클럽장에게 ALLIANCE_REQUESTED 알림이 간다.
- 7일 동안 처리되지 않으면 만료된다. 거절되거나 만료되면 다시 요청할 수 있다 (PRD v2 BR-50).
- 두 클럽 사이에 대기 중인 요청은 어느 쪽이 보냈든 하나다. 이미 있으면 ALLIANCE_REQUEST_ALREADY_PENDING이다. 상대가 먼저 보낸 요청이면 그 요청을 수락하면 된다. 동시에 서로 요청해도 하나만 생긴다.
- 보낸 요청을 취소하는 API는 없다. 만료되거나 상대가 처리할 때까지 기다린다.

에러: NOT_CLUB_LEADER (403), CLUB_NOT_FOUND (404, 상대 클럽 포함), CANNOT_ALLY_SELF (400), ALREADY_ALLIED (409), ALLIANCE_REQUEST_ALREADY_PENDING (409)

## GET /v1/clubs/{clubId}/alliance-requests

쿼리: direction (RECEIVED 기본, SENT), page, size

응답 200: 페이지 응답, content 항목은 POST 응답과 같다. club은 늘 상대 클럽이다. 최근에 보낸 순.

- RECEIVED: 대기 중인 요청만 준다.
- SENT: 보낸 요청을 status와 함께 모두 준다. 거절은 알림을 보내지 않으므로 여기에서 REJECTED로 본다.

에러: NOT_CLUB_LEADER (403), CLUB_NOT_FOUND (404)

## POST /v1/clubs/{clubId}/alliance-requests/{requestId}/accept

응답 200

```json
{ "requestId": 40, "status": "ACCEPTED", "allianceId": 5 }
```

- 요청을 받은 클럽의 클럽장만 한다. 내가 보낸 요청이거나 다른 클럽의 요청이면 ALLIANCE_REQUEST_NOT_FOUND.
- 요청을 보낸 클럽의 지금 클럽장에게 ALLIANCE_ACCEPTED 알림이 간다.
- alliance.created 이벤트로 연합 채팅방이 생긴다.

에러: NOT_CLUB_LEADER (403), ALLIANCE_REQUEST_NOT_FOUND (404), ALLIANCE_REQUEST_NOT_PENDING (409, 이미 처리됐거나 만료됨), CLUB_NOT_FOUND (404)

## POST /v1/clubs/{clubId}/alliance-requests/{requestId}/reject

응답 200

```json
{ "requestId": 40, "status": "REJECTED", "allianceId": null }
```

- 거절 알림은 보내지 않는다.

에러: accept와 같다.
