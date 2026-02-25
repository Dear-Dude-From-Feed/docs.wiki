# UI 계층 구조

```
Screen   ← 라우팅, Scaffold, 레이아웃 전체
  └─ View   ← ref.watch (데이터 구독) + dispatcher.dispatch (Command 발행)
       └─ Widget  ← 순수 UI — props + onXxx 콜백만 받음. 비즈니스 로직 없음
```

- **Widget**은 Dispatcher를 알아서는 안 됩니다. View가 콜백으로 변환해서 전달합니다.
- **View**는 UI를 갖지 않습니다. Widget을 조립하고, 데이터와 Command를 연결하는 역할만 합니다.
