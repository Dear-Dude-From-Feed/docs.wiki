# ADR-004: AppError sealed class (4 variants)

- **상태**: 확정
- **일자**: 2026-02-25

## 맥락

Handler가 실패를 반환할 때의 에러 타입 체계를 결정해야 했습니다.

## 고려한 대안

| 대안 | 설명 |
|------|------|
| **A. 단순 String 에러** | `CommandResult.error("not found")` |
| **B. enum 에러 코드** | `ErrorCode.notFound` |
| **C. sealed class** | `AppError.notFound(message)` |

## 결정

**C. sealed class (4 variants)** 채택.

```dart
sealed class AppError {
  const factory AppError.notFound(String message) = NotFoundError;
  const factory AppError.validation(String message) = ValidationError;
  const factory AppError.conflict(String message) = ConflictError;
  const factory AppError.unknown(String message) = UnknownError;
}
```

## 이유

- sealed class는 Dart의 exhaustive switch를 활용 — 처리 누락 컴파일 타임 감지
- 4가지로 충분: not found (조회 실패), validation (입력 검증), conflict (상태 충돌), unknown (예외)
- 각 variant에 message를 포함하여 구체적 원인 전달 가능
- View에서 에러 타입별 다른 UI 처리 (스낵바 vs 다이얼로그) 가능
