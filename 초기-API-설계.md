
# REST API 명세
## Auth

| Method | URL | 설명 |
| --- | --- | --- |
| GET | `/auth/naver/url` | 네이버 OAuth URL 생성 및 반환 |
| GET | `/auth/naver/callback` | 네이버 OAuth 콜백 처리 및 Watchtower JWT 발급 |
| DELETE | `/auth/naver/revoke` | 네이버 OAuth Token Revocation |
| POST | `/auth/renew` | Watchtower Token 재발급 |
| DELETE | `/auth/logout`  | Watchtower Refresh Token 삭제 |

## Users

| Method | URL | 설명 |
| --- | --- | --- |
| GET | `/users/{userId}` | 프로필 조회 |
| GET | `/users/{userId}/payments`  | 결제 이력 조회 |
| GET | `/users/{userId}/watches` | 와치 목록 조회 |
| PATCH | `/users/{userId}` | 프로필 정보 수정 |
| DELETE | `/users/{userId}` | 회원 탈퇴 (논리삭제 + 네이버 revoke) |
| GET | `/users/{userId}/subscriptions`  | 현재 구독중인 플랜 조회 |
| DELETE | `/users/{userId}/subscriptions`  | 구독 해지 요청(환불) |

## Payments

| Method | URL | 설명 |
| --- | --- | --- |
| GET | `/payments/{paymentId}` | 결제 내역 단건 상세 조회 |
| POST | `/payments/toss/confirm` | 토스 결제 승인 |

## Watches

| Method | URL | 설명 |
| --- | --- | --- |
| POST | `/watches` | 와치 등록 |
| GET | `/watches/trending` | 실시간 인기 URL 조회 |
| GET | `/watches/{watchId}` | 와치 단건 상세 조회 |
| PATCH | `/watches/{watchId}` | 와치 수정(일시정지/재개 포함) |
| DELETE | `/watches/{watchId}` | 와치 삭제 |
| POST | `/watches/{watchId}/notify` | 테스트 알림 발송 |
| GET | `/watches/{watchId}/conditions` | 와치 조건 목록 조회 |
| POST | `/watches/{watchId}/conditions` | 와치 조건 추가 |
| PATCH | `/watches/{watchId}/conditions/{conditionId}`  | 와치 조건 수정 |
| DELETE | `/watches/{watchId}/conditions/{conditionId}` | 와치 조건 삭제 |
| GET | `/watches/{watchId}/snapshots` | 스냅샷 타임라인 조회 |
| GET | `/watches/{watchId}/snapshots/{snapshotId}` | 스냅샷 단건 상세 조회 |

## Admin

| Method | URL | 설명 |
| --- | --- | --- |
| GET | `/admin/stats/watches` | 대시보드 와치 통계 조회 |
| GET | `/admin/stats/payments` | 대시보드 결제 통계 조회 |
| GET | `/admin/stats/users` | 대시보드 유저수/회원탈퇴수 등 통계 조회 |
| GET | `/admin/stats/auth` | 대시보드 로그인/회원가입 통계 조회 |
| PATCH | `/admin/watches/{watchId}` | 와치 상태 변경(정책 위반 정지 포함) |
| POST | `/admin/payments/{paymentId}/cancel` | 결제 직권 취소 |
| GET | `/admin/payments` | 결제 내역 조회/검색 |
| GET | `/admin/users`  | 전체 유저 조회/검색 |
| PATCH | `/admin/users/{userId}/roles`  | 유저 권한 수정 |
| PATCH | `/admin/users/{userId}/status` | ban/unban 등 유저 상태 변경 |