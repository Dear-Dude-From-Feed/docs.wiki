# Plugin API 버전 관리

Plugin API는 앱 버전과 독립된 시맨틱 버전을 가집니다.

- 플러그인 매니페스트의 `minPluginApiVersion` 필드로 최소 호환 버전 명시
- Plugin API에 breaking change 발생 시 Major 버전 증가
- 앱은 로딩 시 플러그인의 `minPluginApiVersion`과 현재 Plugin API 버전을 비교하여 호환 여부 검사
- 앱 버전과 Plugin API 버전은 별도 관리 — 앱 릴리스 노트에 포함된 Plugin API 버전을 명시
