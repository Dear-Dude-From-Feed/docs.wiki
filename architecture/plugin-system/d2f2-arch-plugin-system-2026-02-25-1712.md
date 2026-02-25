# 플러그인 시스템

## 플러그인 타입

| 타입 | 설명 |
|------|------|
| `feature` | 독립 UI + 로직 + 격리 저장소를 가지는 기능 모듈 |
| `data` | 데이터 패키지만 포함 (프리셋 팩 등) |

## 매니페스트 스키마

```json
{
  "id": "com.example.plugin",
  "name": "플러그인 이름",
  "version": "1.0.0",
  "author": "작성자",
  "type": "feature",
  "permissions": ["data.read", "events.subscribe", "storage"],
  "commands": ["CompleteSchedule", "UncompleteSchedule"],
  "extensionPoints": ["ui.game_detail_tab"],
  "minPluginApiVersion": "1.0.0"
}
```

- `permissions`: 데이터 읽기, 이벤트 구독, UI 등 기능 권한
- `commands`: 플러그인이 dispatch할 수 있는 Command 목록 (없으면 dispatch 불가)

## 권한 모델

| 권한 | 접근 범위 |
|------|---------|
| `data.read` | 게임/스케줄/완료이력 읽기 |
| `settings.read` | 앱 설정 읽기 |
| `events.subscribe` | 도메인 이벤트 구독 |
| `ui.overlay` | 오버레이 창 등록 |
| `ui.tray_menu` | 트레이 메뉴 항목 기여 |
| `ui.menubar` | 메뉴바 아이템 (macOS) |
| `ui.game_detail_tab` | 게임 상세 탭 추가 |
| `ui.dashboard_widget` | 대시보드 위젯 추가 |
| `storage` | 플러그인 전용 격리 저장소 |
| `notifications.send` | 알림 발송 |
| `network` | 외부 HTTP 요청 |

## 도메인 이벤트

코어가 발행하는 이벤트. `events.subscribe` 권한으로 구독.

- **Dart 클래스**: `ScheduleCompletedEvent` 등 sealed class (내부 구현)
- **이벤트 ID**: `schedule.completed` 등 점 표기 (Plugin API에서 구독 필터로 사용)

| 이벤트 ID | Dart 클래스 | 페이로드 |
|-----------|------------|---------|
| `schedule.completed` | `ScheduleCompletedEvent` | `{ scheduleId, cycleKey, completedAt }` |
| `schedule.uncompleted` | `ScheduleUncompletedEvent` | `{ scheduleId, cycleKey }` |
| `schedule.reset` | `ScheduleResetEvent` | `{ scheduleId, newCycleKey }` |
| `schedule.approaching_deadline` | `ScheduleApproachingDeadlineEvent` | `{ scheduleId, minutesRemaining }` |
| `period.started` | `PeriodStartedEvent` | `{ scheduleId, periodId }` |
| `period.ended` | `PeriodEndedEvent` | `{ scheduleId, periodId }` |
| `game.activated` | `GameActivatedEvent` | `{ gameId }` |
| `game.deactivated` | `GameDeactivatedEvent` | `{ gameId }` |
| `settings.changed` | `SettingsChangedEvent` | `{ key, value }` |

## Command 목록

플랫폼 무관하게 정의된 사용자 의도의 전체 목록입니다. 화면 전환과 데이터 변경을 구분하지 않습니다.

| Command | 주요 페이로드 | Handler 동작 | DomainEvent |
|---------|-------------|-------------|-------------|
| `ShowAddGameCommand` | — | 게임 추가 화면 표시 | — |
| `ShowEditGameCommand` | gameId | 게임 수정 화면 표시 | — |
| `ShowAddScheduleCommand` | gameId | 스케줄 추가 화면 표시 | — |
| `ShowEditScheduleCommand` | scheduleId | 스케줄 수정 화면 표시 | — |
| `ShowSettingsCommand` | — | 설정 화면 표시 | — |
| `ShowPresetPickerCommand` | gameId? | 프리셋 선택 다이얼로그 표시 | — |
| `AddGameCommand` | name, timezone, resetHour, resetMinute, colorTag | DB 저장 | — |
| `UpdateGameCommand` | id, ...변경 필드 | DB 수정 | `game.activated` / `game.deactivated` (활성화 변경 시) |
| `DeleteGameCommand` | id | DB 삭제 | — |
| `ToggleGameActiveCommand` | id | 활성/비활성 토글 | `game.activated` / `game.deactivated` |
| `ReorderGameCommand` | id, newIndex | 순서 변경 | — |
| `AddScheduleCommand` | gameId, name, cycleType, ...설정 | DB 저장 | `period.started` (period 타입인 경우) |
| `UpdateScheduleCommand` | id, ...변경 필드 | DB 수정 | — |
| `DeleteScheduleCommand` | id | DB 삭제 | — |
| `ReorderScheduleCommand` | id, newIndex | 순서 변경 | — |
| `CompleteScheduleCommand` | scheduleId, cycleKey | 완료 기록 생성 | `schedule.completed` |
| `CompleteAllGameSchedulesCommand` | gameId | 해당 게임 미완료 스케줄 일괄 완료 | `schedule.completed` × N |
| `UncompleteScheduleCommand` | scheduleId, cycleKey | 완료 기록 삭제 | `schedule.uncompleted` |
| `ApplyPresetCommand` | presetId | 프리셋 적용 → Game+Schedule 생성 | — |
| `SaveUserPresetCommand` | name, gameId | 현재 구성을 프리셋으로 저장 | — |
| `UpdateSettingsCommand` | key, value | 설정 변경 | `settings.changed` |
| `BackupDataCommand` | filePath | JSON 파일 내보내기 | — |
| `RestoreDataCommand` | filePath | JSON 파일 가져오기 | — |
| `InstallPluginCommand` | source (filePath / url) | 매니페스트 검증 → 권한 고지 → 설치 | — |
| `UninstallPluginCommand` | pluginId | 플러그인 삭제 + 전용 저장소 삭제 | — |
| `TogglePluginCommand` | pluginId | 활성/비활성 토글 | — |

## 확장 포인트

| ID | 설명 |
|----|------|
| `ui.overlay` | 오버레이 창 |
| `ui.tray_menu` | 트레이 메뉴 항목 |
| `ui.menubar` | 메뉴바 아이템 (macOS) |
| `ui.game_detail_tab` | 게임 상세 탭 |
| `ui.dashboard_widget` | 대시보드 위젯 |

## 플러그인 라이프사이클

```
설치 → 활성화 ↔ 비활성화 → 삭제
```

- **설치**: 매니페스트 검증 → 권한 고지 → 사용자 확인
- **비활성화**: 플러그인 데이터 유지, UI/기여 항목 제거
- **삭제**: 플러그인 전용 저장소 함께 삭제 (코어 데이터 영향 없음)
- 데이터형 플러그인으로 생성한 게임/스케줄은 플러그인 삭제 후에도 유지
