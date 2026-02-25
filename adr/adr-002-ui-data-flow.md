# ADR-002: UI는 Drift 스트림, 플러그인은 EventBus

- **상태**: 확정
- **일자**: 2026-02-25

## 맥락

Handler가 DB를 수정한 후 UI와 플러그인에 변경을 알리는 방식을 결정해야 했습니다.

## 고려한 대안

| 대안 | 설명 |
|------|------|
| **A. 전부 EventBus** | UI도 EventBus 구독 → 이벤트 수신 시 DB 재조회 |
| **B. 전부 Drift 스트림** | UI도 플러그인도 Drift watch로 구독 |
| **C. 분리** | UI는 Drift 스트림, 플러그인/HUD는 EventBus |

## 결정

**C. 분리** 채택.

## 이유

- 메인 UI는 같은 프로세스에서 DB에 직접 접근 가능 — Drift 스트림이 가장 단순하고 효율적
- 플러그인은 DB 직접 접근이 보안상 불가 — EventBus가 유일한 경로
- HUD는 별도 프로세스 — DB 접근 자체가 불가, EventBus → IPC가 필수
- EventBus는 Phase 5(플러그인)에서 구현 — Phase 1~4에서는 불필요하므로 조기 구현 방지
- UI가 EventBus를 구독하지 않으므로 이벤트 스키마 변경이 UI에 영향 없음
