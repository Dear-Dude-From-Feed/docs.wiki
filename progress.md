# d2f2 프로젝트 진행 상태

> 가변 문서 — 작업 완료 시 직접 갱신

---

## 현재 상태

| 항목 | 값 |
|------|-----|
| **현재 단계** | v0.2.0 완료 — CLI 소켓 전환 & 데몬 관리 |
| **마지막 갱신** | 2026-02-28T04:00 |
| **다음 작업** | Flutter Desktop GUI |

---

## 프로젝트 구조

| 프로젝트 | 상태 | 비고 |
|----------|------|------|
| **d2f2** | v0.1.0 완료 | 헤드리스 엔진 라이브러리, 진입점: `d2f2::Engine` |
| **d2f2d** | v0.2.0 완료 | 데몬 프로세스 — 소켓 IPC 서버, 핸드셰이크, detach/verbose |
| **d2f2_cli** | v0.2.0 완료 | CLI, 바이너리: `feed` / `feed-cli`, 원샷 모드, start/stop/status |
| **d2f2-flutter** | Phase 7 완료 (archived) | Flutter UI + 플러그인, 상품화 대상 아님 |

---

## d2f2 (엔진) 진행

→ 상세: [core-progress](core-progress)

| 일시 | 내용 |
|------|------|
| 2026-02-28T04:00 | v0.2.0 릴리즈: 빌드/통합 테스트 통과, daemonize fork+tokio 이슈 해결(런타임 생성 전 fork), 릴리즈 노트 작성 |
| 2026-02-28T02:30 | 프로토콜 핸드셰이크(PROTOCOL_VERSION), feed start/stop/status 서브커맨드(d2f2d spawn), --verbose 옵션(데몬/CLI) |
| 2026-02-28T02:00 | CLI 원샷 모드: `feed games` 등 인자로 즉시 실행, args 파싱 리팩토링. 데몬 Detach 모드: `--daemon`/`--stop`/`--pid`/`--log` (Unix only, daemonize 크레이트) |
| 2026-02-28T01:00 | CLI 소켓 클라이언트 전환: Engine 직접 사용 → d2f2d 소켓 연결, 프로토콜 타입 d2f2 크레이트로 이동, SocketClient 모듈 신규 작성 |
| 2026-02-27T22:00 | 명칭 리네이밍: d2f2_core→d2f2, D2F2Core→Engine, CoreConfig→Config, CoreError→Error, CLI 바이너리 feed/feed-cli |
| 2026-02-26T18:10 | 프로젝트 방향 결정: d2f2-flutter에서 코어 분리 |
| 2026-02-26T18:30 | API 명세 v0.1.0 초안 (모델 4+1, 커맨드 12, 쿼리 10, 이벤트 5, 저장소 5) |
| 2026-02-26T18:35 | 위키 재구성: flutter/ 아카이브 + core/ 신규 섹션 |
| 2026-02-26T18:35 | 폴더 재구성: d2f2core→d2f2-flutter, packages→d2f2-flutter-*, flutter/ 격리 |
| 2026-02-27T17:00 | d2f2d v0.1.0 완료: IPC 프로토콜, 핸들러, 소켓 서버, graceful shutdown |
| 2026-02-27T16:30 | 코어 직렬화 보강: Command/Query/Event/Error에 Serialize/Deserialize, Repository trait에 Send 바운드 |
| 2026-02-27T15:00 | 아키텍처 결정: 데몬(d2f2d) + 소켓 IPC 구조 |
| 2026-02-27T13:00 | d2f2_cli v0.1.0, SQLite 저장소 구현 완료 |
| 2026-02-26T22:30 | 코어 엔진 v0.1.0 전체 구현 (모델·저장소·이벤트·커맨드·쿼리·비즈니스룰·진입점·인메모리저장소·통합테스트) |
| 2026-02-26T18:54 | 기술 스택 결정: Rust |

---

## d2f2-flutter 이력 (archived)

Phase 0~7 완료. 이하 변경 로그는 축약.

| 일시 | 내용 |
|------|------|
| 2026-02-25 | Phase 0~4 구현 완료 (프로젝트 셋업 ~ Web 지원) |
| 2026-02-26 | Phase 5~7 구현 완료 (Plugin API, 클라우드 동기화, macOS) |
| 2026-02-26 | 버그 수정 다수 (P0/P1), i18n, 플러그인 패키지 분리, 로깅 인프라 |
| 2026-02-26T18:10 | **방향 전환** → d2f2-core 분리 결정, d2f2-flutter는 archived |
