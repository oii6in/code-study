# WhitelistEntry

원본: `api-server/src/main/java/com/teecherteamc/platform/hashlist/domain/WhitelistEntry.java` (커밋 `해시`)

## 요약
오탐 복원/예외용이며 추측했던 것처럼 악성 파일이 아니라고 사람이 판단하여 파일들을 등록한다.
누가 등록했는지, 파일을 승인했는지 기록이 남는다.

## 1. 이름과 위치로 추측 (코드 보기 전)
화이트리스트에 해시 등록하는 파일일 것이다.
이미 검증을 통해서 악성 파일이 아니라고 판단되어 파일을 등록하는 공간이라고 생각한다.

## 2. 사용처
- 화이트리스트 등록하는 곳, 블랙리스트보다 먼저 확인되어야함.
1. 새로 등록한다.
2. 해제되었던 것을 직접 등록하여 살린다.
3. 격리 파일 복원으로 되살린다.
   
## 3. 구조 훑기
- import:
  - `jakarta.persistence.Column / EmbeddedId / Entity / Table` => JPA 매핑용
  - `java.time.Instant`: 시각(만료, 생성)
  - `java.util.UUID`: 등록자, 격리 ID
    
- 어노테이션:
  - `@Entity`: JPA 엔티티
  - `@Table(name = "hash_whitelist")`: 매핑되는 테이블
  - `@EmbeddedId`: 복합 PK를 `HashKey` 값 객체로 사용
  - `@Column`: 컬럼 이름과 제약(nullable, updatable, columnDefinition)
    
- 필드:

| 필드 | 타입 | 컬럼 | 비고 |
|---|---|---|---|
| id | HashKey | (hash_type, hash_value) | 복합 PK |
| reason | String | reason | 필수, text |
| originQuarantineId | UUID | origin_quarantine_id | 격리 복원으로 등록한 경우만 값이 있음 |
| addedBy | UUID | added_by | 필수 (블랙리스트는 nullable) |
| active | boolean | is_active | 필수 |
| expiresAt | Instant | expires_at | null이면 무기한 |
| createdAt | Instant | created_at | 필수, updatable=false |


- 생성자:
  - `protected WhitelistEntry()`는 JPA 전용이고, 우리 코드는 `register()`로만 만든다.
- 메서드:
    - `register(...)`: 정적 팩토리. 사유·등록자 필수, SHA256만 허용
    - `deactivate()`: `active=false`. 비활성화 시각 컬럼은 없음
    - `reactivate(reason, addedBy, expiresAt)`: 해제했던 항목을 직접 등록으로 되살림. `originQuarantineId`를 비움
    - `restoreFromQuarantine(reason, addedBy, originQuarantineId)`: 격리 복원으로 되살림. 출처를 유지하고 만료는 null(무기한)
    - `isEffectiveAt(now)`: 활성이면서 만료 전인지 판단
    - `changeReason(reason)`: 사유만 변경
    - getter들: setter는 없음

## 4. BlacklistEntry와 다른 점

| 항목 | BlacklistEntry | WhitelistEntry |
|---|---|---|
| 테이블 | hash_blacklist | hash_whitelist |
| 허용 해시 종류 | 제한 없음 | SHA256만 (유사도 해시 허용 시 비슷하게 만든 악성 파일이 통과될 수 있어서) |
| 등록자(addedBy) | nullable | 필수 |
| severity, source | 있음 | 없음 |
| 만료(expiresAt) | 없음 | 있음 (null이면 무기한) |
| 복원 출처(originQuarantineId) | 없음 | 있음 |
| 비활성화 시각 | deactivatedAt 있음 | 없음 |
| deactivate | `deactivate(now)` | `deactivate()` |
| 되살리기 | `reactivate` | `reactivate`와 `restoreFromQuarantine` 두 가지 |
| 유효 여부 판단 | 활성 여부만 | `isEffectiveAt(now)` (활성이면서 만료 전) |
| changeReason | 비활성이면 IllegalStateException | 활성 확인을 유스케이스가 함 |

같은 점
- 삭제하지 않고 `is_active=false`로 비활성화한다.
- PK가 (hash_type, hash_value)라서 해제한 항목을 새로 INSERT하지 않고 `reactivate`로 되살린다.
- `reactivate`에서 `createdAt`은 처음 값을 유지한다.
- 이미 활성인 항목에 `reactivate`를 부르면 IllegalStateException이다.

## 7. 아직 모르는 것
-
