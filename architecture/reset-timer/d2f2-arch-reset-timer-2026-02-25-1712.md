# 사이클 리셋 타이머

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
