# ADR-001: Game 삭제 시 CASCADE DELETE

- **상태**: 확정
- **일자**: 2026-02-25

## 맥락

Game 삭제 시 하위 Schedule과 CompletionRecord를 어떻게 처리할지 결정이 필요했습니다.

## 고려한 대안

| 대안 | 설명 |
|------|------|
| **A. DB CASCADE DELETE** | DB 외래 키 ON DELETE CASCADE로 자동 삭제 |
| **B. 논리적 삭제 (soft delete)** | `isDeleted` 플래그로 숨김, 데이터 보존 |

## 결정

**A. DB CASCADE DELETE** 채택.

## 이유

- Game → Schedule → CompletionRecord 관계에서 상위 엔티티 삭제 시 하위 데이터의 독립적 의미가 없음
- 논리적 삭제는 쿼리마다 `WHERE isDeleted = false` 조건이 필요해 복잡도 증가
- 복원 필요성은 백업/복원 기능으로 충분히 대응 가능
- Handler에 개별 삭제 로직을 구현할 필요 없어 코드 단순화
