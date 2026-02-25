# ADR-007: CompletionRecord 클라우드 동기화 제외

- **상태**: 확정
- **일자**: 2026-02-25

## 맥락

클라우드 동기화 대상에 CompletionRecord(완료 이력)를 포함할지 결정해야 했습니다.

## 고려한 대안

| 대안 | 설명 |
|------|------|
| **A. 동기화 포함** | Game, Schedule, CompletionRecord, AppSettings 모두 동기화 |
| **B. 동기화 제외** | Game, Schedule, AppSettings만 동기화, CompletionRecord 제외 |

## 결정

**B. 동기화 제외** 채택.

## 이유

- CompletionRecord는 기기별 로컬 활동 기록 — 기기 간 "완료 여부"를 공유할 필요성이 낮음
- 동기화 시 충돌 처리가 복잡해짐 (같은 숙제를 A 기기에서는 완료, B 기기에서는 미완료)
- 데이터량이 가장 많은 테이블 — 동기화 트래픽과 충돌 빈도 증가
- 백업/복원으로 기기 이전 시에는 CompletionRecord 포함 — 필요 시 수동으로 이전 가능
