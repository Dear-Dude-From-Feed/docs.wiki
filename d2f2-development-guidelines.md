# d2f2 개발 가이드라인

> 아키텍처 결정은 [d2f2-architecture](d2f2-architecture)를 참조하세요.

> **세분화된 가이드라인**: 영역별 최신 버전은 [guidelines/index](guidelines/index)를 참조하세요.
> 이 파일은 전체 가이드라인의 통합 스냅샷입니다. 영역별 변경 이력은 `guidelines/` 하위 폴더에서 관리됩니다.

---

## 레이어 의존성 규칙

```
presentation → application → domain ← infrastructure
```

**금지**
- `domain` 레이어에서 `package:flutter` 또는 외부 패키지 import
- `infrastructure`에서 `presentation` 참조
- 레이어를 건너뛰는 직접 참조 (예: `presentation → infrastructure`)
- `application`에서 특정 플랫폼 코드 직접 사용

**허용**
- `domain`은 순수 Dart 패키지만 사용 가능
- `infrastructure`가 `domain` 인터페이스를 구현

---

## SOLID 원칙

인터페이스 추출은 적극적으로, 클래스 하나의 책임은 최소화합니다.

### S — 단일 책임 원칙 (SRP)

클래스 하나는 변경 이유가 하나여야 합니다.

| 클래스 | 책임 | 포함하면 안 되는 것 |
|--------|------|------------------|
| `CompleteScheduleHandler` | 완료 체크 로직 | 알림 발송, HUD 업데이트 |
| `CycleKeyCalculator` | cycleKey 계산 | nextResetTime 계산 (별도 클래스) |
| `ResetTimerService` | 타이머 생명주기 관리 | 리셋 비즈니스 로직 |
| `TrayService` | 트레이 UI 관리 | 뱃지 카운트 계산 (domain에 위임) |

**판단 기준**: "이 클래스가 바뀌는 이유가 두 가지 이상인가?" → 분리 필요

### O — 개방/폐쇄 원칙 (OCP)

기존 코드를 수정하지 않고 기능을 확장합니다.

- Dispatcher 미들웨어: 새 미들웨어 추가 시 기존 파이프라인 코드 수정 없음
- 플러그인 시스템: 새 기능 = 플러그인 추가, 코어 코드 수정 없음
- Extension Point: 새 기여 타입 추가 시 기존 구현체 수정 없음

### L — 리스코프 치환 원칙 (LSP)

구현체는 인터페이스 계약을 완전히 준수합니다.

- `WindowsTrayService` / `MacosTrayService` / `WebTrayService(stub)` 모두 `TrayService` 계약 동일 이행
- Repository 구현체는 명세된 예외 조건을 임의로 변경하지 않음
- 테스트용 stub/mock도 인터페이스 계약 위반 금지

### I — 인터페이스 분리 원칙 (ISP)

클라이언트가 사용하지 않는 메서드에 의존하지 않도록 인터페이스를 작게 분리합니다.

- Repository: `GameRepository` / `ScheduleRepository` 분리 — 하나의 `DataRepository` 금지
- 플랫폼 서비스: `TrayService` / `WindowService` / `NotificationService` 각각 독립 인터페이스
- PluginContext: 읽기(`data.read`)와 쓰기(`commands` 매니페스트 기반) 인터페이스 분리

**판단 기준**: "이 인터페이스를 구현하는 mock에 빈 메서드가 많은가?" → 분리 필요

### D — 의존성 역전 원칙 (DIP)

고수준 모듈은 저수준 모듈에 의존하지 않습니다. 양쪽 모두 추상화(인터페이스)에 의존합니다.

- `CompleteScheduleHandler` → `ScheduleRepository` 인터페이스 (Drift 구현체 직접 참조 금지)
- `ResetTimerService` → `DomainEventPublisher` 인터페이스 (`domain`에 정의)
- 모든 의존성은 생성자 주입 — Riverpod provider로 구성, 내부 직접 생성 금지

**주입 방식**: `ref.watch(xxxProvider)` — Riverpod이 DI container 역할

### 인터페이스 추출 원칙

구현체가 2개 이상이 될 가능성이 있거나, 테스트 시 mock이 필요한 모든 클래스는 인터페이스를 먼저 추출합니다.

| 추출 대상 | 이유 |
|---------|------|
| 플랫폼별 서비스 (`TrayService`, `WindowService`) | 플랫폼마다 구현체 다름 |
| 외부 접근 (`GameRepository`, `ScheduleRepository`) | DB / 네트워크 mock 필요 |
| 인프라 서비스 (`ResetTimerService`, `NotificationService`) | 테스트 시 mock 필요 |
| 플러그인 게이트 (`PluginContext`) | 권한 분리, mock 테스트 |

---

## 네이밍 컨벤션

| 항목 | 규칙 | 예시 |
|------|------|------|
| 파일 | snake_case | `schedule_repository.dart` |
| 클래스 | PascalCase | `ScheduleRepository` |
| Provider | camelCase + `Provider` 접미사 | `scheduleListProvider` |
| Command | PascalCase + `Command` 접미사 | `CompleteScheduleCommand` |
| Handler | PascalCase + `Handler` 접미사 | `CompleteScheduleHandler` |
| 도메인 이벤트 | `entity.action` (소문자 점 구분) | `schedule.completed` |
| Plugin ID | 역도메인 형식 | `com.d2f2.hud` |
| cycleKey | 타입별 ISO 형식 | `"2026-02-25"`, `"2026-W08"` |

---

## 플러그인 개발 규칙

- 번들 플러그인도 서드파티와 동일한 Plugin API만 사용 (내부 클래스 직접 import 금지)
- 플러그인은 선언한 권한 외 데이터 접근 금지
- IPC 메시지는 반드시 정의된 도메인 이벤트 형식을 따름
- 플러그인 간 직접 통신 금지 — 코어 이벤트 버스를 통해서만 소통

---

## 커밋 컨벤션

```
<type>(<scope>): <subject>
```

| type | 의미 |
|------|------|
| `feat` | 새 기능 |
| `fix` | 버그 수정 |
| `refactor` | 동작 변경 없는 코드 개선 |
| `docs` | 문서 변경 |
| `test` | 테스트 추가/수정 |
| `chore` | 빌드, 설정 변경 |

| scope | 예시 |
|-------|------|
| `core` | 코어 기능 |
| `hud` | HUD 플러그인 |
| `notification` | 알림 플러그인 |
| `plugin` | 플러그인 시스템 |
| `wiki` | 문서 |

```
feat(core): 완료 이력 기반 cycleKey 조회 구현
fix(hud): weekly cycleKey 생성 오류 수정
docs(wiki): 아키텍처 문서 추가
```

---

## 테스트 전략

| 레이어 | 테스트 대상 | 도구 |
|--------|-----------|------|
| `domain` | 비즈니스 로직 (cycleKey 계산, 임박 판단, period 갱신) | `dart test` |
| `application` | Handler, Provider 조합 | `flutter_test` + Riverpod override |
| `infrastructure` | Repository, DB 쿼리 | Drift 인메모리 DB |
| Plugin API | 플러그인 통합 | Mock 플러그인으로 통합 테스트 |

- UI 테스트는 핵심 플로우만 golden test로 관리 (회귀가 잦은 컴포넌트 테스트 지양)
- `domain` 레이어는 100% 커버리지 목표

---

## 작업 시작 전 필수 참조

| 문서 | 경로 | 목적 |
|------|------|------|
| 요구사항 인덱스 | [requirements/index](requirements/index) | 영역별 최신 요구사항 확인 |
| 아키텍처 인덱스 | [architecture/index](architecture/index) | 영역별 최신 설계 결정 확인 |
| 가이드라인 인덱스 | [guidelines/index](guidelines/index) | 코딩 규칙 확인 |
| 요구사항 (통합) | [d2f2-requirements](d2f2-requirements) | 전체 요구사항 스냅샷 |
| 아키텍처 (통합) | [d2f2-architecture](d2f2-architecture) | 전체 아키텍처 스냅샷 |
