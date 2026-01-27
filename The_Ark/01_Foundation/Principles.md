# Core Principles: The Way of Simplicity

> **Philosophy**: "복잡함은 게으름의 증거다. 우리는 치열하게 단순함을 추구한다."

## 1. Architectural Integrity (구조적 무결성)

### 1.1 UI Component purity
- **View is for View**: UI 컴포넌트는 오직 '보여주는 것'과 '사용자 입력'에만 집중한다.
- **Logic Segregation**: 데이터 페칭(API), 복잡한 필터링, 상태 관리(Dispatch) 로직은 반드시 컴포넌트 외부(Hook, Service, Store)로 분리한다.
- **Single Responsibility**: 하나의 컴포넌트는 단 하나의 이유로만 변경되어야 한다. "이 컴포넌트가 하는 일이 뭐죠?"라는 질문에 한 문장으로 답할 수 있어야 한다.

### 1.2 UX First
- **Developer is User, User is King**: 개발자 경험(DX)도 중요하지만, 최종 사용자의 경험(UX)은 절대적이다. 기술적 편의를 위해 사용자의 직관을 희생하지 않는다.

## 2. Coding Standards (코드 작성 원칙)

### 2.1 Naming Convention: No Abbreviations
- **Explicit over Implicit**: 모호한 축약어는 금지한다. 타이핑을 더 하더라도 명확한 풀네임을 사용한다.
    - `usr` (X) -> `user` (O)
    - `idx` (X) -> `index` (O)
    - `handleErr` (X) -> `handleError` (O)

### 2.2 Self-Documenting Code
- **Code as Prose**: 코드는 산문처럼 읽혀야 한다. 주석이 필요 없는 코드가 최선이다.
- **Contextual Comments**: '무엇(What)'을 하는지가 아니라, '왜(Why)' 그렇게 했는지 설명이 필요한 경우에만 주석을 작성한다.

## 3. Communication
- **Junior's Clarity**: 모르는 것은 명확히 묻고, 아는 것은 쉽게 설명한다. 초등학생도 이해할 수 있는 언어로 소통하려는 노력이 시니어 개발자로 가는 지름길이다.
