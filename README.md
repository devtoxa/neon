# NEON — 전기·조명·철물 가게 재고관리 시스템

전기/조명/철물 가게 **NEON**의 재고관리 시스템 설계문서 저장소입니다.
소개 페이지는 GitHub Pages로 게시됩니다.

## 문서

| 문서 | 내용 |
|---|---|
| [01-PRD-기획설계서](docs/01-PRD-기획설계서.md) | 요구사항, 역할·권한, 업무 흐름, Use Case, JWT 흐름, ERD, 인수 조건 |
| [02-API-명세서](docs/02-API-명세서.md) | 공개 API 34개, JWT + Spring Security, Spring ↔ FastAPI 내부 API |
| [03-화면설계서](docs/03-화면설계서.md) | 화면 13개, 카테고리·규격 검색, Zustand 상태 설계 |
| [04-DB-설계서](docs/04-DB-설계서.md) | ERD, 테이블 12개, JPA + Lombok 매핑 규칙 |
| [AGENTS.md](AGENTS.md) | OpenCode 구현 지침 (확정 사항·인증·도메인 규칙·구현 순서) |

## 기술 스택

- 프론트엔드: Next.js · Zustand · Tailwind CSS
- 서버 1 (메인): Spring Boot · Spring Security + JWT · Spring Data JPA + Lombok
- 서버 2 (AI): FastAPI — 수요예측, RAG 문서 Q&A
- DB: MySQL (`neon_inventory`), 테이블은 JPA 엔티티로 자동 생성
- 실행 환경: Windows 로컬 (Docker 없음)

## 구현 순서

1. JWT 인증 · 재고 · 판매/입출고 · 권한 · 대시보드
2. 발주 관리 · 수요예측 AI
3. RAG 문서 Q&A (규격서·차단기 용량표·전기 안전수칙)
