# 데이터 모델

## 삭제 정책

Game 삭제 시 소속 Schedule, CompletionRecord는 DB CASCADE DELETE로 자동 삭제됩니다.
Schedule 삭제 시 소속 CompletionRecord도 CASCADE DELETE로 자동 삭제됩니다.
Handler에서 개별 삭제 로직을 구현하지 않습니다.

## Game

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

## Schedule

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

## CompletionRecord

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

## Preset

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

## AppSettings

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
