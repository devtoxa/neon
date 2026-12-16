# NEON — 전기·조명·철물 가게 재고관리 시스템

전기/조명/철물 가게 **NEON**의 재고관리 시스템 프로젝트입니다.
재고·판매·발주 관리에 수요예측 AI와 문서 Q&A(RAG)를 더하는 것을 목표로,
지금은 **설계 단계**이며 구현은 OpenCode로 단계별로 진행합니다.

소개 페이지: https://devtoxa.github.io/neon/

[![NEON 설계기 영상](https://img.youtube.com/vi/Gc4SmnrXgJA/maxresdefault.jpg)](https://youtu.be/Gc4SmnrXgJA)

> ▶ [NEON PROJECT 영상 보기](https://youtu.be/Gc4SmnrXgJA) — 설계 과정을 1분 42초 영상으로 정리했습니다.

## 이 저장소의 파일, 누가 보나요?

이 저장소는 **사람이 확인하는 문서**와 **AI가 읽고 구현하는 문서**로 나뉘어 있습니다.

### 👤 사람이 확인하는 문서 — `NEON-설계문서-Word.zip`

사람이 눈으로 보고 확인하기 위한 Word 설계문서 모음입니다.
압축을 풀면 다이어그램과 와이어프레임 그림까지 들어 있는 문서 4종이 나옵니다.

| 문서 | 내용 |
|---|---|
| 01-PRD-기획설계서.docx | 요구사항, 업무 흐름, Use Case, JWT 흐름, ERD, 인수 조건 |
| 02-API-명세서.docx | 공개 API 34개, JWT 인증, 권한표, 내부 API |
| 03-화면설계서.docx | 화면 13개 와이어프레임, Zustand 상태 설계 |
| 04-DB-설계서.docx | ERD, 테이블 12개 상세, JPA 매핑 규칙 |

> GitHub에서는 압축 안의 Word 파일을 바로 볼 수 없으니, 내려받아 압축을 풀어 확인하세요.
> 같은 내용의 마크다운 버전은 아래 `docs/`에서 바로 읽을 수 있습니다.

### 🤖 AI가 읽고 구현하는 문서 — `AGENTS.md` + `docs/`

구현을 맡은 AI(OpenCode)가 읽는 문서입니다.

- **[AGENTS.md](AGENTS.md)** — 전체 프로젝트 구조와 설명을 담은 **AI용 지침서**입니다.
  기술 스택, 확정 사항, 인증 방식, 도메인 규칙, 구현 순서가 들어 있으며,
  **구현 과정에서 AI가 판단해 작성하고 계속 업데이트하는 문서**입니다.
  구현이 진행되면서 실제 구조·결정 사항이 바뀌면 이 파일이 함께 갱신됩니다.
- **[docs/](docs/)** — 설계문서 4종의 마크다운 버전입니다. AI가 구현 기준으로 삼습니다.

| 문서 | 내용 |
|---|---|
| [01-PRD-기획설계서](docs/01-PRD-기획설계서.md) | 요구사항, 역할·권한, 업무 규칙, 인수 조건 |
| [02-API-명세서](docs/02-API-명세서.md) | 공개 API 34개, JWT + Spring Security, Spring ↔ FastAPI 내부 API |
| [03-화면설계서](docs/03-화면설계서.md) | 화면 13개, 카테고리·규격 검색, Zustand 상태 설계 |
| [04-DB-설계서](docs/04-DB-설계서.md) | ERD, 테이블 12개, JPA + Lombok 매핑 규칙 |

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
