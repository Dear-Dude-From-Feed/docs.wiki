# d2f2 아키텍처 인덱스

> 각 영역의 최신 버전 파일을 가리킵니다.
> 변경 시 기존 파일을 수정하지 않고, 새 타임스탬프 파일을 생성한 뒤 이 인덱스만 갱신합니다.

---

## 파일 네이밍 규칙

```
{영역}/d2f2-arch-{영역}-{YYYY-MM-DD-HHmm}.md
```

- 영역별 하위 폴더에 파일을 생성
- 변경 시 기존 파일을 수정하지 않고, 동일 폴더에 새 타임스탬프 파일을 생성
- 이전 버전 파일은 변경 이력으로 보존 (삭제 금지)
- `index.md`의 링크만 새 파일로 갱신

---

## 최신 버전

| 영역 | 최신 파일 | 설명 |
|------|----------|------|
| tech-stack | [d2f2-arch-tech-stack-2026-02-25-1712](tech-stack/d2f2-arch-tech-stack-2026-02-25-1712) | 기술 스택 |
| layers | [d2f2-arch-layers-2026-02-25-1712](layers/d2f2-arch-layers-2026-02-25-1712) | 레이어 구조 (Clean Architecture) |
| data-model | [d2f2-arch-data-model-2026-02-25-1712](data-model/d2f2-arch-data-model-2026-02-25-1712) | 데이터 모델 |
| plugin-system | [d2f2-arch-plugin-system-2026-02-25-1712](plugin-system/d2f2-arch-plugin-system-2026-02-25-1712) | 플러그인 시스템 |
| hud | [d2f2-arch-hud-2026-02-25-1712](hud/d2f2-arch-hud-2026-02-25-1712) | HUD 플러그인 아키텍처 |
| command | [d2f2-arch-command-2026-02-25-1712](command/d2f2-arch-command-2026-02-25-1712) | Command 아키텍처 |
| ui-hierarchy | [d2f2-arch-ui-hierarchy-2026-02-25-1712](ui-hierarchy/d2f2-arch-ui-hierarchy-2026-02-25-1712) | UI 계층 구조 |
| optimistic-ui | [d2f2-arch-optimistic-ui-2026-02-25-1712](optimistic-ui/d2f2-arch-optimistic-ui-2026-02-25-1712) | Optimistic UI |
| reset-timer | [d2f2-arch-reset-timer-2026-02-25-1712](reset-timer/d2f2-arch-reset-timer-2026-02-25-1712) | 사이클 리셋 타이머 |
| init-sequence | [d2f2-arch-init-sequence-2026-02-25-1712](init-sequence/d2f2-arch-init-sequence-2026-02-25-1712) | 앱 초기화 시퀀스 |
| db-migration | [d2f2-arch-db-migration-2026-02-25-1712](db-migration/d2f2-arch-db-migration-2026-02-25-1712) | DB 마이그레이션 전략 |
| plugin-api-version | [d2f2-arch-plugin-api-version-2026-02-25-1712](plugin-api-version/d2f2-arch-plugin-api-version-2026-02-25-1712) | Plugin API 버전 관리 |
