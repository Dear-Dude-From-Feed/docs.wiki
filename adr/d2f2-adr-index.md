# ADR (Architecture Decision Records)

> 아키텍처 결정의 맥락과 선택 이유를 기록합니다.
> 각 ADR은 한번 작성되면 수정하지 않습니다. 결정이 변경되면 새 ADR을 작성하고 이전 ADR을 대체(superseded)로 표시합니다.

---

## ADR 목록

| ID | 제목 | 상태 | 일자 |
|----|------|------|------|
| [ADR-001](adr-001-cascade-delete) | Game 삭제 시 CASCADE DELETE | 확정 | 2026-02-25 |
| [ADR-002](adr-002-ui-data-flow) | UI는 Drift 스트림, 플러그인은 EventBus | 확정 | 2026-02-25 |
| [ADR-003](adr-003-sequential-dispatcher) | Dispatcher 순차 처리 (큐 방식) | 확정 | 2026-02-25 |
| [ADR-004](adr-004-app-error-sealed) | AppError sealed class (4 variants) | 확정 | 2026-02-25 |
| [ADR-005](adr-005-hud-read-only) | HUD 읽기 전용 (Command dispatch 없음) | 확정 | 2026-02-25 |
| [ADR-006](adr-006-one-shot-period-display) | 일회성 기간형 완료 후 대시보드 유지 | 확정 | 2026-02-25 |
| [ADR-007](adr-007-completion-no-sync) | CompletionRecord 클라우드 동기화 제외 | 확정 | 2026-02-25 |
