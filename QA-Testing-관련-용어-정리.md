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