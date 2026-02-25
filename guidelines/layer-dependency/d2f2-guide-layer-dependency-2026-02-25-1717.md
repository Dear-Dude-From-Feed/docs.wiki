# 레이어 의존성 규칙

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
