# d2f2-core API 명세

> 원본: [`d2f2_core/API.md`](../d2f2_core/API.md)
>
> 이 문서는 위키에서의 탐색 편의를 위한 참조 문서입니다.
> 변경 시 원본(`d2f2_core/API.md`)을 수정하세요.

---

## 요약

- **버전**: 0.1.0 (draft)
- **범위**: CRUD + 비즈니스 룰 (동기화/알림/UI 제외)

### 데이터 모델 (4종 + Settings)

Game, Schedule, CompletionRecord, Preset, Settings

### 비즈니스 룰 (6종)

사이클 키 계산, 완료 판정, 기간형 자동 갱신, 프리셋 적용, 완료율, 캐스케이드 삭제

### 커맨드 (12종)

AddGame, UpdateGame, DeleteGame, ToggleGameActive, ReorderGame,
AddSchedule, UpdateSchedule, DeleteSchedule, ReorderSchedule,
CompleteSchedule, UncompleteSchedule, CompleteAllGameSchedules,
ApplyPreset, SaveUserPreset, UpdateSettings

### 쿼리 (10종)

GetGames, GetGame, GetSchedules, GetSchedule, GetCompletionRecords,
GetDashboard, GetPresets, GetSettings, CalculateCycleKey, GetCompletionRate

### 도메인 이벤트 (5종)

schedule.completed, schedule.uncompleted, game.activated, game.deactivated, settings.changed

### 저장소 인터페이스 (5종)

GameRepository, ScheduleRepository, CompletionRecordRepository, PresetRepository, SettingsRepository

### 코어 진입점

`D2F2Core.init(config)` → `execute(command)` / `query(query)` / `subscribe(event)` → `dispose()`
