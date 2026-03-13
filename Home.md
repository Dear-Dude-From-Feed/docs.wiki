# d2f2 — 문서 허브

> 온라인 게임 반복 콘텐츠(숙제) 트래커

---

## 프로젝트 구조

| 프로젝트 | 설명 | 기술 스택 |
|----------|------|----------|
| **d2f2** | 헤드리스 데이터 엔진 (CRUD + 비즈니스 룰) | Rust |
| **d2f2d** | 데몬 프로세스 — 소켓 IPC 서버 | Rust + Tokio |
| **d2f2_cli** | CLI 클라이언트 (`feed` / `feed-cli`) | Rust |
| d2f2-flutter | Flutter UI 클라이언트 (archived) | Flutter + Riverpod + Drift |

---

## 문서

| 문서 | 설명 |
|------|------|
| [API 명세](core-api-spec) | 데이터 모델, 커맨드, 쿼리, 이벤트, 저장소 인터페이스 |
| [엔진 진행 상태](core-progress) | 변경 로그 (상세) |
| [전체 진행 상태](progress) | 프로젝트 전체 진행 요약 |

---

## 릴리즈

| 버전 | 날짜 | 요약 |
|------|------|------|
| [v0.2.0](releases/v0.2.0) | 2026-02-28 | CLI 소켓 전환 & 데몬 관리 |

---

> d2f2-flutter 설계 문서는 `flutter/d2f2-flutter-docs/`에 보존되어 있습니다 (위키 외부).
