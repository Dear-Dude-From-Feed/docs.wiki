# d2f2 아키텍처

> 요구사항 명세([d2f2-requirements](d2f2-requirements))의 기술 구현 방향을 정의합니다.
> 코딩 컨벤션은 [개발 가이드라인](d2f2-development-guidelines)을 참조하세요.

> **세분화된 아키텍처**: 영역별 최신 버전은 [architecture/index](d2f2-arch-index)를 참조하세요.
> 이 파일은 전체 아키텍처의 통합 스냅샷입니다. 영역별 변경 이력은 `architecture/` 하위 폴더에서 관리됩니다.

---

## 기술 스택

| 역할 | 기술 | 선정 이유 |
|------|------|---------|
| UI 프레임워크 | Flutter | macOS, Windows, Web 단일 코드베이스 |
| 상태 관리 | Riverpod 2.x | 정밀한 리빌드 제어, BuildContext 독립 |
| 로컬 DB | Drift (SQLite) | 반응형 스트림, Web 포함 멀티플랫폼 |
| 클라우드 | Supabase | lazy init — sync 활성화 시에만 SDK 로드 |
| 멀티윈도우 | desktop_multi_window | HUD 플러그인 별도 Flutter 엔진 프로세스 |
| 라우팅 | go_router | Web URL 지원, 딥링크, 중첩 라우팅 |
| 국제화 | flutter_localizations + intl | ARB 기반 한/영 지원 |

---

## 레이어 구조 (Clean Architecture)

### 모노레포 패키지 구조

```
02.d2f2/
├── d2f2core/                  # Flutter 앱 (코어)
├── d2f2wiki/                  # 프로젝트 위키
└── packages/
    ├── d2f2_domain/           # 공유 도메인 레이어 (순수 Dart)
    ├── d2f2_plugin_api/       # 플러그인 API 계약
    ├── d2f2_hud_plugin/       # HUD 오버레이 플러그인
    ├── d2f2_notification_plugin/  # 알림 플러그인
    ├── d2f2_export_plugin/    # 내보내기 플러그인
    └── d2f2_statistics_plugin/  # 통계 플러그인
```

### d2f2core 내부 레이어

```
presentation/    ← Screen / View / Widget + 화면 전환 Handler (비즈니스 로직 없음)
application/     ← Command(sealed), Dispatcher, Handler(abstract), 데이터 Handler, EventBus, Provider, Adapters
domain/          ← (d2f2_domain 패키지로 추출됨) → re-export only
infrastructure/  ← Repository Impl, DB, IPC, Platform Services (Tray, Window)
```

**의존성 방향**: `presentation → application → domain ← infrastructure`

### d2f2_domain 패키지

도메인 레이어는 `packages/d2f2_domain/`으로 추출되어 순수 Dart 패키지로 독립. entities(Game, Schedule, CompletionRecord, AppSettings, Preset), enums(CycleType, PresetSource), repositories(5개 추상 인터페이스), value_objects(CycleKey), events(DomainEvent sealed class)를 포함합니다. 코어와 모든 플러그인이 이 패키지를 공유 의존합니다.

### 패키지 의존성 그래프

```
d2f2core ──→ d2f2_plugin_api ──→ d2f2_domain
                  ↑
         d2f2_hud_plugin
         d2f2_notification_plugin
         d2f2_export_plugin
         d2f2_statistics_plugin
```

코어는 플러그인 패키지에 직접 의존하지 않습니다 (제로-플러그인 빌드 가능).

### 레이어 규칙

- `domain` 레이어(d2f2_domain)는 순수 Dart만 사용 (Flutter 패키지 import 금지)
- `infrastructure`는 `domain` 인터페이스를 구현하며 `presentation`을 참조하지 않음
- `ResetTimerService`(infrastructure)는 `EventBus`(application)에 직접 의존하지 않음 — `domain`에 정의된 `DomainEventPublisher` 인터페이스에 의존
- `Handler`(abstract)는 `application`에 정의, 구현체는 성격에 따라 배치:
  - 데이터 Handler → `application` (Repository 등 domain 인터페이스 의존)
  - 화면 전환 Handler → `presentation` (go_router 등 Flutter 의존)
  - 조립은 `main.dart`(composition root)에서 Dispatcher에 등록
- 코어는 어댑터 레이어(`application/adapters/`)를 통해 내부 타입을 Plugin API DTO로 변환

---

## 데이터 모델

### 삭제 정책

Game 삭제 시 소속 Schedule, CompletionRecord는 DB CASCADE DELETE로 자동 삭제됩니다.
Schedule 삭제 시 소속 CompletionRecord도 CASCADE DELETE로 자동 삭제됩니다.
Handler에서 개별 삭제 로직을 구현하지 않습니다.

### Game

| 필드 | 타입 | 설명 |
|------|------|------|
| id | String (UUID) | 고유 식별자 |
| name | String | 표시명 |
| defaultResetHour | int | 기본 리셋 시 (0–23) |
| defaultResetMinute | int | 기본 리셋 분 (0–59) |
| timezone | String | 게임 서버 타임존 (IANA. 예: "Asia/Seoul") |
| isActive | bool | 비활성화 시 대시보드/HUD에서 숨김 |
| colorTag | int | ARGB 색상값 |
| sortIndex | int | 관리 화면 정렬 순서 |
| createdAt | DateTime | 생성 시각 (UTC) |

### Schedule

| 필드 | 타입 | 설명 |
|------|------|------|
| id | String (UUID) | 고유 식별자 |
| gameId | String | 소속 Game.id |
| name | String | 항목명 |
| memo | String? | 메모 (nullable) |
| cycleType | CycleType | daily / weekly / monthly / period |
| resetHour | int? | 리셋 시 (null이면 Game.defaultResetHour 상속) |
| resetMinute | int? | 리셋 분 (null이면 Game.defaultResetMinute 상속) |
| resetWeekday | int? | weekly 전용 (1=월 ~ 7=일) |
| resetDay | int? | monthly 전용 (1–31) |
| periodStart | DateTime? | period 전용 |
| periodEnd | DateTime? | period 전용 |
| durationDays | int? | period 자동갱신 주기 (null이면 일회성) |
| estimatedMinutes | int? | 예상 소요시간 (분) |
| showInHud | bool | HUD 표시 여부 |
| notificationEnabled | bool | 개별 알림 on/off |
| currentPeriodKey | String? | period 전용 — 현재 진행 중인 기간의 cycleKey (UUID). 기간 시작 시 생성, 종료 시 null |
| sortIndex | int | 게임 내 정렬 순서 |
| createdAt | DateTime | 생성 시각 (UTC) |

### CompletionRecord

| 필드 | 타입 | 설명 |
|------|------|------|
| id | String (UUID) | 고유 식별자 |
| scheduleId | String | 소속 Schedule.id |
| cycleKey | String | 사이클 식별자 (형식은 아래 참조) |
| completedAt | DateTime | 완료 시각 (UTC) |

**cycleKey 형식**

| CycleType | 형식 | 예시 |
|-----------|------|------|
| daily | ISO 8601 날짜 | `"2026-02-25"` |
| weekly | ISO 8601 주차 | `"2026-W08"` |
| monthly | YYYY-MM | `"2026-02"` |
| period | periodId (UUID) | `"550e8400-..."` |

`isCompleted` = 현재 cycleKey를 가진 `CompletionRecord` 존재 여부로 도출 (저장 필드 없음).

> **클라우드 동기화 참고**: CompletionRecord는 동기화 대상에서 제외됩니다. 동기화 대상은 Game, Schedule, AppSettings만 해당합니다.

**period cycleKey UUID 생성 시점**

- 기간형 스케줄 추가 시: `currentPeriodKey = UUID()` 생성 → Schedule에 저장
- 기간 자동 갱신 시(`durationDays`): 이전 기간 종료 → `currentPeriodKey = UUID()` 새로 생성
- 일회성 기간(`durationDays = null`) 완료 후: `currentPeriodKey = null` (재초기화 없음)

### Preset

| 필드 | 타입 | 설명 |
|------|------|------|
| id | String (UUID) | 고유 식별자 |
| name | String | 프리셋명 |
| source | enum: builtin / plugin / user | 출처 |
| pluginId | String? | source=plugin인 경우 소속 플러그인 ID |
| gameTemplate | JSON | 게임 기본 설정 |
| scheduleTemplates | JSON | 스케줄 항목 목록 |
| createdAt | DateTime | 생성 시각 (UTC) |

**내장 프리셋(source=builtin) 처리 방식**

- `assets/presets/*.json`에서 런타임 로딩 — DB에 저장하지 않음
- 사용자가 내장 프리셋을 적용하면 Game + Schedule 행이 DB에 새로 생성됨
- `source=user` / `source=plugin`만 DB의 Preset 테이블에 저장됨

### AppSettings

단일 행으로 관리되는 앱 설정 모델. Drift 테이블로 저장됩니다.

| 필드 | 타입 | 기본값 | 설명 |
|------|------|-------|------|
| notificationEnabled | bool | true | 알림 전역 on/off |
| notificationLeadMinutes | int | 30 | 기본 리드타임 (분) |
| briefingEnabled | bool | true | 오늘의 브리핑 on/off |
| briefingTime | String | "09:00" | 브리핑 시각 (HH:MM) |
| hudFontSize | double | 14.0 | HUD 폰트 크기 |
| hudOpacity | double | 0.85 | HUD 투명도 (0.0–1.0) |
| hudPosition | String | "topRight" | HUD 위치 (topLeft/topRight/bottomLeft/bottomRight) |
| hudMaxItems | int | 5 | HUD 최대 표시 항목 수 |
| hudDeadlineDays | int | 1 | HUD 임박 기준일 |
| dashboardFontSize | double | 14.0 | 대시보드 폰트 크기 |
| launchAtStartup | bool | false | 시작 프로그램 등록 여부 |
| windowWidth | double | 900.0 | 창 기본 너비 |
| windowHeight | double | 600.0 | 창 기본 높이 |

---

## 플러그인 시스템

### 패키지 구조

```
packages/
├── d2f2_domain/               # 공유 도메인 (순수 Dart)
├── d2f2_plugin_api/           # 공유 계약 (DomainPlugin, PluginContext, PluginDataAccess, PluginNotificationService 등)
├── d2f2_hud_plugin/           # HUD 오버레이 플러그인
├── d2f2_notification_plugin/  # 알림 스케줄링 플러그인
├── d2f2_export_plugin/        # CSV/JSON 내보내기 플러그인
└── d2f2_statistics_plugin/    # 완료율/트렌드 통계 플러그인

d2f2core/lib/application/adapters/
├── event_bus_plugin_adapter.dart       # EventBus → PluginEventStream
├── settings_adapter.dart              # AppSettings → HudSettings
├── plugin_context_adapter.dart        # PluginContext 구현
├── plugin_data_access_adapter.dart    # PluginDataAccess 구현
└── plugin_notification_adapter.dart   # PluginNotificationService 구현
```

의존성: `플러그인 패키지 → d2f2_plugin_api → d2f2_domain ← d2f2core`
코어는 플러그인 패키지에 직접 의존하지 않음 (제로-플러그인 빌드 가능).

### 제로-플러그인 모드

코어는 `pubspec.yaml`에서 플러그인 의존성을 주석 처리하여 플러그인 0개로 빌드·실행 가능합니다. `PluginRegistrar` 콜백 패턴으로 main() 이전에 플러그인을 등록하며, 미등록 시 코어만 동작합니다. UI는 `PluginHost.hasCapability()`/`getPlugin()`으로 플러그인 유무를 확인하고, 미설치 시 graceful degradation합니다.

### 트레이 메뉴 확장

트레이 서비스는 `TrayMenuItem` 모델을 사용하여 플러그인이 메뉴 항목을 동적으로 기여할 수 있습니다. 코어는 대시보드/설정/종료 고정 메뉴만 초기화하고, 플러그인은 `activate()` 후 `trayService.updatePluginMenuItems()`로 항목을 추가합니다. 제로-플러그인 모드에서는 코어 메뉴만 표시됩니다.

### 번들 플러그인

| 플러그인 | 패키지 | ID | capabilities |
|----------|--------|----|-------------|
| HUD 오버레이 | `d2f2_hud_plugin` | `com.d2f2.hud` | `hud` |
| 알림 스케줄러 | `d2f2_notification_plugin` | `com.d2f2.notification` | `notification` |
| 데이터 내보내기 | `d2f2_export_plugin` | `com.d2f2.export` | `export` |
| 통계 | `d2f2_statistics_plugin` | `com.d2f2.statistics` | `statistics` |

### Plugin API 계약

플러그인은 `activate({PluginContext? context})`에서 PluginContext를 수신하여 데이터(PluginDataAccess), 이벤트(PluginEventStream), 알림(PluginNotificationService), 이벤트 발행(publishEvent)에 접근합니다.

### 플러그인 타입

| 타입 | 설명 |
|------|------|
| `feature` | 독립 UI + 로직 + 격리 저장소를 가지는 기능 모듈 |
| `data` | 데이터 패키지만 포함 (프리셋 팩 등) |

### 권한 모델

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

### 도메인 이벤트

코어가 발행하는 이벤트. `events.subscribe` 권한으로 구독.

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

### Command 목록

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

### 확장 포인트

| ID | 설명 |
|----|------|
| `ui.overlay` | 오버레이 창 |
| `ui.tray_menu` | 트레이 메뉴 항목 |
| `ui.menubar` | 메뉴바 아이템 (macOS) |
| `ui.game_detail_tab` | 게임 상세 탭 |
| `ui.dashboard_widget` | 대시보드 위젯 |

### PluginHost 라이프사이클

```
install → activate ↔ deactivate → uninstall
```

| 상태 | 설명 |
|------|------|
| `installed` | 등록됨, 미활성 |
| `active` | `activate()` 호출됨, 이벤트 구독 중 |
| `inactive` | 비활성화됨, 데이터 유지 |

API: `install(DomainPlugin)`, `activate(id, {context})`, `activateAll({context})`, `deactivate(id)`, `uninstall(id)`, `getPlugin<T>(id)`, `hasCapability(cap)`, `disposeAll()`

- **설치**: 매니페스트 검증 → 권한 고지 → 사용자 확인
- **비활성화**: 플러그인 데이터 유지, UI/기여 항목 제거
- **삭제**: 플러그인 전용 저장소 함께 삭제 (코어 데이터 영향 없음)
- 데이터형 플러그인으로 생성한 게임/스케줄은 플러그인 삭제 후에도 유지

---

## HUD 플러그인 아키텍처

> 상세: [architecture/hud](architecture/hud/d2f2-arch-hud-2026-02-26-1430)

HUD 플러그인은 `packages/d2f2_hud_plugin/`에 독립 패키지로 존재하며, `d2f2_plugin_api`만 의존합니다.

### 멀티윈도우 구조

```
Main Process (Core + Dashboard)        HUD Process (HUD Plugin)
──────────────────────────────         ─────────────────────────
Flutter Engine (~100–120MB)            Flutter Engine (~80–100MB)
Drift DB (SQLite)                      DB 없음 — IPC 전용
PluginEventStream (어댑터)   ──IPC──►  PluginEvent 수신
```

### 이벤트 흐름

```
코어 EventBus → EventBusPluginAdapter → PluginEventStream → HudPlugin → IPC → HudWindowApp
```

### IPC 데이터 흐름

HUD는 **읽기 전용**입니다. 코어 → HUD 단방향 데이터 푸시만 존재합니다.

1. **핸드셰이크**: 코어가 HUD 윈도우를 생성하고 초기 스냅샷(미완료 스케줄 목록) 전송
2. **이벤트 구독**: HudPlugin이 `PluginEventStream`을 통해 `schedule.completed`, `schedule.uncompleted` 이벤트 구독
3. **실시간 업데이트**: 이벤트 발생 시 `updateItems` IPC 메서드로 서브윈도우에 전달
4. **렌더링**: HUD는 수신한 데이터만으로 렌더링 (DB 직접 접근 없음, Command dispatch 없음)

클릭 패스스루(always-on-top + 마우스 이벤트 투과)가 핵심이므로, 사용자 조작은 받지 않습니다.
완료 체크 등 인터랙션은 메인 대시보드 또는 트레이 메뉴에서 수행합니다.

### macOS 오버레이

네이티브 MethodChannel(`d2f2/hud-overlay`)로 NSWindow 속성 설정: `.floating` level, 투명 배경, `ignoresMouseEvents`, `canJoinAllSpaces`.
풀스크린 게임에서는 동작하지 않음 (Windowed/Borderless만 지원).

### 메모리 전략

| 항목 | 목표 |
|------|------|
| 메인 프로세스 | ~100–120MB |
| HUD 프로세스 | ~80–100MB |
| 합계 | ~200–260MB |
| 비활성 플러그인 | 메모리 미점유 |

---

## Command 아키텍처

모든 사용자 인터랙션은 **Command**(플랫폼 무관 사용자 의도)로 표명됩니다.
화면 전환, 데이터 변경, 설정 변경 모두 동일한 Command입니다.

```
Control (플랫폼별 사용자 조작)  →  Command (플랫폼 무관 의도)  →  Handler (실행)
```

- **Control**: 플랫폼마다 다름 (Windows 트레이 메뉴, macOS 메뉴바, Web 버튼 등)
- **Command**: 모든 플랫폼에서 동일하게 정의된 사용자 의도
- **Handler**: Command별 1:1 매핑된 실행 로직

### 실행 흐름

```
Control (플랫폼별)
├── Windows: 버튼 클릭, 트레이 메뉴, 단축키
├── macOS: 버튼 클릭, 메뉴바 아이템
└── Web: 버튼 클릭, URL 진입
        │
        ▼
    Command (sealed class)
        │
        ▼
   Dispatcher
   (로깅 → 미들웨어 → Handler 라우팅)
        │
        ▼
   Handler (Command별 1:1)
   ├── ShowAddGameHandler       → go_router.push
   ├── AddGameHandler           → DB 저장
   ├── CompleteScheduleHandler  → DB 저장 → DomainEvent 발행
   └── UpdateSettingsHandler    → DB 저장 → DomainEvent 발행
                                       │
                                 DomainEvent
                                       │
                                 EventBus (플러그인/HUD 전용)
```

### 반응형 데이터 흐름

데이터 변경과 UI 갱신은 분리된 경로를 사용합니다.

```
Handler → DB 수정 ─┬→ Drift 스트림 → Provider → 메인 UI (대시보드 등)
                   └→ EventBus → 플러그인 (인프로세스) / HUD (IPC)
```

| 소비자 | 데이터 소스 | 이유 |
|--------|-----------|------|
| 메인 UI | Drift 스트림 | 같은 프로세스, DB 직접 접근 가능 |
| 플러그인 | EventBus | DB 직접 접근 불가, 이벤트 기반 반응 |
| HUD | EventBus → IPC | 별도 프로세스, DB 접근 불가 |

- 메인 UI는 EventBus를 구독하지 않음
- EventBus는 Phase 5(플러그인 시스템)에서 구현 — Phase 1~4에서는 불필요

### Dispatcher 미들웨어

Dispatcher가 Command를 받아 Handler에 위임하는 과정에서 미들웨어를 실행합니다.
Dispatcher는 **순차 처리** — 동시에 여러 Command가 dispatch되어도 큐에 쌓여 하나씩 실행됩니다.
Optimistic UI로 체감 지연은 없으며, DB 쓰기 순서가 보장됩니다.

1. 로깅 — Command dispatch 기록
2. 권한 검사 — 호출자가 플러그인이면 매니페스트 권한 확인
3. Handler 실행
4. DomainEvent 발행 (Handler가 반환한 경우)
5. 로깅 — 결과 기록

### CommandResult

```dart
sealed class CommandResult {
  const factory CommandResult.ok([List<DomainEvent> events]) = OkResult;
  const factory CommandResult.error(AppError error) = ErrorResult;
}

sealed class AppError {
  const factory AppError.notFound(String message) = NotFoundError;
  const factory AppError.validation(String message) = ValidationError;
  const factory AppError.conflict(String message) = ConflictError;
  const factory AppError.unknown(String message) = UnknownError;
}
```

- Handler는 `CommandResult`를 반환
- DomainEvent가 없는 Command (화면 전환 등)는 `CommandResult.ok()` 반환
- 단일 이벤트: `CommandResult.ok([ScheduleCompletedEvent(...)])`
- 복수 이벤트: `CommandResult.ok([GameDeactivatedEvent(...), ScheduleResetEvent(...), ...])`
- Dispatcher가 반환된 이벤트 목록을 순서대로 EventBus에 발행
- View는 결과 타입만 보고 스낵바/다이얼로그를 결정

### PluginContext — 플러그인의 Dispatcher 접근

플러그인은 Dispatcher에 직접 접근할 수 없고, `PluginContext`를 통해서만 Command를 dispatch합니다.
`PluginContext`는 매니페스트의 `commands` 필드에 선언된 Command만 통과시킵니다.

```
Plugin
  └─→ PluginContext.dispatch(CompleteScheduleCommand)
          ↓ [manifest.commands 포함 여부 검사]
      Dispatcher.dispatch(...)
```

- 매니페스트에 선언하지 않은 Command는 `PluginContext`에서 차단
- 설치 시 사용자에게 수행 가능한 동작 목록을 고지

### 규칙

- 모든 사용자 인터랙션은 반드시 Command를 통해 처리 (View에서 Handler 직접 호출 금지)
- 플러그인은 `PluginContext`를 통해서만 dispatch — 매니페스트 `commands` 선언 기반 허용
- Query(읽기)는 Dispatcher를 거치지 않음 — Riverpod Provider 직접 사용

---

## UI 계층 구조

```
Screen   ← 라우팅, Scaffold, 레이아웃 전체
  └─ View   ← ref.watch (데이터 구독) + dispatcher.dispatch (Command 발행)
       └─ Widget  ← 순수 UI — props + onXxx 콜백만 받음. 비즈니스 로직 없음
```

- **Widget**은 Dispatcher를 알아서는 안 됩니다. View가 콜백으로 변환해서 전달합니다.
- **View**는 UI를 갖지 않습니다. Widget을 조립하고, 데이터와 Command를 연결하는 역할만 합니다.

---

## Optimistic UI

빈번한 토글(완료 체크 등)은 DB 응답 전에 UI가 즉시 반응합니다.

```
1. View: 즉시 로컬 상태 반전 (낙관적)
2. dispatcher.dispatch(CompleteScheduleCommand)
3a. 성공: Drift 스트림이 확정 상태 반영 → 이미 맞는 상태
3b. 실패: CommandResult.error 수신 → 로컬 상태 롤백 → 에러 표시
```

---

## 사이클 리셋 타이머

앱의 핵심 도메인 동작입니다. 앱이 트레이에 상주하는 동안에도 동작해야 합니다.

```
ResetTimerService (infrastructure — DomainEventPublisher 인터페이스에만 의존)
  ├─ 앱 시작 시: 모든 Schedule의 nextResetTime 계산 → 가장 빠른 시각으로 Timer 설정
  ├─ Timer 발동: ScheduleResetEvent 발행 + 다음 Timer 재설정
  ├─ 포그라운드 복귀 시: 놓친 리셋 감지 → 누락 ScheduleResetEvent 일괄 발행
  └─ Schedule 추가/수정 시: Timer 재계산
```

- Dart `Timer`는 기기 sleep 시 멈출 수 있으므로, `AppLifecycleListener`로 포그라운드 복귀를 감지하여 보정합니다.
- 타임존 계산은 `timezone` 패키지 기반 게임 서버 시각 기준으로 수행합니다.

---

## 앱 초기화 시퀀스

```
1. DB 초기화 + 마이그레이션
2. 설정 로드
3. Dispatcher + Handler 등록 (composition root)
4. 플러그인 로딩  ← 개별 플러그인 실패는 코어를 중단시키지 않음
5. ResetTimerService 시작
6. TrayService 초기화 (desktop)
7. UI 렌더링
```

- 플러그인 로딩은 격리된 try/catch로 처리하며, 실패한 플러그인은 비활성 상태로 표시합니다.
- 3단계에서 Dispatcher가 준비되어야 4단계에서 플러그인이 PluginContext를 통해 Command를 dispatch할 수 있습니다.

---

## DB 마이그레이션 전략

Drift `MigrationStrategy`를 사용합니다.

| 변경 종류 | 처리 방법 |
|---------|---------|
| 컬럼 추가 | `nullable` 또는 `withDefault`로만 허용 |
| 컬럼 삭제 / 이름 변경 | 명시적 마이그레이션 스크립트 필수 |
| 테이블 추가 | `onCreate` 또는 마이그레이션 스크립트 |

앱 버전과 DB 스키마 버전은 별도로 관리합니다.

### 플러그인 저장소

- 플러그인 전용 테이블은 코어 마이그레이션과 분리 — 플러그인 활성화 시 생성, 삭제 시 함께 삭제
- 테이블 네이밍: `plugin_{pluginId}_{tableName}` (코어 테이블과 충돌 방지)
- 플러그인은 코어 테이블에 직접 스키마 변경 불가

---

## Plugin API 버전 관리

Plugin API는 앱 버전과 독립된 시맨틱 버전을 가집니다.

- 플러그인 매니페스트의 `minPluginApiVersion` 필드로 최소 호환 버전 명시
- Plugin API에 breaking change 발생 시 Major 버전 증가
- 앱은 로딩 시 플러그인의 `minPluginApiVersion`과 현재 Plugin API 버전을 비교하여 호환 여부 검사
- 앱 버전과 Plugin API 버전은 별도 관리 — 앱 릴리스 노트에 포함된 Plugin API 버전을 명시
