# 기술 스택

| 역할 | 기술 | 선정 이유 |
|------|------|---------|
| UI 프레임워크 | Flutter | macOS, Windows, Web 단일 코드베이스 |
| 상태 관리 | Riverpod 2.x | 정밀한 리빌드 제어, BuildContext 독립 |
| 로컬 DB | Drift (SQLite) | 반응형 스트림, Web 포함 멀티플랫폼 |
| 클라우드 | Supabase | lazy init — sync 활성화 시에만 SDK 로드 |
| 멀티윈도우 | desktop_multi_window | HUD 플러그인 별도 Flutter 엔진 프로세스 |
| 라우팅 | go_router | Web URL 지원, 딥링크, 중첩 라우팅 |
| 국제화 | flutter_localizations + intl | ARB 기반 한/영 지원 |
