# d2f2 진행 상태

> 이 파일은 현재 개발 진행 상태를 추적합니다.
> 버전 관리 대상이 아닌 **가변 문서**입니다 — 작업 완료 시 직접 갱신합니다.

---

## 현재 상태

| 항목 | 값 |
|------|-----|
| **현재 Phase** | Phase 7 완료 |
| **마지막 갱신** | 2026-02-26 |
| **다음 작업** | 플러그인 분리 완료 → 빌드 검증 |

---

## Phase 진행 현황

| 인지 | 대응 | 확인 | Phase | 계획 | 비고 |
|------|------|------|-------|------|------|
| [x] 2026-02-25 | [x] 988a1b3 2026-02-25 | [ ] | 0 — 프로젝트 셋업 | [계획](d2f2-plan-phase-0-2026-02-25-1722) | |
| [x] 2026-02-25 | [x] 988a1b3 2026-02-25 | [ ] | 1 — 도메인 + 인프라 | [계획](d2f2-plan-phase-1-2026-02-25-1722) | |
| [x] 2026-02-25 | [x] 4247e9f 2026-02-25 | [ ] | 2 — Application + 대시보드 UI | [계획](d2f2-plan-phase-2-2026-02-25-1722) | |
| [x] 2026-02-25 | [x] 199d152 2026-02-25 | [ ] | 3 — 설정 + 백업 + 프리셋 | [계획](d2f2-plan-phase-3-2026-02-25-1722) | Windows MVP |
| [x] 2026-02-25 | [x] feceb3b 2026-02-25 | [ ] | 4 — Web 지원 | [계획](d2f2-plan-phase-4-2026-02-25-1722) | |
| [x] 2026-02-25 | [x] d959318 2026-02-26 | [ ] | 5 — Plugin API + 번들 플러그인 | [계획](d2f2-plan-phase-5-2026-02-25-1722) | |
| [x] 2026-02-25 | [x] 715c2ca 2026-02-26 | [ ] | 6 — 클라우드 동기화 | [계획](d2f2-plan-phase-6-2026-02-25-1722) | |
| [x] 2026-02-25 | [x] 2aa3267 2026-02-25 | [ ] | 7 — macOS | [계획](d2f2-plan-phase-7-2026-02-25-1722) | |

- **인지**: `[x] YYYY-MM-DD` — Phase 계획 수립 완료, 세부 작업 항목 정의
- **대응**: `[x] {커밋해시} YYYY-MM-DD` — 구현 완료, 최종 커밋
- **확인**: `[x] YYYY-MM-DD` — 사용자가 수동으로 동작 확인 완료
- **계획**: 해당 Phase의 세부 작업 항목이 정의된 계획 문서 링크

---

## 문서 작업 현황

| 인지 | 대응 | 확인 | 문서 | 비고 |
|------|------|------|------|------|
| [x] 2026-02-25 | [x] 2026-02-25 | [x] 2026-02-25 | 요구사항 명세 | |
| [x] 2026-02-25 | [x] 2026-02-25 | [x] 2026-02-25 | 아키텍처 | |
| [x] 2026-02-25 | [x] 2026-02-25 | [x] 2026-02-25 | 개발 가이드라인 | |
| [x] 2026-02-25 | [x] 2026-02-25 | [x] 2026-02-25 | 개발 계획 | |
| [x] 2026-02-25 | [x] 2026-02-25 | [x] 2026-02-25 | 문서 세분화 (requirements, architecture, guidelines) | |
| [x] 2026-02-25 | [x] 2026-02-25 | [x] 2026-02-25 | ADR (의사결정 기록) | |
| [x] 2026-02-25 | [x] 2026-02-25 | [x] 2026-02-25 | 용어 사전 | |
| [x] 2026-02-25 | [x] 2026-02-25 | [x] 2026-02-25 | 위키 읽기 가이드 | |
| [x] 2026-02-25 | [ ] | [ ] | 환경 설정 가이드 | Phase 0 완료 후 작성 |

- **인지**: `[x] YYYY-MM-DD` — 문서 작성 필요성 인지
- **대응**: `[x] YYYY-MM-DD` — 문서 작성 완료 (문서는 커밋 해시 대신 날짜만 기록)
- **확인**: `[x] YYYY-MM-DD` — 사용자가 수동으로 내용 검토 완료

---

## 변경 로그

| 일시 | 내용 |
|------|------|
| 2026-02-25 | 위키 문서 전체 작성 완료 (요구사항, 아키텍처, 가이드라인, 개발 계획, ADR, 용어 사전, 읽기 가이드) |
| 2026-02-25 | progress.md 3단계 체크리스트 형식으로 전환 |
| 2026-02-25 | 개발 계획 Phase별 세분화 + progress 계획 링크 컬럼 추가 |
| 2026-02-25 | Phase 전환 전 최종 검증 완료 (내용 정합성 + 교차 참조 PASS) → 문서 작업 8개 항목 확인 체크 |
| 2026-02-25 | Phase 0–1 구현 완료 (988a1b3) |
| 2026-02-25 | Phase 2 구현 완료 (4247e9f) |
| 2026-02-25 | Phase 3 구현 완료 (199d152) — Windows MVP |
| 2026-02-25 | Phase 4 구현 완료 (feceb3b) — Web 지원 |
| 2026-02-26 | Phase 5 구현 완료 (d959318) — Plugin API + 번들 플러그인 4종 |
| 2026-02-26 | Phase 6 구현 완료 (715c2ca) — Supabase 클라우드 동기화 |
| 2026-02-25 | Phase 7 구현 완료 (2aa3267) — macOS HUD + 시스템 트레이 + 메뉴바 팝업 플러그인 |
| 2026-02-25 | P1: IANA 타임존 CycleKey 계산 적용 (d2c9eb4) — timezone 패키지 추가, 단위 테스트 23종 |
| 2026-02-25 | P2: i18n 완료 (564436a) — intl/ARB, 한국어/영어 111키, 17개 화면/위젯/다이얼로그 AppLocalizations 적용 |
| 2026-02-25 | P2: 플러그인 패키지 분리 완료 (8d2f8b5) — packages/d2f2_plugin_api, DomainPlugin 인터페이스, path dependency |
| 2026-02-25 | P2: 빌트인 프리셋 JSON 에셋 분리 완료 (0d5dca4) — assets/presets/*.json, loadBuiltinPresets() 비동기 로더 |
| 2026-02-25 | 검증: 앱 기동 스모크 테스트 추가 (0232cca) — ProviderScope stub overrides, Drift 타이머 flush 패턴 |
| 2026-02-25 | P0 fix: Supabase 미초기화 크래시 수정 (99d9483) — main()에 ensureSupabaseInitialized() 추가 |
| 2026-02-26 | 런타임 QA: 사이드바(NavigationRail) + About 화면 + 게임 목록 stats 추가 |
| 2026-02-26 | P1 fix: timezone 'local' 크래시 — _resolveLocation() UTC 폴백, preset_handlers 기본값 Asia/Seoul |
| 2026-02-26 | P1 fix: 트레이 아이콘 클릭 시 UUID int.parse 크래시 — int.tryParse 폴백 |
| 2026-02-26 | P1 fix: 창 닫기 동작 안됨 — WindowService.setupListener() 추가, PluginInitializer에서 호출 |
| 2026-02-26 | P1 fix: 팝업/HUD hide() 창 실제 미닫힘 — controller.close() 추가 |
| 2026-02-26 | UX: 스케줄 추가 폼 초기 리셋시간 → 게임 기본값 사용 |
| 2026-02-26 | UX: 앱 기본 언어 한국어로 고정 (locale: Locale('ko')) |
| 2026-02-26 | P0 fix: 앱 종료 동작 수정 — `applicationShouldTerminateAfterLastWindowClosed = false` |
| 2026-02-26 | UX: MenuBarPopupPlugin 제거 — 트레이 좌클릭 → 대시보드, 우클릭 → 컨텍스트 메뉴 |
| 2026-02-26 | P1 fix: HUD 증식 방지 + 데이터 동기화 (아이템 기반) |
| 2026-02-26 | HUD 오버레이: macOS 네이티브 NSWindow 속성 (floating, 투명, 클릭 패스스루) |
| 2026-02-26 | HUD 플러그인 분리: `packages/d2f2_hud_plugin/` 독립 패키지 + 어댑터 레이어 + PluginHost 업그레이드 |
| 2026-02-26 | Plugin API 확장: PluginEvent, PluginEventStream, HudSettings DTO, capabilities 필드 |
| 2026-02-26 | 문서 갱신: plugin-system, hud 아키텍처 새 버전 + 통합 스냅샷 갱신 |
| 2026-02-26 | 도메인 레이어 추출: `packages/d2f2_domain/` 독립 순수 Dart 패키지 생성, d2f2core 40+ 파일 import 전환 |
| 2026-02-26 | Plugin API 확장: PluginContext, PluginDataAccess, PluginNotificationService 인터페이스 추가 |
| 2026-02-26 | 플러그인 3종 분리: d2f2_notification_plugin, d2f2_export_plugin, d2f2_statistics_plugin 독립 패키지 |
| 2026-02-26 | 코어 어댑터 추가: PluginContextAdapter, PluginDataAccessAdapter, PluginNotificationAdapter |
| 2026-02-26 | 제로-플러그인 모드: PluginRegistrar 콜백 패턴 + dynamic dispatch, 코어 pubspec에서 플러그인 의존성 제거 |
| 2026-02-26 | 6개 패키지 git init + .gitignore 설정 |
| 2026-02-26 | VS Code 워크스페이스 파일에 5개 패키지 경로 추가 |
| 2026-02-26 | 문서 갱신: plugin-system, layers 아키텍처 새 버전 (2026-02-26-0713) + 통합 스냅샷 갱신 |
| 2026-02-26T07:48:10 | 트레이 서비스 정리: HUD 하드코딩 제거, TrayMenuItem 확장 모델 도입, plugin_initializer 간소화 |
| 2026-02-26T07:50:23 | 문서 갱신: plugin-system 새 버전 (2026-02-26-0750) — 트레이 메뉴 확장 패턴 + PluginInitializer 시퀀스 추가 |
