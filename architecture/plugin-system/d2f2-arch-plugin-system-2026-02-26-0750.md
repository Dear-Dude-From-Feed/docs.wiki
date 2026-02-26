# 플러그인 시스템

> 버전: 2026-02-26T07:50:23
> 이전 버전: [2026-02-26-0713](d2f2-arch-plugin-system-2026-02-26-0713)

## 패키지 구조

```
packages/
├── d2f2_domain/               # 공유 도메인 레이어 (순수 Dart)
│   └── lib/src/
│       ├── entities/          # Game, Schedule, CompletionRecord, AppSettings, Preset
│       ├── enums/             # CycleType, PresetSource
│       ├── repositories/      # 5개 추상 Repository 인터페이스
│       ├── value_objects/     # CycleKey
│       └── events/            # DomainEvent (sealed)
│
├── d2f2_plugin_api/           # 공유 계약 (플러그인 ↔ 코어 인터페이스)
│   └── lib/src/
│       ├── plugin_manifest.dart      # 매니페스트 DTO
│       ├── domain_plugin.dart        # DomainPlugin 인터페이스
│       ├── plugin_context.dart       # PluginContext 추상 인터페이스 (NEW)
│       ├── plugin_data_access.dart   # PluginDataAccess 추상 인터페이스 (NEW)
│       ├── plugin_notification_service.dart  # PluginNotificationService (NEW)
│       ├── plugin_event.dart         # PluginEvent DTO
│       ├── plugin_event_stream.dart  # PluginEventStream 추상 인터페이스
│       └── hud_settings.dart         # HudSettings DTO
│
├── d2f2_hud_plugin/           # HUD 오버레이 플러그인
├── d2f2_notification_plugin/  # 알림 스케줄링 플러그인 (NEW)
├── d2f2_export_plugin/        # CSV/JSON 내보내기 플러그인 (NEW)
└── d2f2_statistics_plugin/    # 완료율/트렌드 통계 플러그인 (NEW)

d2f2core/
└── lib/application/
    ├── plugin_host.dart               # PluginHost (중앙 레지스트리)
    ├── providers/plugin_providers.dart # PluginRegistrar 콜백 패턴
    └── adapters/
        ├── event_bus_plugin_adapter.dart       # EventBus → PluginEventStream
        ├── settings_adapter.dart              # AppSettings → HudSettings
        ├── plugin_context_adapter.dart        # PluginContext 구현 (NEW)
        ├── plugin_data_access_adapter.dart    # PluginDataAccess 구현 (NEW)
        └── plugin_notification_adapter.dart   # PluginNotificationService 구현 (NEW)
```

## 의존성 방향

```
d2f2_notification_plugin ─┐
d2f2_export_plugin ───────┤→ d2f2_plugin_api → d2f2_domain
d2f2_statistics_plugin ───┤                        ↑
d2f2_hud_plugin ──────────┘                   d2f2core
```

- 모든 플러그인은 **오직 `d2f2_plugin_api`와 `d2f2_domain`만** 의존 (d2f2core 내부 import 금지)
- 코어는 `d2f2_domain` + `d2f2_plugin_api`만 의존 (플러그인 패키지 의존 없음)
- 코어는 어댑터 레이어를 통해 내부 타입을 Plugin API DTO로 변환

## 제로-플러그인 모드

코어는 플러그인 패키지를 `pubspec.yaml`에서 주석 처리하여 **플러그인 0개로 빌드·실행** 가능합니다.

### PluginRegistrar 패턴

```dart
// plugin_providers.dart
typedef PluginRegistrar = void Function(PluginHost host);
PluginRegistrar? registerPlugins;  // main() 이전에 설정

// main.dart
void main(List<String> args) async {
  // registerPlugins = (host) {
  //   host.install(NotificationPlugin());
  //   host.install(ExportPlugin());
  // };
  ...
}
```

- `registerPlugins`가 null이면 플러그인 없이 실행
- UI는 `PluginHost.hasCapability()` / `getPlugin()`으로 플러그인 존재 여부를 확인
- 플러그인 미설치 시 graceful degradation (내보내기/통계 화면에 "플러그인 미설치" 안내)

### Dynamic Dispatch

코어가 플러그인 패키지를 import하지 않으므로, 플러그인 메서드 호출은 `(plugin as dynamic).method()` 패턴을 사용합니다. 이는 컴파일 타임 의존성을 제거하면서 런타임에 플러그인 기능을 호출할 수 있게 합니다.

### PluginInitializer 초기화 시퀀스

```
PluginInitializer.initState()
  └→ _initPlugins()
       ├→ registerPlugins?.call(host)    // 외부 등록 콜백 (null이면 skip)
       ├→ host.activateAll(context:)     // 등록된 플러그인 일괄 활성화
       ├→ windowService.setupListener()  // 데스크톱 전용
       └→ _initTray()                    // 코어 메뉴만 (대시보드, 설정, 종료)
            └→ trayService.initialize(onShowDashboard, onShowSettings, onQuit)
```

트레이 초기화는 코어 콜백만 전달합니다. 플러그인별 트레이 항목은 각 플러그인이 activate 후 `trayService.updatePluginMenuItems()`를 호출하여 추가합니다.

## Plugin API 계약

### PluginContext (NEW)

플러그인이 코어 리소스에 접근하기 위한 통합 인터페이스.

```dart
abstract class PluginContext {
  PluginDataAccess get dataAccess;
  PluginEventStream get eventStream;
  PluginNotificationService get notificationService;
  void publishEvent(DomainEvent event);
}
```

### PluginDataAccess (NEW)

플러그인이 코어 데이터를 읽기 위한 인터페이스.

```dart
abstract class PluginDataAccess {
  Future<List<Game>> getAllGames();
  Future<List<Schedule>> getAllSchedules();
  Future<List<CompletionRecord>> getCompletionRecords({...});
  Future<AppSettings> getSettings();
}
```

### PluginNotificationService (NEW)

플러그인이 알림을 스케줄링하기 위한 인터페이스.

```dart
abstract class PluginNotificationService {
  Future<void> schedule({...});
  Future<void> cancel(int id);
  Future<void> cancelAll();
}
```

### DomainPlugin.activate 시그니처

```dart
// 변경 전: Future<void> activate();
// 변경 후:
Future<void> activate({PluginContext? context});
```

플러그인은 activate 시 전달받은 PluginContext를 통해 데이터, 이벤트, 알림 서비스에 접근합니다.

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

```dart
abstract class PluginEventStream {
  Stream<PluginEvent> get events;
  Stream<PluginEvent> on(String eventId);
}
```

### HudSettings

```dart
class HudSettings {
  final String hudPosition;
  final double hudFontSize;
  final double hudOpacity;
  final int hudMaxItems;
}
```

## 트레이 메뉴 확장 (TrayMenuItem)

트레이 서비스는 플러그인이 메뉴 항목을 동적으로 기여할 수 있도록 `TrayMenuItem` 모델을 사용합니다.

### TrayMenuItem

```dart
class TrayMenuItem {
  final String key;       // 고유 식별자 (예: 'hud_toggle')
  final String label;     // 표시 텍스트
  final void Function() onTap;
}
```

### 코어 기본 메뉴 구조

```
┌─────────────────┐
│ 대시보드         │  ← 코어 고정
│ 설정             │  ← 코어 고정
├─────────────────┤
│ (플러그인 항목)  │  ← 런타임 동적 삽입
├─────────────────┤
│ 종료             │  ← 코어 고정
└─────────────────┘
```

### 플러그인 메뉴 등록 흐름

1. 플러그인이 `activate()` 시 `TrayMenuItem` 리스트를 생성
2. `TrayService.updatePluginMenuItems()` 호출로 메뉴에 반영
3. 플러그인 `deactivate()` 시 빈 리스트로 갱신하여 항목 제거

제로-플러그인 모드에서는 플러그인 항목 영역이 비어있어 코어 메뉴(대시보드, 설정, 종료)만 표시됩니다.

## 플러그인 타입

| 타입 | 설명 |
|------|------|
| `feature` | 독립 UI + 로직 + 격리 저장소를 가지는 기능 모듈 |
| `data` | 데이터 패키지만 포함 (프리셋 팩 등) |

## 어댑터 레이어

코어 내부 타입과 Plugin API DTO 사이의 변환을 담당.

| 어댑터 | 변환 | 위치 |
|--------|------|------|
| `EventBusPluginAdapter` | `Stream<DomainEvent>` → `Stream<PluginEvent>` | `application/adapters/` |
| `PluginContextAdapter` | 코어 서비스 → `PluginContext` | `application/adapters/` |
| `PluginDataAccessAdapter` | Repositories → `PluginDataAccess` | `application/adapters/` |
| `PluginNotificationAdapter` | NotificationService → `PluginNotificationService` | `application/adapters/` |
| `toHudSettings()` | `AppSettings` → `HudSettings` | `application/adapters/` |

## 번들 플러그인 4종

| 플러그인 | 패키지 | ID | capabilities |
|----------|--------|----|-------------|
| HUD 오버레이 | `d2f2_hud_plugin` | `com.d2f2.hud` | `hud` |
| 알림 스케줄러 | `d2f2_notification_plugin` | `com.d2f2.notification` | `notification` |
| 데이터 내보내기 | `d2f2_export_plugin` | `com.d2f2.export` | `export` |
| 통계 | `d2f2_statistics_plugin` | `com.d2f2.statistics` | `statistics` |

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
| `activate(id, {context})` | `DomainPlugin.activate(context:)` 호출 → active 상태 |
| `activateAll({context})` | 등록된 모든 플러그인 일괄 활성화 |
| `deactivate(id)` | inactive 상태 전환 |
| `uninstall(id)` | `dispose()` 호출 + 제거 |
| `getPlugin<T>(id)` | 타입 캐스팅된 플러그인 인스턴스 반환 |
| `hasCapability(cap)` | 활성 플러그인 중 해당 capability 보유 여부 |
| `disposeAll()` | 모든 플러그인 dispose + 레지스트리 초기화 |

## 권한 모델

| 권한 | 접근 범위 |
|------|---------|
| `data.read` | 게임/스케줄/완료이력 읽기 |
| `settings.read` | 앱 설정 읽기 |
| `events.subscribe` | 도메인 이벤트 구독 |
| `events.publish` | 도메인 이벤트 발행 |
| `notifications.send` | 알림 발송 |
| `ui.overlay` | 오버레이 창 등록 |
| `ui.tray_menu` | 트레이 메뉴 항목 기여 |
| `ui.game_detail_tab` | 게임 상세 탭 추가 |
| `ui.dashboard_widget` | 대시보드 위젯 추가 |
| `storage` | 플러그인 전용 격리 저장소 |
| `network` | 외부 HTTP 요청 |

## 도메인 이벤트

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
