### Writer
- [전기전자공학부 22 윤여준](https://github.com/Yun-YeoJun)

---

# QA/Testing 관련 용어 정리

## 1. 품질 목표 / 실패 허용치
### 용어
- 품질 목표(Quality Goals)
- 품질 속성(Quality Attributes): 성능, 가용성, 보안, 신뢰성, 유지보수성 등
- 리스크 기반 테스트(Risk-Based Testing, RBT)
- 수용 기준(Acceptance Criteria)
- 릴리즈 게이트(Release Gate)
- SLO/SLI: Service Level Objective / Indicator

### 설명
- "무엇을 반드시 지켜야 하는가(품질 목표)"와 "어떤 수준이면 배포 가능한가(릴리즈 게이트/수용 기준)"를 정하는 작업입니다.
- 테스트는 이 기준을 만족하는지 확인하는 수단이기 때문에, 기준이 사람이 정하는 최상위 정책이 됩니다.

## 2. 도메인 규칙과 불변조건
### 용어
- 도메인 규칙(Domain Rules / Business Rules)
- 불변 조건(Invariant)
- 사전조건/사후조건(Precondition / Postcondition)
- 계약에 의한 설계(Design by Contract, DbC)

### 설명
- 비즈니스 로직이 반드시 지켜야 하는 규칙을 말합니다.
- 특히 Invariant는 어떤 상태/어떤 실행 경로에서도 항상 참이어야 하는 조건이라서 테스트에서 매우 강력한 기준점이 됩니다.
- Pre/Post 조건은 함수/유스케이스 단위로 입력 전에 만족해야 하는 조건 / 실행 후 보장해야 하는 조건입니다.

## 3. 시스템 경계와 책임 분리
### 용어
- 시스템 경계(System Boundary)
- 책임 분리(Separation of Concerns, SoC)
- 의존성/통합 경계(Integration Boundary)
- 신뢰 경계(Trust Boundary)(보안 맥락)
- (외부 연동 실패 처리) 장애 허용성(Fault Tolerance)

### 설명
- 우리 시스템이 책임지는 것과 외부 시스템이 책임지는 것을 나누는 개념입니다.
- 경계를 명확히 해야 어떤 실패를 우리가 처리해야 하는지 같은 정책이 테스트 가능해집니다.

## 4. 외부 의존성 실패 정책
### 용어
- 타임아웃(Timeout)
- 재시도(Retry)
- 백오프(Backoff) / 지수 백오프(Exponential Backoff)
- 서킷 브레이커(Circuit Breaker)
- 벌크헤드(Bulkhead)
- 폴백(Fallback)
- 멱등성(Idempotency) / 멱등 키(Idempotency Key)
- (비동기/대기열) DLQ(Dead Letter Queue)

### 설명
- 외부 API는 실패가 정상이기 때문에, 장애 상황에서의 행동 규칙을 미리 정해야 합니다.
- 특히 Idempotency는 중복 호출/재시도 시 결과가 한 번만 처리된 것처럼 유지되도록 보장하는 개념이라, 결제/예약/알림에 필수로 등장합니다.

## 5. 입력 도메인 분할과 경계값
### 용어
- 동치 분할(Equivalence Partitioning / Equivalence Class Partitioning)
- 경계값 분석(Boundary Value Analysis, BVA)
- (조합 폭발 제어) 페어와이즈 테스트(Pairwise Testing) / 조합 테스트(Combinatorial Testing)

### 설명
- 입력을 동일하게 취급해도 되는 그룹으로 나눠 최소 케이스로 커버하는 게 동치 분할입니다.
- 그 그룹의 경계(최소/최대/직전/직후)가 버그가 많이 나는 지점이라 BVA로 집중 공략합니다.
- 입력 필드가 많으면 모든 조합은 불가능하니 pairwise 같은 기법으로 대표 조합을 선택합니다.

## 6. 상태 모델
### 용어
- 상태 기계(Finite State Machine, FSM)
- 상태 전이(State Transition)
- 상태 기반 테스트(State Transition Testing)
- (API 관점) 라이프사이클(Lifecycle)

### 설명
- 주문/예약/알림처럼 상태를 가진 도메인은 FSM으로 모델링할 수 있습니다.
- 테스트는 가능 전이뿐 아니라 금지 전이(Invalid Transition)를 확실히 검증하는 게 핵심입니다.