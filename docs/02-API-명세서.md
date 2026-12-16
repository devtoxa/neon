NEON 전기 · 조명 · 철물

재고관리 API 명세서

Spring Boot 공개 API  ·  FastAPI 내부 API

| 항목 | 내용 |
| --- | --- |
| 버전 | v2.0 (NEON 도메인 종합 개정) |
| 기준 문서 | NEON 전기·조명·철물 재고관리 PRD·기획설계서 |
| 실행 환경 | Windows 로컬, Docker 없음. MySQL 설치 완료, DB명 neon_inventory |
| DB 생성 | Spring JPA + Lombok 엔티티 기준 자동 생성 (ddl-auto: update) |
| 기술 스택 | Next.js(Zustand, Tailwind CSS) → Spring Boot → MySQL / Spring Boot → FastAPI → 벡터 DB·LLM |
| 인증 | Spring Security + JWT. github.com/devtoxa/securityboard 패턴 참고, 비밀값은 복사하지 않음 |
| 작성일 | 2026-12-16 |

프론트엔드는 Spring Boot만 호출하고, FastAPI는 Spring Boot만 호출한다. 재고 변경은 Spring Boot에서만 일어나며, AI는 추천과 답변만 하고 발주 확정은 사장이 한다. 이 문서는 나중에 OpenCode로 구현할 때 따르는 설계 명세이며, 예시 JSON 외의 구현 코드는 포함하지 않는다.

## 목차

1. 공통 규약

2. 인증·보안 설계 (Spring Security + JWT)

3. API 전체 목록 (공개 API 34개)

4. 도메인별 상세 명세

4.1 인증·사용자

4.2 상품·재고

4.3 판매·입출고

4.4 발주

4.5 수요예측

4.6 RAG 문서 Q&A

4.7 대시보드

5. Spring Boot-FastAPI 내부 API

6. 시퀀스 다이어그램

부록. 구현 체크리스트

목차의 제목은 Word Heading 스타일을 사용하므로, 탐색 창과 자동 목차 갱신에서 그대로 찾을 수 있다.

## 1. 공통 규약

### 1.1 기본 원칙

NEON은 전기·조명·철물 가게다. 상품 카테고리는 조명(LIGHTING), 전기(ELECTRICAL), 철물(HARDWARE) 세 가지를 기본으로 한다.

공개 API의 주체는 Spring Boot이다. Next.js는 FastAPI를 직접 호출하지 않고, FastAPI는 Spring Boot만 호출한다.

재고 수량을 바꾸는 모든 처리는 Spring Boot의 트랜잭션 안에서 수행하고, stock_movements 기록을 함께 남긴다.

수요예측과 RAG는 추천·답변만 한다. 발주 승인과 입고 확정은 사장이 수행한다.

역할은 사장(OWNER)과 직원(STAFF) 두 가지다. 권한 검사는 화면이 아니라 Spring Security와 서버 서비스에서 수행한다.

실행 환경은 Windows 로컬이며 Docker를 사용하지 않는다. MySQL은 설치가 완료된 상태이고 DB명은 neon_inventory다.

테이블은 Spring JPA + Lombok 엔티티로 자동 생성한다. ddl-auto는 update를 사용하고, 운영 데이터가 있는 DB에서 create·create-drop을 사용하지 않는다.

### 1.2 Base URL과 형식

| 항목 | 규약 |
| --- | --- |
| Base URL | 로컬 기준 http://localhost:8080/api/v1 (경로 표기는 /api/v1부터) |
| 요청·응답 형식 | application/json; charset=utf-8 (문서 업로드만 multipart/form-data) |
| 인증 | Authorization: Bearer {Access Token}. 상세 정책은 2장 참조 |
| 날짜·시간 | ISO 8601, Asia/Seoul 기준 오프셋 포함 (예: 2026-12-16T14:02:00+09:00) |
| 날짜만 필요한 값 | yyyy-MM-dd (예: 품절 예상일 2026-12-19) |
| 금액·수량 | 정수. 금액 단위는 원(KRW), 수량 단위는 상품 unit(개·m·롤·박스·세트)을 따른다 |
| 카테고리 | LIGHTING(조명) / ELECTRICAL(전기) / HARDWARE(철물) |
| ID | MySQL BIGINT, JSON에서는 숫자 |

### 1.3 인증 요약

로그인 성공 시 Spring Boot가 Access Token(30분)과 Refresh Token(14일)을 발급한다. 일반 API는 Authorization: Bearer {Access Token} 헤더로 호출한다. Access Token이 만료되면 Refresh Token으로 새 토큰 쌍을 발급받고, Refresh Token은 사용할 때마다 회전한다. 상세 설계와 권한표는 2장에 정의한다.

| Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9... |
| --- |

### 1.4 공통 응답 형식

모든 응답은 success, data, error 세 필드를 가진다. 성공하면 error는 null, 실패하면 data는 null이다. 새 자원을 만드는 POST는 201, 조회·수정·상태 변경·삭제 결과 반환은 200을 사용한다. 삭제도 공통 응답 본문을 반환하므로 204를 사용하지 않는다.

| {   "success": true,   "data": { },   "error": null } |
| --- |

| {   "success": false,   "data": null,   "error": {     "code": "INSUFFICIENT_STOCK",     "message": "재고가 부족합니다. HIV전선 2.5SQ 100m롤 현재고 3롤, 판매 요청 8롤입니다."   } } |
| --- |

### 1.5 에러 코드

| HTTP | error.code | 의미 | 예시 |
| --- | --- | --- | --- |
| 400 | VALIDATION_ERROR | 요청 값 오류 | 필수 값 누락, 수량이 0 이하 |
| 401 | UNAUTHORIZED / TOKEN_EXPIRED / INVALID_REFRESH_TOKEN | 인증 실패 | 토큰 없음·서명 오류·만료, 로그인 실패, 폐기된 Refresh Token |
| 403 | FORBIDDEN | 권한 없음 | 직원이 상품 삭제·발주 승인 시도 |
| 404 | NOT_FOUND | 대상 없음 | 없는 상품·발주·문서 ID |
| 409 | CONFLICT / INSUFFICIENT_STOCK | 상태 충돌 | 재고보다 많은 판매, 이미 승인된 발주 재승인 |
| 500 | INTERNAL_ERROR | 서버 오류 | 예상하지 못한 오류 |
| 502 | AI_SERVER_ERROR | FastAPI 호출 실패 | 예측·RAG 서버 장애 (재고 기능은 정상 동작) |

error.message는 화면에 그대로 보여줄 수 있는 한국어 문장으로 작성한다. 검증 오류가 여러 개면 message에 대표 사유를 담고, 필요하면 error.details 배열에 필드별 사유를 추가한다.

### 1.6 페이지네이션과 정렬

목록 API는 page(0부터 시작, 기본 0)와 size(기본 20, 최대 100) 쿼리 파라미터를 받는다. 응답 data는 items와 페이지 정보를 함께 담는다.

| {   "success": true,   "data": {     "items": [ ],     "page": 0, "size": 20,     "totalElements": 57, "totalPages": 3   },   "error": null } |
| --- |

정렬이 필요한 목록은 sort 파라미터를 사용한다. 예: sort=createdAt,desc. 기본 정렬은 각 API 명세에 적힌 순서를 따른다.

### 1.7 멱등성과 동시성

판매·입고·입고 처리는 재고를 바꾸므로, 같은 요청이 중복 전송되지 않도록 화면에서 버튼을 비활성화하고 서버는 트랜잭션으로 처리한다.

재고 차감 시 inventory 행을 잠가(PESSIMISTIC_WRITE 등) 동시에 들어온 판매가 재고를 음수로 만들지 않게 한다.

기록(stock_movements, sales)은 수정하지 않는다. 잘못 입력하면 취소·조정 기록으로 바로잡는다.

## 2. 인증·보안 설계 (Spring Security + JWT)

### 2.1 참고 패턴과 적용 범위

인증 구조는 사용자의 기존 레포 github.com/devtoxa/securityboard에서 사용한 JWT + Spring Security 패턴을 참고한다. 참고 범위는 필터 체인, 토큰 발급·검증, 역할 기반 인가의 구조이며, 기존 레포의 비밀키·비밀번호·토큰·개인 설정값은 복사하지 않는다. NEON은 새 비밀값을 Windows 환경 변수 또는 로컬 설정으로 주입한다.

| 구성 요소 | NEON 적용 방식 |
| --- | --- |
| SecurityFilterChain | 세션을 만들지 않는 STATELESS 방식. 로그인·재발급·로그아웃만 공개하고 나머지는 인증 요구 |
| JwtAuthenticationFilter | OncePerRequestFilter로 Authorization Bearer 토큰을 검증해 SecurityContext에 인증 정보 등록 |
| AuthenticationManager·UserDetailsService | loginId로 사용자를 조회하고 비활성 계정인지 확인 |
| PasswordEncoder | BCrypt 해시로 비밀번호 저장·검증. 평문 저장과 응답 포함 금지 |
| JwtTokenProvider | Access·Refresh Token 발급, 서명·만료·토큰 종류 검증 |
| AuthenticationEntryPoint | 인증 실패를 공통 JSON 형식의 401로 반환 |
| AccessDeniedHandler | 권한 부족을 공통 JSON 형식의 403으로 반환 |
| 메서드·경로 인가 | requestMatchers와 @PreAuthorize를 함께 사용해 OWNER 전용 API를 서버에서 차단 |

### 2.2 토큰 정책

| 항목 | Access Token | Refresh Token |
| --- | --- | --- |
| 유효 기간 | 30분 (1,800초) | 14일 (1,209,600초) |
| 용도 | 일반 API 호출 | Access Token 재발급 전용 |
| 전달 방식 | Authorization: Bearer 헤더 | 재발급·로그아웃 요청 바디 |
| 서버 저장 | 저장하지 않음 | refresh_tokens에 해시만 저장 |
| 회전·폐기 | 만료 후 재발급 | 사용할 때마다 기존 토큰 폐기 후 새 토큰 발급 |

토큰 클레임은 sub(사용자 ID), loginId, role(OWNER/STAFF), tokenType(ACCESS/REFRESH), jti, iat, exp로 제한한다. 비밀번호, 전화번호 같은 민감 정보는 넣지 않는다. Refresh Token을 Access Token 자리에 사용하거나 그 반대로 사용하는 요청은 401로 거부한다.

### 2.3 Refresh Token 저장·회전·폐기

refresh_tokens 테이블은 JPA 엔티티로 자동 생성되며, 토큰 원문은 저장하지 않는다. 서버는 Refresh Token의 SHA-256 해시를 token_hash에 저장하고, 사용자, 만료 시각, 폐기 시각, 발급 시각을 함께 기록한다. 같은 해시가 중복 저장되지 않도록 token_hash에 고유 제약을 둔다.

| 컬럼 | 설명 |
| --- | --- |
| id | Refresh Token 기록 ID |
| user_id | 토큰 소유 사용자 |
| token_hash | Refresh Token 원문의 SHA-256 해시. 원문 저장 금지 |
| expires_at | 만료 시각. 발급 후 14일 |
| revoked_at | 회전·로그아웃·재사용 탐지 시 폐기 시각. 유효하면 null |
| created_at | 발급 시각 |

로그인: Access Token과 Refresh Token을 발급하고 Refresh Token 해시를 저장한다.

재발급: 제시된 Refresh Token의 서명·만료·tokenType과 DB 해시·폐기 여부를 확인한다. 성공하면 기존 기록을 폐기하고 새 Access·Refresh Token 쌍을 발급한다.

재사용 탐지: 이미 폐기된 Refresh Token이 다시 제시되면 탈취 가능성을 보고 해당 사용자의 유효한 Refresh Token을 모두 폐기한 뒤 401을 반환한다.

로그아웃: 제시된 Refresh Token 기록을 폐기한다. 이미 폐기됐거나 없는 토큰이어도 화면 흐름을 막지 않도록 성공 응답을 반환할 수 있다.

계정 비활성화: 비활성 사용자는 로그인과 재발급이 모두 거부된다. JWT 필터가 사용자 활성 상태도 확인하므로 기존 Access Token도 즉시 사용할 수 없다.

프론트엔드 저장: Access Token은 Zustand 메모리 상태에만 보관한다(localStorage 금지). Refresh Token은 httpOnly 쿠키로만 전달·보관하며 자바스크립트로 읽지 않는다. 쿠키 속성: httpOnly, SameSite=Lax, Path=/api/v1/auth, Windows 로컬(http://localhost)에서는 Secure 끔, HTTPS 운영 시 켬. Spring CORS는 http://localhost:3000에 allowCredentials=true, 프론트 fetch는 credentials: "include"를 사용한다. 토큰을 URL 쿼리나 로그에 남기지 않는다.

### 2.4 OWNER·STAFF 권한표

| 기능 | OWNER(사장) | STAFF(직원) |
| --- | --- | --- |
| 로그인·내 정보·토큰 재발급·로그아웃 | 가능 | 가능 |
| 상품·재고·발주·예측·문서 조회 | 가능 | 가능 |
| 판매·반품·일반 입고·재고 조정·발주 입고 처리 | 가능 | 가능 |
| RAG 문서 질문 | 가능 | 가능 |
| 상품 등록·수정·삭제 | 가능 | 불가 (403) |
| 발주서 생성·승인·취소 | 가능 | 불가 (403) |
| 수요예측 실행 | 가능 | 불가 (403) |
| 문서 업로드·삭제 | 가능 | 불가 (403) |
| 사용자 목록·직원 계정 생성·비활성화 | 가능 | 불가 (403) |

화면에서 버튼을 숨기는 것은 보조 수단일 뿐이다. 직원이 API를 직접 호출해도 Spring Security가 403을 반환해야 한다.

### 2.5 401·403 응답과 프론트엔드 처리

토큰이 없거나 서명이 잘못됐거나 만료된 경우와 로그인 실패는 401이다. 인증은 됐지만 역할이 부족하면 403이다. 두 경우 모두 HTML 로그인 페이지로 리다이렉트하지 않고 공통 JSON으로 반환한다.

| HTTP/1.1 401 Unauthorized {"success":false,"data":null,  "error":{"code":"TOKEN_EXPIRED","message":"로그인이 만료되었습니다. 다시 로그인해 주세요."}} |
| --- |

| HTTP/1.1 403 Forbidden {"success":false,"data":null,  "error":{"code":"FORBIDDEN","message":"사장 권한이 필요한 기능입니다."}} |
| --- |

TOKEN_EXPIRED를 받으면 Refresh Token으로 한 번만 재발급을 시도하고, 성공하면 원래 요청을 한 번 다시 보낸다.

INVALID_REFRESH_TOKEN 또는 재발급 실패 시 토큰을 지우고 로그인 화면으로 이동한다.

403은 재발급으로 해결되지 않으므로 권한 부족 안내를 표시하고 재시도하지 않는다.

### 2.6 비밀번호·CORS·비밀값

비밀번호는 BCryptPasswordEncoder로 해시해 저장한다. 초기 사장 계정 비밀번호도 문서나 코드에 평문으로 남기지 않고 최초 실행 환경 변수 또는 별도 초기화 절차로 정한다.

JWT 서명 비밀값은 최소 256비트 이상의 새 값을 환경 변수로 주입한다. securityboard의 비밀값과 NEON 비밀값을 공유하지 않는다.

CORS 허용 출처는 로컬 프론트엔드 http://localhost:3000만 허용한다. 허용 메서드는 GET·POST·PATCH·DELETE·OPTIONS, 허용 헤더는 Authorization·Content-Type으로 제한한다.

Bearer 토큰 방식이므로 세션 쿠키를 사용하지 않고 CSRF는 비활성화한다. 외부 공개 시에는 HTTPS를 전제로 하고 CORS 출처를 실제 도메인으로 교체한다.

로그에는 Authorization 헤더, Refresh Token 원문, 비밀번호를 남기지 않는다.

## 3. API 전체 목록

공개 API는 모두 Spring Boot가 제공하며 총 34개다. 권한 표기에서 공통은 사장과 직원 모두, 사장은 OWNER만 호출할 수 있다는 뜻이다. 공개는 로그인 전 호출을 뜻하고, Refresh Token 보유자는 유효한 Refresh Token 제시가 인증 수단이라는 뜻이다.

| 메서드 | 경로 (/api/v1 기준) | 설명 | 권한 |
| --- | --- | --- | --- |
| POST | /auth/login | 로그인, Access·Refresh Token 발급 | 공개 |
| POST | /auth/refresh | Refresh Token 회전·토큰 재발급 | Refresh Token 보유자 |
| POST | /auth/logout | 로그아웃, Refresh Token 폐기 | Refresh Token 보유자 |
| GET | /auth/me | 내 정보 조회 | 공통 |
| GET | /users | 사용자 목록 | 사장 |
| POST | /users | 직원 계정 생성 | 사장 |
| PATCH | /users/{userId}/deactivate | 사용자 비활성화 | 사장 |
| GET | /products | 상품·재고 목록 (검색·필터) | 공통 |
| POST | /products | 상품 등록 (초기 재고 포함) | 사장 |
| GET | /products/{productId} | 상품 상세 | 공통 |
| PATCH | /products/{productId} | 상품 수정 | 사장 |
| DELETE | /products/{productId} | 상품 삭제 (비활성화) | 사장 |
| POST | /sales | 판매 등록 (재고 차감) | 공통 |
| POST | /sales/{saleId}/cancel | 판매 취소·반품 (재고 복구) | 공통 |
| POST | /stock/inbound | 입고 등록 (재고 증가) | 공통 |
| POST | /stock/adjustments | 재고 조정 (파손·실사 등) | 공통 |
| GET | /stock-movements | 입출고 움직임 기록 조회 | 공통 |
| GET | /purchase-orders/recommendations | 발주 추천 목록 | 공통 |
| POST | /purchase-orders | 발주서 생성 (작성중) | 사장 |
| GET | /purchase-orders | 발주 목록 | 공통 |
| GET | /purchase-orders/{orderId} | 발주 상세 | 공통 |
| POST | /purchase-orders/{orderId}/approve | 발주 승인 | 사장 |
| POST | /purchase-orders/{orderId}/cancel | 발주 취소 | 사장 |
| POST | /purchase-orders/{orderId}/receive | 입고 처리 (부분 입고 포함) | 공통 |
| POST | /forecasts/run | 수요예측 실행 | 사장 |
| GET | /forecasts/latest | 최신 예측 결과 조회 | 공통 |
| GET | /forecasts/compare | 지난 예측 vs 실제 판매 비교 | 공통 |
| POST | /documents | RAG 문서 업로드 | 사장 |
| GET | /documents | 문서 목록 | 공통 |
| DELETE | /documents/{documentId} | 문서 삭제 | 사장 |
| POST | /rag/questions | RAG 문서 질문 | 공통 |
| GET | /dashboard/summary | 대시보드 요약 숫자 | 공통 |
| GET | /dashboard/reorder-needed | 발주 필요 목록 | 공통 |
| GET | /dashboard/recent-movements | 최근 움직임 10건 | 공통 |

내부 API(Spring Boot에서 FastAPI로 호출)는 5장에 따로 정의한다. 외부에 공개하지 않는다.

## 4. 도메인별 상세 명세

### 4.1 인증·사용자

사장과 직원이 로그인해서 쓰고, 할 수 있는 일을 역할로 구분한다. 퇴사한 직원은 삭제하지 않고 비활성화해 과거 기록의 담당자가 사라지지 않게 한다. 비밀번호는 BCrypt 해시로만 저장한다.

#### 4.1.1 로그인

| 메서드·경로 | 권한 |
| --- | --- |
| POST /api/v1/auth/login | 공개 |

아이디와 비밀번호를 BCrypt 해시와 대조하고 Access Token(30분)과 Refresh Token(14일)을 발급한다. Access Token만 응답 본문으로 전달하고, Refresh Token은 Set-Cookie(httpOnly) 헤더로만 전달한다. 서버에는 Refresh Token 해시만 저장한다. 비활성화된 계정은 로그인할 수 없다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| loginId | string | 필수 | 로그인 아이디 |
| password | string | 필수 | 비밀번호 |

요청 예시

| {"loginId":"owner","password":"********"} |
| --- |

응답 예시

| {"success":true,"data":{   "accessToken":"eyJhbGciOi...",   "tokenType":"Bearer",   "accessTokenExpiresIn":1800,   "refreshTokenExpiresIn":1209600,   "user":{"id":1,"loginId":"owner","name":"사장","role":"OWNER"} },"error":null} |
| --- |

주요 에러: 401 아이디·비밀번호 불일치(UNAUTHORIZED) · 401 비활성화된 계정(UNAUTHORIZED)

#### 4.1.2 토큰 재발급

| 메서드·경로 | 권한 |
| --- | --- |
| POST /api/v1/auth/refresh | Refresh Token 보유자 |

요청 쿠키의 Refresh Token을 확인하고 기존 토큰을 폐기한 뒤 새 Access Token(응답 본문)과 새 Refresh Token(Set-Cookie httpOnly)을 발급한다(회전). 요청 본문은 없다. 이미 폐기된 토큰이 다시 오면 해당 사용자의 유효한 Refresh Token을 모두 폐기한다. 비활성 사용자는 재발급받을 수 없다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| (쿠키) refreshToken | string | 필수 | 로그인 또는 직전 재발급에서 Set-Cookie로 받은 httpOnly 쿠키. 브라우저가 자동 전송 |

요청 예시

| (요청 본문 없음, 쿠키 자동 전송) |
| --- |

응답 예시

| {"success":true,"data":{   "accessToken":"eyJhbGciOi...",   "tokenType":"Bearer",   "accessTokenExpiresIn":1800,   "refreshTokenExpiresIn":1209600,   "user":{"id":1,"loginId":"owner","name":"사장","role":"OWNER"} },"error":null} |
| --- |

주요 에러: 401 만료·폐기·재사용된 Refresh Token(INVALID_REFRESH_TOKEN) · 401 비활성화된 계정

#### 4.1.3 로그아웃

| 메서드·경로 | 권한 |
| --- | --- |
| POST /api/v1/auth/logout | Refresh Token 보유자 |

쿠키로 제시된 Refresh Token의 해시 기록을 폐기하고, 서버가 쿠키를 만료시킨다(Max-Age=0). Access Token은 서버에 저장하지 않으므로 프론트엔드가 즉시 삭제한다. 이미 폐기된 토큰이어도 로그아웃 흐름을 막지 않는다. 요청 본문은 없다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| (쿠키) refreshToken | string | 필수 | 폐기할 Refresh Token이 담긴 httpOnly 쿠키 |

요청 예시

| (요청 본문 없음, 쿠키 자동 전송) |
| --- |

응답 예시

| {"success":true,"data":{"loggedOut":true},"error":null} |
| --- |

주요 에러: 쿠키가 없거나 폐기된 토큰이어도 성공 응답(로그아웃 흐름 유지)

#### 4.1.4 내 정보 조회

| 메서드·경로 | 권한 |
| --- | --- |
| GET /api/v1/auth/me | 공통 |

토큰의 사용자를 반환한다. 화면 진입 시 로그인 상태와 역할 확인에 사용한다.

응답 예시

| {"success":true,"data":{"id":1,"loginId":"owner","name":"사장","role":"OWNER"},"error":null} |
| --- |

주요 에러: 401 토큰 없음·만료

#### 4.1.5 사용자 목록

| 메서드·경로 | 권한 |
| --- | --- |
| GET /api/v1/users | 사장 |

사용자 목록을 조회한다. 비활성 사용자도 포함하며 isActive로 구분한다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| page / size | number | 선택 | 페이지네이션 |

응답 예시

| {"success":true,"data":{"items":[   {"id":1,"loginId":"owner","name":"사장","role":"OWNER","isActive":true},   {"id":2,"loginId":"staff1","name":"김직원","role":"STAFF","isActive":true} ],"page":0,"size":20,"totalElements":2,"totalPages":1},"error":null} |
| --- |

주요 에러: 403 직원이 호출

#### 4.1.6 직원 계정 생성

| 메서드·경로 | 권한 |
| --- | --- |
| POST /api/v1/users | 사장 |

사장이 직원 계정을 만든다. role을 생략하면 STAFF로 생성한다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| loginId | string | 필수 | 중복 불가 |
| password | string | 필수 | 8자 이상 권장 |
| name | string | 필수 | 표시 이름 |
| role | string | 선택 | OWNER 또는 STAFF, 기본 STAFF |

요청 예시

| {"loginId":"staff1","password":"********","name":"김직원","role":"STAFF"} |
| --- |

응답 예시

| {"success":true,"data":{"id":2,"loginId":"staff1","name":"김직원","role":"STAFF","isActive":true},"error":null} |
| --- |

주요 에러: 400 필수 값 누락 · 409 이미 있는 loginId · 403 직원이 호출

#### 4.1.7 사용자 비활성화

| 메서드·경로 | 권한 |
| --- | --- |
| PATCH /api/v1/users/{userId}/deactivate | 사장 |

계정을 비활성화하고 해당 사용자의 유효한 Refresh Token을 모두 폐기한다. 이후 로그인과 재발급이 막히지만 과거 판매·입출고 기록의 담당자는 유지된다. 본인 계정은 비활성화할 수 없다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| userId | number | 필수 | 경로 파라미터 |

응답 예시

| {"success":true,"data":{"id":2,"isActive":false},"error":null} |
| --- |

주요 에러: 404 없는 사용자 · 409 본인 계정 비활성화 시도 · 403 직원이 호출

### 4.2 상품·재고

상품을 등록하고 현재 재고를 한눈에 본다. 현재고는 직접 고치지 않으며 판매·입고·조정 기록으로만 바뀐다. 상태는 정상(안전재고 초과), 부족(안전재고 이하), 품절(0)으로 서버가 계산해 내려준다. 상품 식별에는 상품명만으로 부족하므로 브랜드, 모델명, 규격, 보관 위치, 단위를 함께 관리한다.

| 필드 | DB 컬럼 | 설명·허용값 |
| --- | --- | --- |
| category | category | LIGHTING(조명) / ELECTRICAL(전기) / HARDWARE(철물) |
| brand | brand | 브랜드 또는 제조사 |
| modelName | model_name | 모델명 |
| spec | spec | 규격. 예: 9W·E26·주광색, 2.5SQ·100m, 30A |
| location | location | 보관 위치. 예: 조명 A-01, 전기 B-03, 철물 C-02 |
| unit | unit | EA(개) / M(m) / ROLL(롤) / BOX(박스) / SET(세트) |
| supplier | supplier | 주 거래처. 예: 조명 도매상, 전기 자재상, 철물 도매상 |

대표 상품 예시는 다음과 같다. 실제 브랜드·모델명·가격은 NEON 취급 상품에 맞춰 등록한다.

| 상품 | 카테고리 | 규격 예시 | 위치 | 단위 | 거래처 |
| --- | --- | --- | --- | --- | --- |
| LED전구 9W 주광색 | 조명 | 9W / E26 / 6500K | 조명 A-01 | 개 | 조명 도매상 |
| LED형광등 20W | 조명 | 20W / 직관형 | 조명 A-02 | 개 | 조명 도매상 |
| HIV전선 2.5SQ 100m롤 | 전기 | 2.5SQ / 100m | 전기 B-03 | 롤 | 전기 자재상 |
| 누전차단기 30A | 전기 | 30A / 220V / 30mA | 전기 B-01 | 개 | 전기 자재상 |
| 2구 콘센트 | 전기 | 2구 / 매입형 | 전기 B-02 | 개 | 전기 자재상 |
| 멀티탭 6구 | 전기 | 6구 / 개별 스위치 | 전기 B-04 | 개 | 전기 자재상 |
| 나사못 | 철물 | 규격별 박스 포장 | 철물 C-01 | 박스 | 철물 도매상 |
| 실리콘 | 철물 | 용도·색상별 | 철물 C-02 | 개 | 철물 도매상 |

전선을 m 단위로 절단 판매하는 상품은 unit=M으로 등록하고 수량을 m 단위 정수로 관리한다. 100m 롤 단위로만 파는 상품은 unit=ROLL로 등록한다. 한 상품의 단위를 바꾸면 과거 기록의 의미가 달라지므로, 단위 변경은 상품 수정이 아니라 새 상품 등록으로 처리한다.

#### 4.2.1 상품·재고 목록

| 메서드·경로 | 권한 |
| --- | --- |
| GET /api/v1/products | 공통 |

활성 상품 목록과 현재고를 조회한다. keyword는 상품명·브랜드·모델명·규격·바코드를 함께 검색하고, category·brand·spec 필터를 조합할 수 있다. 부족만 보기도 지원한다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| keyword | string | 선택 | 상품명·브랜드·모델명·규격·바코드 부분 검색 |
| category | string | 선택 | LIGHTING / ELECTRICAL / HARDWARE |
| brand | string | 선택 | 브랜드 부분 검색 |
| spec | string | 선택 | 규격 키워드. 예: 9W, 2.5SQ, 30A |
| lowStockOnly | boolean | 선택 | true면 부족·품절만 |
| page / size | number | 선택 | 페이지네이션 |
| sort | string | 선택 | 예: name,asc / quantity,asc / location,asc |

응답 예시

| {"success":true,"data":{"items":[   {"id":10,"name":"LED전구 9W 주광색","barcode":"8800000000010",    "category":"LIGHTING","categoryName":"조명","brand":"예시조명",    "modelName":"LED-BULB-9W-D","spec":"9W / E26 / 주광색(6500K)",    "location":"조명 A-01","unit":"EA","unitName":"개",    "salePrice":4500,"purchasePrice":2800,"safetyStock":50,    "supplier":"조명 도매상","quantity":86,"status":"NORMAL"},   {"id":12,"name":"HIV전선 2.5SQ 100m롤","barcode":"8800000000012",    "category":"ELECTRICAL","categoryName":"전기","brand":"예시전선",    "modelName":"HIV-2.5SQ-100M","spec":"2.5SQ / 100m / 단심",    "location":"전기 B-03","unit":"ROLL","unitName":"롤",    "salePrice":68000,"purchasePrice":52000,"safetyStock":5,    "supplier":"전기 자재상","quantity":3,"status":"LOW"} ],"page":0,"size":20,"totalElements":2,"totalPages":1},"error":null} |
| --- |

주요 에러: 400 잘못된 category·unit · 401 인증 실패

status 값은 NORMAL(정상), LOW(부족), OUT_OF_STOCK(품절) 중 하나다. 대표 상품은 LED전구 9W 주광색, LED형광등 20W, HIV전선 2.5SQ 100m롤, 누전차단기 30A, 2구 콘센트, 멀티탭 6구, 나사못, 실리콘을 기준으로 한다.

#### 4.2.2 상품 등록

| 메서드·경로 | 권한 |
| --- | --- |
| POST /api/v1/products | 사장 |

상품을 등록한다. initialQuantity는 등록할 때만 입력할 수 있는 초기 재고이며, 입력하면 입고 기록(stock_movements, type=INBOUND, reason=초기 재고)이 함께 남는다. 안전재고 기본값은 상품 단위 기준 10이다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| name | string | 필수 | 상품명 |
| barcode | string | 선택 | 바코드, 입력 시 중복 불가 |
| category | string | 필수 | LIGHTING / ELECTRICAL / HARDWARE |
| brand | string | 선택 | 브랜드 |
| modelName | string | 선택 | 모델명 |
| spec | string | 선택 | 규격 |
| location | string | 선택 | 보관 위치 |
| unit | string | 선택 | EA/M/ROLL/BOX/SET, 기본 EA |
| salePrice | number | 필수 | 판매가(원) |
| purchasePrice | number | 선택 | 매입가(원) |
| safetyStock | number | 선택 | 안전재고, 기본 10 |
| supplier | string | 선택 | 주 거래처 |
| initialQuantity | number | 선택 | 초기 재고, 기본 0 |

요청 예시

| {"name":"LED전구 9W 주광색","barcode":"8800000000010",  "category":"LIGHTING","brand":"예시조명","modelName":"LED-BULB-9W-D",  "spec":"9W / E26 / 주광색(6500K)","location":"조명 A-01","unit":"EA",  "salePrice":4500,"purchasePrice":2800,"safetyStock":50,  "supplier":"조명 도매상","initialQuantity":86} |
| --- |

응답 예시

| {"success":true,"data":{"id":10,"name":"LED전구 9W 주광색",  "category":"LIGHTING","brand":"예시조명","modelName":"LED-BULB-9W-D",  "spec":"9W / E26 / 주광색(6500K)","location":"조명 A-01","unit":"EA",  "quantity":86,"status":"NORMAL"},"error":null} |
| --- |

주요 에러: 400 이름·카테고리·판매가 누락, 음수 가격, 잘못된 category·unit · 409 중복 바코드 · 403 직원이 호출

#### 4.2.3 상품 상세

| 메서드·경로 | 권한 |
| --- | --- |
| GET /api/v1/products/{productId} | 공통 |

상품 정보와 현재고, 상태를 조회한다. 브랜드·모델명·규격·보관 위치·단위·거래처를 포함한다. 비활성 상품은 404로 처리한다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| productId | number | 필수 | 경로 파라미터 |

응답 예시

| {"success":true,"data":{"id":13,"name":"누전차단기 30A",  "category":"ELECTRICAL","categoryName":"전기","brand":"예시전기",  "modelName":"ELB-30A","spec":"30A / 220V / 30mA","location":"전기 B-01",  "unit":"EA","unitName":"개","salePrice":18000,"purchasePrice":12000,  "safetyStock":10,"supplier":"전기 자재상","quantity":0,  "status":"OUT_OF_STOCK","isActive":true},"error":null} |
| --- |

주요 에러: 404 없는 상품

#### 4.2.4 상품 수정

| 메서드·경로 | 권한 |
| --- | --- |
| PATCH /api/v1/products/{productId} | 사장 |

상품 정보를 수정한다. 보낸 필드만 바뀐다. 현재고(quantity)는 이 API로 수정할 수 없으며, 보내면 400으로 거부한다. 재고 수정은 재고 조정 API를 사용한다. unit은 과거 기록의 의미가 바뀌므로 수정할 수 없다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| name/category/brand/modelName/spec/location/supplier | string | 선택 | 수정할 값 |
| barcode | string | 선택 | 입력 시 중복 불가 |
| salePrice/purchasePrice | number | 선택 | 0 이상 |
| safetyStock | number | 선택 | 0 이상 |

요청 예시

| {"salePrice":4800,"safetyStock":60,"location":"조명 A-01"} |
| --- |

응답 예시

| {"success":true,"data":{"id":10,"name":"LED전구 9W 주광색",  "salePrice":4800,"safetyStock":60,"location":"조명 A-01",  "quantity":86,"status":"NORMAL"},"error":null} |
| --- |

주요 에러: 400 음수 값·잘못된 category·unit 변경 시도 · 404 없는 상품 · 409 중복 바코드 · 403 직원이 호출

#### 4.2.5 상품 삭제 (비활성화)

| 메서드·경로 | 권한 |
| --- | --- |
| DELETE /api/v1/products/{productId} | 사장 |

상품을 비활성화(is_active=false)한다. 과거 판매 기록은 보존되고, 목록·검색에서 제외된다. 입고 대기 중인 발주가 있으면 삭제할 수 없다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| productId | number | 필수 | 경로 파라미터 |

응답 예시

| {"success":true,"data":{"id":10,"isActive":false},"error":null} |
| --- |

주요 에러: 404 없는 상품 · 409 입고 대기 발주 존재 · 403 직원이 호출

### 4.3 판매·입출고

판매와 입고를 입력하면 재고가 자동으로 바뀌고 모든 움직임이 기록으로 남는다. 이 판매 기록이 수요예측의 입력 데이터가 되므로 날짜·수량·판매가를 반드시 저장한다.

#### 4.3.1 판매 등록

| 메서드·경로 | 권한 |
| --- | --- |
| POST /api/v1/sales | 공통 |

여러 상품을 한 번에 판매 등록한다. 서버는 트랜잭션 안에서 각 상품 재고를 확인·차감하고 sales, sale_items, stock_movements(type=SALE, 음수 수량)를 저장한다. 하나라도 재고가 부족하면 전체를 저장하지 않는다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| items | array | 필수 | 판매 항목 목록 |
| items[].productId | number | 필수 | 상품 ID |
| items[].quantity | number | 필수 | 판매 수량, 1 이상 |
| items[].unitPrice | number | 선택 | 생략 시 상품 판매가 사용 |

요청 예시

| {"items":[{"productId":10,"quantity":12},{"productId":14,"quantity":4}]} |
| --- |

응답 예시

| {"success":true,"data":{   "saleId":501,"totalAmount":68000,"soldAt":"2026-12-16T14:02:00+09:00",   "items":[{"productId":10,"productName":"LED전구 9W 주광색","quantity":12,             "unit":"EA","unitPrice":4500,"remainingQuantity":74},            {"productId":14,"productName":"2구 콘센트","quantity":4,             "unit":"EA","unitPrice":3500,"remainingQuantity":60}] },"error":null} |
| --- |

주요 에러: 400 수량 0 이하·빈 items · 404 없는 상품 · 409 재고보다 많은 판매(INSUFFICIENT_STOCK)

#### 4.3.2 판매 취소·반품

| 메서드·경로 | 권한 |
| --- | --- |
| POST /api/v1/sales/{saleId}/cancel | 공통 |

판매를 취소하고 재고를 복구한다. 원래 기록은 지우지 않고 반대 기록(stock_movements, type=RETURN)을 남긴다. 이미 취소된 판매는 다시 취소할 수 없다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| saleId | number | 필수 | 경로 파라미터 |
| reason | string | 선택 | 취소·반품 사유 |

요청 예시

| {"reason":"고객 반품"} |
| --- |

응답 예시

| {"success":true,"data":{"saleId":501,"status":"CANCELLED","restoredItems":[{"productId":10,"quantity":12,"unit":"EA","remainingQuantity":86},{"productId":14,"quantity":4,"unit":"EA","remainingQuantity":64}]},"error":null} |
| --- |

주요 에러: 404 없는 판매 · 409 이미 취소된 판매

#### 4.3.3 입고 등록

| 메서드·경로 | 권한 |
| --- | --- |
| POST /api/v1/stock/inbound | 공통 |

발주와 무관한 일반 입고를 등록한다. 재고가 증가하고 stock_movements(type=INBOUND)가 남는다. 발주 건 입고는 발주 입고 처리 API(4.4.7)를 사용한다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| productId | number | 필수 | 상품 ID |
| quantity | number | 필수 | 입고 수량, 1 이상 |
| reason | string | 선택 | 예: 전기 자재상 납품 |

요청 예시

| {"productId":12,"quantity":10,"reason":"전기 자재상 납품"} |
| --- |

응답 예시

| {"success":true,"data":{"productId":12,"productName":"HIV전선 2.5SQ 100m롤","quantity":10,"unit":"ROLL","remainingQuantity":13},"error":null} |
| --- |

주요 에러: 400 수량 0 이하 · 404 없는 상품

#### 4.3.4 재고 조정

| 메서드·경로 | 권한 |
| --- | --- |
| POST /api/v1/stock/adjustments | 공통 |

파손·분실·실사 차이로 재고를 조정한다. quantity는 증감값이며 음수도 가능하다. 조정 후 재고가 음수가 되면 거부한다. 사유는 필수다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| productId | number | 필수 | 상품 ID |
| quantity | number | 필수 | 증감 수량, 0 불가, 음수 가능 |
| reason | string | 필수 | 파손·분실·실사 차이 등 |

요청 예시

| {"productId":11,"quantity":-2,"reason":"LED형광등 파손"} |
| --- |

응답 예시

| {"success":true,"data":{"productId":11,"productName":"LED형광등 20W","quantity":-2,"unit":"EA","remainingQuantity":16},"error":null} |
| --- |

주요 에러: 400 사유 누락·수량 0 · 404 없는 상품 · 409 조정 후 재고 음수

#### 4.3.5 움직임 기록 조회

| 메서드·경로 | 권한 |
| --- | --- |
| GET /api/v1/stock-movements | 공통 |

입출고 이력을 최신순으로 조회한다. 상품별·유형별·기간별 필터를 지원한다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| productId | number | 선택 | 상품 필터 |
| type | string | 선택 | SALE/INBOUND/ADJUSTMENT/RETURN |
| from / to | string | 선택 | ISO 8601 기간 |
| page / size | number | 선택 | 페이지네이션 |

응답 예시

| {"success":true,"data":{"items":[   {"id":9001,"productId":10,"productName":"LED전구 9W 주광색","type":"SALE",    "quantity":-12,"unit":"EA","reason":null,"createdByName":"김직원",    "createdAt":"2026-12-16T14:02:00+09:00"},   {"id":9000,"productId":12,"productName":"HIV전선 2.5SQ 100m롤",    "type":"INBOUND","quantity":10,"unit":"ROLL","reason":"전기 자재상 납품",    "createdByName":"사장","createdAt":"2026-12-16T13:40:00+09:00"} ],"page":0,"size":20,"totalElements":2,"totalPages":1},"error":null} |
| --- |

주요 에러: 400 잘못된 type·기간

### 4.4 발주

AI 추천은 제안일 뿐 확정은 사장이 한다. 발주 상태는 DRAFT(작성중) → APPROVED(승인·입고 대기) → RECEIVED(입고완료) 또는 CANCELLED(취소)로 흐르며, 부분 입고 시 PARTIALLY_RECEIVED를 거친다.

#### 4.4.1 발주 추천 목록

| 메서드·경로 | 권한 |
| --- | --- |
| GET /api/v1/purchase-orders/recommendations | 공통 |

최신 수요예측에서 권장 발주량이 있는 상품을 반환한다. 예측이 없으면 안전재고 기준으로 부족한 상품만 반환한다. 이미 입고 대기 중인 상품은 pendingQuantity로 표시하고 권장량 계산에서 차감해 중복 발주를 막는다. 거래처가 다르면 화면에서 거래처별로 묶어 보여준다.

응답 예시

| {"success":true,"data":{"basedOnForecastAt":"2026-12-16T09:00:00+09:00","items":[   {"productId":11,"productName":"LED형광등 20W","category":"LIGHTING",    "quantity":18,"safetyStock":30,"unit":"EA","stockoutDate":"2026-12-18",    "recommendedQuantity":68,"pendingQuantity":0,"supplier":"조명 도매상",    "reason":"최근 4주 평균 주 56개, 증가 추세"},   {"productId":12,"productName":"HIV전선 2.5SQ 100m롤","category":"ELECTRICAL",    "quantity":3,"safetyStock":5,"unit":"ROLL","stockoutDate":"2026-12-19",    "recommendedQuantity":8,"pendingQuantity":0,"supplier":"전기 자재상",    "reason":"최근 4주 평균 주 6롤"},   {"productId":13,"productName":"누전차단기 30A","category":"ELECTRICAL",    "quantity":0,"safetyStock":10,"unit":"EA","stockoutDate":"2026-12-16",    "recommendedQuantity":4,"pendingQuantity":20,"supplier":"전기 자재상",    "reason":"품절, 입고 대기 20개 반영 후 추가 권장량"} ]},"error":null} |
| --- |

주요 에러: 401 인증 실패

#### 4.4.2 발주서 생성

| 메서드·경로 | 권한 |
| --- | --- |
| POST /api/v1/purchase-orders | 사장 |

추천 수량을 그대로 쓰거나 수정해서 발주서를 만든다. 생성 직후 상태는 DRAFT다. 조명 도매상·전기 자재상·철물 도매상처럼 거래처가 다르면 발주서를 나눠 만든다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| supplier | string | 필수 | 거래처 |
| items | array | 필수 | 발주 항목 |
| items[].productId | number | 필수 | 상품 ID |
| items[].quantity | number | 필수 | 발주 수량, 상품 단위 기준 1 이상 |
| items[].unitCost | number | 선택 | 매입 단가, 생략 시 상품 매입가 |

요청 예시

| {"supplier":"전기 자재상","items":[{"productId":12,"quantity":8},{"productId":13,"quantity":4}]} |
| --- |

응답 예시

| {"success":true,"data":{"id":77,"supplier":"전기 자재상","status":"DRAFT",  "totalAmount":464000,  "items":[{"productId":12,"productName":"HIV전선 2.5SQ 100m롤","quantity":8,            "unit":"ROLL","receivedQuantity":0,"unitCost":52000},           {"productId":13,"productName":"누전차단기 30A","quantity":4,            "unit":"EA","receivedQuantity":0,"unitCost":12000}] },"error":null} |
| --- |

주요 에러: 400 빈 items·수량 0 이하 · 404 없는 상품 · 403 직원이 호출

#### 4.4.3 발주 목록

| 메서드·경로 | 권한 |
| --- | --- |
| GET /api/v1/purchase-orders | 공통 |

발주 내역을 최신순으로 조회한다. 상태와 거래처 필터를 지원한다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| status | string | 선택 | DRAFT/APPROVED/PARTIALLY_RECEIVED/RECEIVED/CANCELLED |
| supplier | string | 선택 | 거래처 부분 검색 |
| page / size | number | 선택 | 페이지네이션 |

응답 예시

| {"success":true,"data":{"items":[   {"id":77,"supplier":"전기 자재상","status":"APPROVED","itemCount":2,    "totalAmount":464000,"orderedAt":"2026-12-16T10:00:00+09:00"} ],"page":0,"size":20,"totalElements":1,"totalPages":1},"error":null} |
| --- |

주요 에러: 400 잘못된 status

#### 4.4.4 발주 상세

| 메서드·경로 | 권한 |
| --- | --- |
| GET /api/v1/purchase-orders/{orderId} | 공통 |

발주 항목별 발주 수량, 입고 수량, 남은 수량과 상품 단위를 조회한다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| orderId | number | 필수 | 경로 파라미터 |

응답 예시

| {"success":true,"data":{"id":77,"supplier":"전기 자재상",  "status":"PARTIALLY_RECEIVED",  "items":[{"productId":12,"productName":"HIV전선 2.5SQ 100m롤","quantity":8,            "unit":"ROLL","receivedQuantity":8,"remainingQuantity":0,"unitCost":52000},           {"productId":13,"productName":"누전차단기 30A","quantity":4,            "unit":"EA","receivedQuantity":2,"remainingQuantity":2,"unitCost":12000}] },"error":null} |
| --- |

주요 에러: 404 없는 발주

#### 4.4.5 발주 승인

| 메서드·경로 | 권한 |
| --- | --- |
| POST /api/v1/purchase-orders/{orderId}/approve | 사장 |

DRAFT 발주를 승인해 입고 대기 상태로 만든다. orderedAt이 기록된다. 거래처 전송은 시스템 범위 밖이며 사람이 수행한다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| orderId | number | 필수 | 경로 파라미터 |

응답 예시

| {"success":true,"data":{"id":77,"status":"APPROVED","orderedAt":"2026-12-16T10:00:00+09:00"},"error":null} |
| --- |

주요 에러: 404 없는 발주 · 409 DRAFT가 아닌 발주 승인 시도 · 403 직원이 호출

#### 4.4.6 발주 취소

| 메서드·경로 | 권한 |
| --- | --- |
| POST /api/v1/purchase-orders/{orderId}/cancel | 사장 |

발주를 취소 상태로 남긴다. 삭제하지 않는다. 이미 입고가 시작된 발주는 취소할 수 없다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| orderId | number | 필수 | 경로 파라미터 |
| reason | string | 선택 | 취소 사유 |

요청 예시

| {"reason":"전기 자재상 품절"} |
| --- |

응답 예시

| {"success":true,"data":{"id":77,"status":"CANCELLED"},"error":null} |
| --- |

주요 에러: 404 없는 발주 · 409 입고 시작 후 취소 시도 · 403 직원이 호출

#### 4.4.7 입고 처리 (부분 입고)

| 메서드·경로 | 권한 |
| --- | --- |
| POST /api/v1/purchase-orders/{orderId}/receive | 공통 |

도착한 수량만큼 재고를 늘리고 입고 기록을 남긴다. 일부만 도착하면 PARTIALLY_RECEIVED, 전부 도착하면 RECEIVED가 된다. 남은 수량보다 많이 입고할 수 없다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| orderId | number | 필수 | 경로 파라미터 |
| items | array | 필수 | 입고 항목 |
| items[].productId | number | 필수 | 발주에 포함된 상품 |
| items[].receivedQuantity | number | 필수 | 이번 입고 수량, 상품 단위 기준 1 이상 |

요청 예시

| {"items":[{"productId":12,"receivedQuantity":8},{"productId":13,"receivedQuantity":2}]} |
| --- |

응답 예시

| {"success":true,"data":{"id":77,"status":"PARTIALLY_RECEIVED",  "items":[{"productId":12,"receivedQuantity":8,"unit":"ROLL",            "remainingQuantity":0,"currentQuantity":21},           {"productId":13,"receivedQuantity":2,"unit":"EA",            "remainingQuantity":2,"currentQuantity":2}] },"error":null} |
| --- |

주요 에러: 400 발주에 없는 상품 · 404 없는 발주 · 409 승인 전·취소된 발주 입고, 남은 수량 초과 입고

### 4.5 수요예측

판매 기록으로 상품마다 품절 예상일과 권장 발주량을 계산한다. RAG가 아니라 숫자를 계산하는 기능이다. 실행은 사장이 버튼을 누를 때 또는 하루 1회 자동 실행으로 하며, 결과는 실행할 때마다 forecasts에 저장한다. 수량은 각 상품의 unit을 따른다.

#### 4.5.1 수요예측 실행

| 메서드·경로 | 권한 |
| --- | --- |
| POST /api/v1/forecasts/run | 사장 |

Spring Boot가 최근 12주 일별 판매량, 현재고, 안전재고, 입고 대기 수량을 모아 FastAPI 내부 API를 호출하고 결과를 저장한다. 판매 기록이 2주 미만인 상품은 dataSufficient=false로 표시하고 안전재고 기준으로만 추천한다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| horizonDays | number | 선택 | 예측 기간, 기본 7일 |
| leadTimeDays | number | 선택 | 거래처 리드타임, 기본 2일 |

요청 예시

| {"horizonDays":7,"leadTimeDays":2} |
| --- |

응답 예시

| {"success":true,"data":{"forecastRunId":31,"createdAt":"2026-12-16T09:00:00+09:00","items":[   {"productId":11,"productName":"LED형광등 20W","category":"LIGHTING",    "unit":"EA","predictedQuantity":56,"stockoutDate":"2026-12-18",    "recommendedQuantity":68,"supplier":"조명 도매상",    "modelName":"holt","dataSufficient":true,    "reason":"최근 4주 평균 주 56개, 증가 추세"},   {"productId":17,"productName":"실리콘","category":"HARDWARE",    "unit":"EA","predictedQuantity":null,"stockoutDate":null,    "recommendedQuantity":13,"supplier":"철물 도매상",    "modelName":null,"dataSufficient":false,    "reason":"판매 기록 2주 미만, 안전재고 20개와 현재고 7개 기준 추천"} ]},"error":null} |
| --- |

주요 에러: 403 직원이 호출 · 502 FastAPI 장애(AI_SERVER_ERROR) — 재고·판매 기능은 정상 동작

권장 발주량 = 예상 판매량 + 안전재고 − 현재고 − 입고 대기 수량이며, 음수이면 0으로 둔다. 예를 들어 LED형광등 20W는 56 + 30 − 18 − 0 = 68개다.

#### 4.5.2 최신 예측 결과 조회

| 메서드·경로 | 권한 |
| --- | --- |
| GET /api/v1/forecasts/latest | 공통 |

가장 최근 실행 결과를 반환한다. 아직 실행한 적이 없으면 items가 빈 배열이고 forecastRunId는 null이다.

응답 예시

| {"success":true,"data":{"forecastRunId":31,"createdAt":"2026-12-16T09:00:00+09:00","items":[]},"error":null} |
| --- |

주요 에러: 401 인증 실패

#### 4.5.3 지난 예측 vs 실제 비교

| 메서드·경로 | 권한 |
| --- | --- |
| GET /api/v1/forecasts/compare | 공통 |

과거 예측 수량과 같은 기간 실제 판매량을 비교해 정확도를 확인한다. 오차율은 |예측−실제| ÷ 실제 × 100이며 실제가 0이면 null이다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| productId | number | 선택 | 상품 필터 |
| from / to | string | 선택 | 예측 실행일 기간 yyyy-MM-dd |

응답 예시

| {"success":true,"data":{"items":[   {"productId":11,"productName":"LED형광등 20W","unit":"EA",    "forecastAt":"2026-12-09","predictedQuantity":52,"actualQuantity":56,    "errorRate":7.1,"modelName":"holt"} ]},"error":null} |
| --- |

주요 에러: 400 잘못된 기간

### 4.6 RAG 문서 Q&A

거래처 계약서, 제품 규격표, 호환표, 반품 규정, 직원 매뉴얼을 AI가 검색해 근거와 함께 답한다. 문서 메타데이터는 MySQL documents에, 문서 조각과 임베딩은 벡터 DB에 저장한다. 재고 숫자 질문은 RAG가 아니라 상품 조회 API로 답한다.

차단기 용량, 전선 규격, 허용전류, 제품 호환, 설치 방법처럼 전기 안전과 관련된 질문은 답변과 출처에 더해 safetyNotice를 반드시 포함한다.

안전 관련 답변은 문서 근거 범위 안에서만 설명하고, 부하·설치 환경·기존 배선 상태에 따라 달라질 수 있음을 밝힌다. 최종 판단과 작업은 자격 있는 전기공사 담당자가 확인하도록 안내한다.

근거를 찾지 못하면 안전 관련 질문도 추측으로 답하지 않는다. found=false, 빈 sources, safetyNotice를 함께 반환한다.

LED형광등 안정기 호환처럼 모델·규격이 결과를 바꾸는 질문은 문서에 적힌 모델명과 규격을 출처 발췌에 포함한다.

#### 4.6.1 문서 업로드

| 메서드·경로 | 권한 |
| --- | --- |
| POST /api/v1/documents | 사장 |

PDF, txt, md 문서를 multipart/form-data로 업로드한다. Spring Boot가 documents에 메타데이터를 저장한 뒤 FastAPI 내부 API로 전달해 조각 분할과 벡터 저장을 맡긴다. 처리가 끝나면 status가 READY가 된다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| file | file | 필수 | PDF/txt/md 파일 |
| title | string | 선택 | 문서 제목, 생략 시 파일명 |

요청 예시

| Content-Type: multipart/form-data file=@전기-자재상-거래조건.pdf title=전기 자재상 거래 조건 |
| --- |

응답 예시

| {"success":true,"data":{"id":5,"fileName":"전기-자재상-거래조건.pdf",  "title":"전기 자재상 거래 조건","status":"READY",  "uploadedByName":"사장","createdAt":"2026-12-16T11:00:00+09:00"},"error":null} |
| --- |

주요 에러: 400 지원하지 않는 확장자·빈 파일 · 403 직원이 호출 · 502 FastAPI 장애 시 status=FAILED로 저장하고 재업로드 안내

#### 4.6.2 문서 목록

| 메서드·경로 | 권한 |
| --- | --- |
| GET /api/v1/documents | 공통 |

업로드된 문서 목록과 처리 상태를 조회한다. 예: 전기 자재상 거래 조건, LED 조명 호환표, NEON 직원 매뉴얼.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| page / size | number | 선택 | 페이지네이션 |

응답 예시

| {"success":true,"data":{"items":[   {"id":5,"fileName":"전기-자재상-거래조건.pdf","title":"전기 자재상 거래 조건",    "status":"READY","uploadedByName":"사장",    "createdAt":"2026-12-16T11:00:00+09:00"},   {"id":6,"fileName":"LED-조명-호환표.pdf","title":"LED 조명 호환표",    "status":"READY","uploadedByName":"사장",    "createdAt":"2026-12-16T11:10:00+09:00"} ],"page":0,"size":20,"totalElements":2,"totalPages":1},"error":null} |
| --- |

주요 에러: 401 인증 실패

#### 4.6.3 문서 삭제

| 메서드·경로 | 권한 |
| --- | --- |
| DELETE /api/v1/documents/{documentId} | 사장 |

문서 메타데이터를 삭제하고 FastAPI를 통해 벡터 DB의 조각도 제거한다. 삭제 후에는 그 문서 내용으로 답하지 않는다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| documentId | number | 필수 | 경로 파라미터 |

응답 예시

| {"success":true,"data":{"id":5,"deleted":true},"error":null} |
| --- |

주요 에러: 404 없는 문서 · 403 직원이 호출 · 502 벡터 삭제 실패 시 재시도 필요 상태로 기록

#### 4.6.4 RAG 문서 질문

| 메서드·경로 | 권한 |
| --- | --- |
| POST /api/v1/rag/questions | 공통 |

질문을 Spring Boot가 FastAPI로 전달하고, 답변과 출처를 반환한다. 근거를 찾지 못하면 지어내지 않고 found=false로 답한다. 출처 없는 답변은 보여주지 않는다. 차단기·전선·호환·설치 질문은 safetyNotice가 필수다. LLM 비용 관리를 위해 로그인 사용자만 호출할 수 있고, 필요하면 사용자별 일일 횟수 제한을 둔다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| question | string | 필수 | 질문 문장, 최대 500자 권장 |

요청 예시

| {"question":"누전차단기 30A에 HIV전선 2.5SQ를 연결해도 돼?"} |
| --- |

응답 예시

| {"success":true,"data":{"found":true,  "answer":"문서만으로는 사용 가능 여부를 확정할 수 없습니다. 부하 전류, 전선 허용전류, 설치 환경과 기존 배선 상태를 함께 확인해야 합니다.",  "sources":[{"documentId":7,"title":"전기 자재 규격표",              "excerpt":"차단기 정격과 전선 규격은 부하와 설치 조건을 확인해 선정한다."}],  "safetyNotice":"전기 작업 전 전원을 차단하고, 최종 판단과 작업은 자격 있는 전기공사 담당자가 확인하세요." },"error":null} |
| --- |

주요 에러: 400 빈 질문 · 502 FastAPI·LLM 장애

LED형광등 안정기 호환 질문도 같은 규칙을 따른다. 예를 들어 “LED형광등 20W를 기존 형광등 안정기에 그대로 끼워도 돼?”라고 물으면, 호환표에 적힌 모델·안정기 종류를 출처로 제시하고, 문서에 없는 조합은 가능하다고 단정하지 않는다.

근거가 없을 때의 응답은 다음과 같다.

| {"success":true,"data":{"found":false,  "answer":"문서에서 찾지 못했습니다.","sources":[],  "safetyNotice":"전기 안전과 관련된 판단은 자격 있는 전기공사 담당자가 확인하세요."},  "error":null} |
| --- |

### 4.7 대시보드

아침에 열면 오늘 봐야 할 것만 보인다. 대시보드는 보기 전용이며 숫자 수정은 각 기능 API로 한다. 예측이 없으면 안전재고 기준으로 부족 상품만 보여준다.

#### 4.7.1 대시보드 요약

| 메서드·경로 | 권한 |
| --- | --- |
| GET /api/v1/dashboard/summary | 공통 |

품절 수, 부족 수, 입고 대기 건수, 어제 판매 수량과 금액을 반환한다. 단위가 다른 상품의 판매 수량은 합산 지표로만 사용하고, 금액을 함께 보여준다.

응답 예시

| {"success":true,"data":{"outOfStockCount":1,"lowStockCount":3,  "pendingOrderCount":2,"yesterdaySalesQuantity":86,  "yesterdaySalesAmount":412000},"error":null} |
| --- |

주요 에러: 401 인증 실패

#### 4.7.2 발주 필요 목록

| 메서드·경로 | 권한 |
| --- | --- |
| GET /api/v1/dashboard/reorder-needed | 공통 |

품절·부족 상품과 권장 발주량을 품절 임박 순으로 반환한다. 발주 추천 목록(4.4.1)과 같은 데이터를 대시보드용으로 줄인 형태이며, 카테고리·단위·거래처·보관 위치를 포함한다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| limit | number | 선택 | 최대 건수, 기본 10 |

응답 예시

| {"success":true,"data":{"items":[   {"productId":13,"productName":"누전차단기 30A","category":"ELECTRICAL",    "quantity":0,"unit":"EA","status":"OUT_OF_STOCK","location":"전기 B-01",    "stockoutDate":"2026-12-16","recommendedQuantity":4,    "pendingQuantity":20,"supplier":"전기 자재상"},   {"productId":11,"productName":"LED형광등 20W","category":"LIGHTING",    "quantity":18,"unit":"EA","status":"LOW","location":"조명 A-02",    "stockoutDate":"2026-12-18","recommendedQuantity":68,    "pendingQuantity":0,"supplier":"조명 도매상"},   {"productId":12,"productName":"HIV전선 2.5SQ 100m롤","category":"ELECTRICAL",    "quantity":3,"unit":"ROLL","status":"LOW","location":"전기 B-03",    "stockoutDate":"2026-12-19","recommendedQuantity":8,    "pendingQuantity":0,"supplier":"전기 자재상"} ]},"error":null} |
| --- |

주요 에러: 401 인증 실패

#### 4.7.3 최근 움직임

| 메서드·경로 | 권한 |
| --- | --- |
| GET /api/v1/dashboard/recent-movements | 공통 |

최근 입출고 기록을 반환한다. 기본 10건이다.

요청 파라미터·바디

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| limit | number | 선택 | 최대 건수, 기본 10, 최대 50 |

응답 예시

| {"success":true,"data":{"items":[   {"id":9001,"productName":"LED전구 9W 주광색","type":"SALE","quantity":-12,    "unit":"EA","createdByName":"김직원",    "createdAt":"2026-12-16T14:02:00+09:00"} ]},"error":null} |
| --- |

주요 에러: 401 인증 실패

## 5. Spring Boot-FastAPI 내부 API

이 장의 API는 외부 공개가 아니다. Spring Boot만 호출하며, 네트워크와 방화벽으로 외부 접근을 차단한다. 내부 호출에는 별도 내부 토큰(예: X-Internal-Token 헤더)을 사용하고, 사용자 JWT를 그대로 전달하지 않는다. FastAPI는 MySQL에 직접 접근하지 않는다. 필요한 데이터는 Spring Boot가 요청 바디로 전달하고, 결과 저장은 Spring Boot가 수행한다.

| 메서드 | 내부 경로 | 설명 | 호출 시점 |
| --- | --- | --- | --- |
| POST | /internal/forecast | 수요예측 계산 | 예측 실행 API 호출 시 |
| POST | /internal/rag/documents | 문서 조각 분할·벡터 저장 | 문서 업로드 시 |
| DELETE | /internal/rag/documents/{documentId} | 벡터 조각 삭제 | 문서 삭제 시 |
| POST | /internal/rag/questions | 문서 검색·답변 생성 | RAG 질문 시 |
| GET | /internal/health | 상태 확인 | 모니터링·장애 판단 |

### 5.1 수요예측 요청·응답

Spring Boot는 상품별 일별 판매량(최근 12주), 현재고, 안전재고, 입고 대기 수량, 리드타임을 보낸다. FastAPI는 이동평균·지수평활·Holt 중 오차(MAPE)가 낮은 모델을 골라 결과를 반환한다.

요청 예시 (POST /internal/forecast)

| {   "horizonDays": 7, "leadTimeDays": 2,   "products": [{     "productId": 11, "productName": "LED형광등 20W",     "category": "LIGHTING", "unit": "EA",     "currentQuantity": 18, "safetyStock": 30, "pendingQuantity": 0,     "dailySales": [{"date":"2026-12-15","quantity":8},                    {"date":"2026-12-14","quantity":7}]   }] } |
| --- |

응답 예시

| {   "results": [{     "productId": 11, "predictedQuantity": 56,     "stockoutDate": "2026-12-18", "recommendedQuantity": 68,     "modelName": "holt", "dataSufficient": true,     "reason": "최근 4주 평균 주 56개, 증가 추세"   }] } |
| --- |

### 5.2 RAG 문서 등록·삭제

문서 등록은 multipart로 파일과 documentId를 전달한다. FastAPI는 문서를 조각으로 나눠 임베딩하고 벡터 DB에 documentId와 함께 저장한 뒤 조각 수를 반환한다. 삭제는 documentId 기준으로 모든 조각을 제거한다.

| POST /internal/rag/documents Content-Type: multipart/form-data documentId=5 file=@전기-자재상-거래조건.pdf   응답: {"documentId":5,"chunkCount":42,"status":"READY"} |
| --- |

| DELETE /internal/rag/documents/5 응답: {"documentId":5,"deletedChunks":42} |
| --- |

### 5.3 RAG 질문·응답

FastAPI는 질문과 비슷한 문서 조각을 검색하고, 그 조각만을 근거로 LLM 답변을 만든다. 근거가 없으면 found=false를 반환한다. 차단기 용량·전선 규격·호환·설치 질문은 출처와 safetyNotice를 함께 반환하고, Spring Boot도 safetyNotice가 빠진 안전 관련 응답을 그대로 통과시키지 않는다.

| POST /internal/rag/questions {"question":"누전차단기 30A에 HIV전선 2.5SQ를 연결해도 돼?"}   응답: {"found":true,  "answer":"문서만으로는 사용 가능 여부를 확정할 수 없습니다. 부하와 설치 조건 확인이 필요합니다.",  "sources":[{"documentId":7,"title":"전기 자재 규격표","excerpt":"차단기 정격과 전선 규격은..."}],  "safetyNotice":"전기 작업 전 전원을 차단하고, 자격 있는 전기공사 담당자가 확인하세요."} |
| --- |

### 5.4 FastAPI 장애 시 Spring Boot 동작

| 상황 | Spring Boot 동작 |
| --- | --- |
| 예측 호출 실패·시간 초과 | 502 AI_SERVER_ERROR 반환. 기존 최신 예측 결과는 그대로 조회 가능 |
| RAG 질문 실패 | 502 반환. 화면에는 잠시 후 다시 시도 안내 |
| 문서 업로드 중 실패 | documents.status=FAILED로 저장, 재업로드 안내 |
| 문서 삭제 중 벡터 삭제 실패 | 삭제 재시도 대상으로 기록하고 운영 로그 남김 |
| FastAPI 전체 중단 | 상품·재고·판매·입고·발주·대시보드는 정상 동작. 예측·RAG만 오류 표시 |

내부 호출 시간 제한은 예측 30초, RAG 질문 30초, 문서 등록 60초를 기본으로 하고, 자동 재시도는 하지 않는다. 재시도가 필요하면 사용자가 다시 실행한다.

## 6. 시퀀스 다이어그램

### 6.1 로그인·토큰 회전 흐름

로그인하면 Access Token과 Refresh Token을 발급하고 Refresh Token 해시만 저장한다. Access Token이 만료되면 Refresh Token을 회전해 새 토큰 쌍을 받고, 로그아웃하면 Refresh Token을 폐기한다.

그림 1. 인증 시퀀스 — Access Token 30분, Refresh Token 14일 회전·해시 저장·폐기.

### 6.2 판매 등록 흐름

판매 등록은 재고 확인부터 기록 저장까지 하나의 트랜잭션으로 처리한다. LED전구 9W 주광색 12개를 판매하면 현재고가 86개에서 74개로 줄고, 재고가 부족하면 아무것도 저장하지 않고 409를 반환한다.

그림 2. 판매 등록 시퀀스 — 재고 확인·차감·기록 저장이 한 트랜잭션으로 묶인다.

### 6.3 수요예측·발주 흐름

예측은 FastAPI가 계산하고 Spring Boot가 저장한다. LED형광등 20W 예측처럼 권장량은 제안일 뿐이며, 발주서 작성과 승인은 사장이 하고 입고 처리 시점에 재고가 증가한다.

그림 3. 수요예측·발주 시퀀스 — AI는 추천까지, 확정과 입고는 사람이 수행한다.

## 부록. 구현 체크리스트

공개 API 34개가 모두 공통 응답 형식(success/data/error)을 따르는가

Windows 로컬·Docker 없음, MySQL neon_inventory, JPA+Lombok ddl-auto: update 조건을 지키는가

로그인이 Access Token 30분과 Refresh Token 14일을 발급하고, refresh_tokens에는 해시만 저장되는가

재발급 때마다 Refresh Token이 회전하고, 폐기된 토큰 재사용 시 해당 사용자의 토큰이 모두 폐기되는가

로그아웃과 계정 비활성화가 Refresh Token을 폐기하는가

토큰 없음·만료는 401 JSON, 직원 권한 부족은 403 JSON으로 반환되는가

비밀번호가 BCrypt 해시로 저장되고 응답·로그에 포함되지 않는가

CORS가 http://localhost:3000만 허용하고 Authorization·Content-Type 헤더를 허용하는가

상품 카테고리·브랜드·모델명·규격·보관 위치·단위와 카테고리·브랜드·규격 검색이 동작하는가

직원이 상품 삭제·발주 승인·문서 업로드를 호출하면 서버가 403을 반환하는가

재고보다 많은 판매가 409로 거부되고 재고와 기록이 그대로인가

판매·입고·조정·반품마다 stock_movements, 담당자, 상품 단위가 남는가

부분 입고 후 남은 수량과 발주 상태가 정확한가

프론트엔드는 Spring Boot만, FastAPI는 Spring Boot만 호출하는가

FastAPI를 꺼도 재고·판매 화면이 동작하고 예측·RAG만 오류를 표시하는가

RAG 답변이 출처를 포함하고, 문서에 없는 질문에는 모른다고 답하는가

차단기·전선·호환·설치 질문에 출처와 safetyNotice가 함께 반환되는가
