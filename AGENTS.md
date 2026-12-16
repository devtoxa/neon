# NEON 재고관리 시스템 — 구현 지침

전기/조명/철물 가게 NEON의 재고관리 시스템. 구현 전에 아래 문서를 먼저 읽는다.

- `docs/01-PRD-기획설계서.md` — 요구사항, 역할·권한, 업무 규칙, 인수 조건
- `docs/02-API-명세서.md` — 공개 API 34개, JWT 인증, Spring ↔ FastAPI 내부 API
- `docs/03-화면설계서.md` — 화면 13개, 공통 레이아웃, Zustand 상태 설계
- `docs/04-DB-설계서.md` — 테이블 12개, JPA 매핑 규칙, 데이터 규칙

다이어그램·와이어프레임 그림은 설계문서(Word) 패키지를 참조한다.
문서와 다르게 구현해야 할 부분이 있으면 임의로 바꾸지 말고 먼저 알린다.

## 확정 사항 (바꾸지 말 것)

- 실행 환경: Windows 로컬에서 각 서버를 직접 실행. Docker 사용 금지.
- 프론트엔드: Next.js + Zustand + Tailwind CSS
- 서버 1 (메인): Spring Boot — 인증, 상품, 재고, 판매·입출고, 발주
- 서버 2 (AI): FastAPI — 수요예측, RAG 문서 Q&A
- DB: MySQL (이미 설치·설정됨), 데이터베이스 이름 `neon_inventory`
- 테이블은 Spring Data JPA + Lombok 엔티티로 자동 생성. `ddl-auto: update`,
  `create`/`create-drop` 금지. SQL DDL 직접 실행 금지.
- 비밀값(DB 비밀번호, JWT 키)은 코드·문서에 적지 말고 환경 변수로 관리.

## 인증 (JWT + Spring Security)

- 사용자의 기존 레포 `github.com/devtoxa/securityboard`의 패턴을 참고한다.
  단, 그 레포의 비밀값·키는 복사하지 않는다.
- BCrypt 비밀번호 해시, Stateless, JwtFilter에서 Bearer 토큰 검증.
- Access Token 30분, Refresh Token 14일 회전(rotation).
- 인증 경로는 /api/v1/auth/login, /api/v1/auth/refresh, /api/v1/auth/logout으로 통일한다. Refresh Token은 응답 본문이 아니라 httpOnly 쿠키(Set-Cookie, SameSite=Lax, Path=/api/v1/auth)로만 전달하고, Access Token만 응답 본문에 담아 Zustand 메모리에 보관한다. CORS allowCredentials=true, 프론트 fetch credentials: "include".
  Refresh Token은 `refresh_tokens` 테이블에 SHA-256 해시만 저장하고,
  로그아웃·계정 비활성화 시 폐기, 재사용 감지 시 전체 폐기.
- 역할 OWNER/STAFF, `@PreAuthorize`로 엔드포인트 권한 분리.
- 401(인증 실패)/403(권한 부족)은 JSON으로 응답. CORS는 `http://localhost:3000`.
- 프론트: Access Token은 메모리 보관(localStorage 저장 금지),
  만료 시 Refresh Token으로 자동 재발급 후 원래 요청 1회 재시도.

## 도메인 규칙

- 카테고리: 조명 / 전기 / 철물. 상품 속성 brand, model_name, spec(규격),
  location(보관 위치), unit(개/m/롤/박스/세트).
- 프론트엔드는 Spring Boot만 호출, FastAPI는 Spring Boot만 호출.
- 재고 변경은 Spring Boot에서만, 모든 변경은 stock_movements 원장에 기록.
- 재고 음수 불가. 상품·사용자는 삭제 대신 비활성화. 기록 수정 금지.
- AI는 추천·답변만, 발주 확정은 OWNER 승인.
- RAG 전기 안전 답변은 출처 문서 필수 + 전문가 상담 고지, 근거 없으면 단정 금지.

## 구현 순서

1. 1단계: 인증(JWT)·재고·판매/입출고·권한·대시보드
2. 2단계: 발주·수요예측
3. 3단계: RAG 문서 Q&A

각 단계마다 PRD 인수 조건을 확인하고 다음 단계로 넘어간다.

## 4단계 확장: Ollama 로컬 AI (구현 완료 후)

1~3단계 구현이 끝난 뒤, 로컬 Ollama를 붙여 확장한다.

- RAG 문서 Q&A의 LLM은 Ollama 로컬 모델(예: qwen2.5:7b)을 쓴다.
  FastAPI가 벡터 DB에서 근거 문서를 찾고, Ollama가 출처와 함께 답한다.
  API 비용 없이 가게 PC 안에서만 돌고, 문서가 외부로 나가지 않는다.
- 수요예측 숫자는 LLM이 계산하지 않는다. 품절 예상일·권장 발주량은
  통계 계산(이동평균·지수평활 등)으로 구하고, Ollama는 결과를
  사람이 읽기 쉬운 문장으로 설명하는 역할만 맡는다.
- 자연어 재고 질문("누전차단기 30A 재고 있어?"), 발주 추천 이유 설명,
  상품 규격 문의 응대를 붙일 수 있다.
- Ollama가 꺼져 있어도 재고·판매 같은 핵심 기능은 그대로 동작해야 한다.
  AI 기능은 FastAPI 뒤에 분리하고, 실패 시 안내 메시지로 대체한다.
- 전기 안전 관련 답변은 출처 문서 필수 + 전문가 상담 고지, 근거 없으면 단정 금지.
