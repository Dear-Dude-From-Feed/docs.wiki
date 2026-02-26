# QA: HUD 플러그인 분리 + Plugin API 확장

> 기능: HUD 플러그인을 `packages/d2f2_hud_plugin/`으로 분리, Plugin API에 PluginEvent/PluginEventStream/HudSettings 추가, PluginHost 생명주기 업그레이드

## 정적 검증

- [ ] `dart analyze lib/` — d2f2_plugin_api: 0 errors
- [ ] `dart analyze lib/` — d2f2_hud_plugin: 0 errors
- [ ] `dart analyze lib/` — d2f2core: 0 errors
- [ ] `flutter build macos` — 빌드 성공

## 구조 검증

- [ ] `d2f2core/lib/plugins/` 에 `hud_plugin.dart`, `hud_window.dart` 없음 확인
- [ ] `d2f2_hud_plugin` 패키지가 `d2f2core` 내부를 import하지 않음 확인 (오직 `d2f2_plugin_api`만 의존)
- [ ] `d2f2_hud_plugin/pubspec.yaml`에 `d2f2_plugin_api` path dependency 확인
- [ ] `d2f2core/pubspec.yaml`에 `d2f2_hud_plugin` path dependency 확인

## 런타임 검증

- [ ] 앱 기동: 크래시 없이 대시보드 표시
- [ ] 트레이 우클릭 → "Toggle HUD" 클릭 → HUD 오버레이 표시
- [ ] HUD에 미완료 스케줄 목록 표시됨
- [ ] 대시보드에서 스케줄 완료 체크 → HUD 아이템 실시간 업데이트
- [ ] 대시보드에서 스케줄 완료 해제 → HUD 아이템 복원
- [ ] 모든 스케줄 완료 시 HUD에 "All done!" 표시
- [ ] 트레이 우클릭 → "Toggle HUD" 다시 클릭 → HUD 닫힘
- [ ] HUD 토글 빠르게 반복 → 윈도우 증식 없음 (1개만 유지)
- [ ] 대시보드 닫기 → 앱 종료 안 됨 (트레이에 유지)

## 문서 검증

- [ ] `d2f2wiki/architecture/d2f2-arch-index.md` — plugin-system, hud 링크가 새 버전 가리킴
- [ ] `d2f2wiki/d2f2-architecture.md` — 플러그인 시스템, HUD 섹션 갱신 확인
- [ ] `d2f2wiki/progress.md` — 변경 로그에 플러그인 분리 항목 포함
