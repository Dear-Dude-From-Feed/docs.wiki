# d2f2 (엔진) 진행 상태

> 가변 문서 — 작업 완료 시 직접 갱신

---

## 현재 상태

| 항목 | 값 |
|------|-----|
| **현재 단계** | CLI 소켓 클라이언트 전환 완료 |
| **마지막 갱신** | 2026-02-28T01:30 |
| **다음 작업** | Flutter Desktop GUI |

---

## 변경 로그

| 일시 | 내용 |
|------|------|
| 2026-02-28T01:00 | CLI 소켓 클라이언트 전환: main.rs Engine→SocketClient, 프로토콜 타입 d2f2 크레이트 공유, socket_client.rs 신규 (Unix/Windows 플랫폼별 소켓), CLI args [DB_PATH]→--socket <PATH> |
| 2026-02-27T22:00 | 명칭 리네이밍: crate d2f2_core→d2f2, D2F2Core→Engine, CoreConfig→Config, CoreError→Error, CoreResult→Result, CLI 바이너리 feed/feed-cli 추가. d2f2d/d2f2_cli/테스트 파일 전체 참조 갱신 |
| 2026-02-27T17:00 | d2f2d v0.1.0 구현: protocol.rs(Request/Response JSON 프로토콜), handler.rs(Arc<Mutex<Engine>> + broadcast 이벤트), server.rs(Unix socket/Windows Named Pipe), main.rs(CLI args, graceful shutdown) |
| 2026-02-27T16:30 | 코어 직렬화 보강: Command/Query/Event/Error/PresetFilter에 Serialize/Deserialize 추가, 5종 Repository trait에 Send 바운드 추가 |
| 2026-02-27T15:00 | 아키텍처 결정: 데몬(d2f2d) + 소켓 IPC 구조, Phase1=데몬+CLI+GUI(데스크톱), Phase2=모바일(FFI) |
| 2026-02-27T13:00 | d2f2_cli v0.1.0 구현: 인터랙티브 REPL, 전체 커맨드/쿼리 지원, 에러 처리, 배포 품질 |
| 2026-02-27T12:00 | SQLite 저장소 구현: rusqlite(bundled) 의존성, SqliteStorage 팩토리, 5종 SQLite 저장소 구현체, 스키마 마이그레이션, 통합 테스트 8종 |
| 2026-02-26T22:30 | 코어 엔진 v0.1.0 전체 구현: 모델 5종, 저장소 트레이트 5종, 이벤트 시스템, 커맨드 15종, 쿼리 10종, 비즈니스 룰 6종, D2F2Core 진입점, 인메모리 저장소, 통합 테스트 8종 |
| 2026-02-26T18:54 | 기술 스택 결정: Rust, Windows 우선, C ABI FFI |
| 2026-02-26T18:30 | API 명세 v0.1.0 초안 작성 (데이터 모델 4+1, 커맨드 12, 쿼리 10, 이벤트 5, 저장소 5) |
| 2026-02-26T18:10 | 프로젝트 방향 결정: d2f2-flutter에서 코어 분리, 언어 무관 헤드리스 엔진으로 설계 |
