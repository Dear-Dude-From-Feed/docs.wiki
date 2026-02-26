# 플러그인 시스템

## 패키지 구조

```
packages/
├── d2f2_plugin_api/          # 공유 계약 (플러그인 ↔ 코어 인터페이스)
│   └── lib/src/
│       ├── plugin_manifest.dart      # 매니페스트 DTO
│       ├── domain_plugin.dart        # DomainPlugin 인터페이스
│       ├── plugin_event.dart         # PluginEvent DTO (sealed DomainEvent 대체)
│       ├── plugin_event_stream.dart  # PluginEventStream 추상 인터페이스
│       └── hud_settings.dart         # HudSettings DTO (freezed AppSettings 대체)
│
├── d2f2_hud_plugin/          # HUD 오버레이 플러그인 (독립 패키지)
│   └── lib/src/
│       ├── hud_plugin.dart           # HudPlugin (DomainPlugin 구현)
│       └── hud_window.dart           # HUD 서브윈도우 UI
│
d2f2core/
└── lib/application/adapters/
    ├── event_bus_plugin_adapter.dart  # EventBus → PluginEventStream 어댑터
    └── settings_adapter.dart         # AppSettings → HudSettings 변환
```

### 의존성 방향

```
d2f2_hud_plugin → d2f2_plugin_api ← d2f2core
```

- 플러그인은 **오직 `d2f2_plugin_api`만** 의존 (d2f2core 내부 import 금지)
- 코어는 어댑터 레이어를 통해 내부 타입을 Plugin API DTO로 변환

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
  "capabilities": ["hud"],
  "minPluginApiVersion": "1.0.0"
}
```

- `permissions`: 데이터 읽기, 이벤트 구독, UI 등 기능 권한
- `commands`: 플러그인이 dispatch할 수 있는 Command 목록 (없으면 dispatch 불가)
- `capabilities`: 플러그인이 제공하는 기능 태그 (코어가 플러그인 탐색 시 사용)

## Plugin API 계약

### PluginEvent

플러그인이 코어의 sealed `DomainEvent`를 import하지 않고 이벤트를 수신하기 위한 DTO.

```dart
class PluginEvent {
  final String id;              // 점 표기 (예: 'schedule.completed')
  final Map<String, dynamic> payload;
  final DateTime timestamp;
}
```

### PluginEventStream

플러그인이 코어의 `EventBus`를 import하지 않고 이벤트를 구독하기 위한 추상 인터페이스.

```dart
abstract class PluginEventStream {
  Stream<PluginEvent> get events;
  Stream<PluginEvent> on(String eventId);
}
```

코어는 `EventBusPluginAdapter`로 이 인터페이스를 구현하여 플러그인에 주입.

### HudSettings

플러그인이 freezed `AppSettings`를 import하지 않기 위한 설정 DTO.

```dart
class HudSettings {
  final String hudPosition;
  final double hudFontSize;
  final double hudOpacity;
  final int hudMaxItems;
}
```

코어는 `toHudSettings(AppSettings)` 어댑터 함수로 변환.

## 어댑터 레이어

코어 내부 타입과 Plugin API DTO 사이의 변환을 담당.

| 어댑터 | 변환 | 위치 |
|--------|------|------|
| `EventBusPluginAdapter` | `Stream<DomainEvent>` → `Stream<PluginEvent>` | `application/adapters/` |
| `toHudSettings()` | `AppSettings` → `HudSettings` | `application/adapters/` |

`EventBusPluginAdapter`는 Dart switch expression으로 sealed DomainEvent의 모든 서브클래스를 변환하며, sealed 완전성을 컴파일 타임에 보장.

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
| `schedule.approachingDeadline` | `ScheduleApproachingDeadlineEvent` | `{ scheduleId, minutesRemaining }` |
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

## PluginHost 생명주기

```
install → activate ↔ deactivate → uninstall
```

### 상태 모델

| 상태 | 설명 |
|------|------|
| `installed` | 플러그인 등록됨, 아직 활성화 안 됨 |
| `active` | `activate()` 호출됨, 이벤트 구독 중 |
| `inactive` | 비활성화됨, 플러그인 데이터 유지 |

### PluginHost API

| 메서드 | 설명 |
|--------|------|
| `install(DomainPlugin)` | 플러그인 인스턴스 등록 |
| `activate(id)` | `DomainPlugin.activate()` 호출 → active 상태 |
| `deactivate(id)` | inactive 상태 전환 |
| `uninstall(id)` | `dispose()` 호출 + 제거 |
| `getPlugin<T>(id)` | 타입 캐스팅된 플러그인 인스턴스 반환 |
| `disposeAll()` | 모든 플러그인 dispose + 레지스트리 초기화 |

- **설치**: 매니페스트 검증 → 권한 고지 → 사용자 확인
- **비활성화**: 플러그인 데이터 유지, UI/기여 항목 제거
- **삭제**: 플러그인 전용 저장소 함께 삭제 (코어 데이터 영향 없음)
- 데이터형 플러그인으로 생성한 게임/스케줄은 플러그인 삭제 후에도 유지
