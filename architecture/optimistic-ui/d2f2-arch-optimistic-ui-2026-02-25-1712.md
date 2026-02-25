# Optimistic UI

빈번한 토글(완료 체크 등)은 DB 응답 전에 UI가 즉시 반응합니다.

```
1. View: 즉시 로컬 상태 반전 (낙관적)
2. dispatcher.dispatch(CompleteScheduleCommand)
3a. 성공: Drift 스트림이 확정 상태 반영 → 이미 맞는 상태
3b. 실패: CommandResult.error 수신 → 로컬 상태 롤백 → 에러 표시
```
