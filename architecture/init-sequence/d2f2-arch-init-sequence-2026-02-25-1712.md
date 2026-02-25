# 앱 초기화 시퀀스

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
