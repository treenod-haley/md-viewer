# 아키텍처 문서 (Architecture)

Stage Management System의 시스템 아키텍처를 상세하게 설명하는 문서들입니다.

## 목차

### 1. [전체 시스템 아키텍처](./system-architecture.md)
- 시스템 구성도
- 기술 스택 레이어
- 배포 아키텍처
- 외부 서비스 연동

### 2. [레이어별 구조](./layer-structure.md)
- Layered Architecture 개요
- 각 레이어의 역할과 책임
- 레이어 간 통신 규칙
- 의존성 관리

### 3. [컨트롤러 계층](./controller-layer.md)
- REST API 컨트롤러
- AJAX 컨트롤러
- 페이지 컨트롤러
- 예외 처리

### 4. [서비스 계층](./service-layer.md)
- 비즈니스 로직
- 트랜잭션 관리
- 서비스 인터페이스 및 구현체
- 서비스 간 의존성

### 5. [DAO 계층](./dao-layer.md)
- 데이터 접근 패턴
- JpaRepository
- Custom Query (Querydsl)
- 성능 최적화

### 6. [도메인 계층](./domain-layer.md)
- JPA Entity
- 엔티티 관계
- 영속성 컨텍스트
- 도메인 모델

### 7. [횡단 관심사 (AOP)](./cross-cutting-concerns.md)
- AOP 개요
- 인증 및 권한
- 로깅
- 성능 모니터링

## 문서 읽는 순서

### 신규 개발자
1. [전체 시스템 아키텍처](./system-architecture.md) - 전체 그림 이해
2. [레이어별 구조](./layer-structure.md) - 계층 구조 이해
3. [컨트롤러 계층](./controller-layer.md) → [서비스 계층](./service-layer.md) → [DAO 계층](./dao-layer.md) → [도메인 계층](./domain-layer.md) - 순차적 학습
4. [횡단 관심사](./cross-cutting-concerns.md) - 공통 기능 이해

### 기능 개발
1. [레이어별 구조](./layer-structure.md) - 어느 레이어에 코드를 작성할지 결정
2. 해당 레이어 문서 참조 - 상세 가이드라인 확인
3. [횡단 관심사](./cross-cutting-concerns.md) - 필요한 AOP 기능 확인

### 아키텍처 개선
1. [전체 시스템 아키텍처](./system-architecture.md) - 현재 구조 파악
2. [레이어별 구조](./layer-structure.md) - 개선 포인트 식별
3. 각 계층 문서 - 상세 분석

## 아키텍처 원칙

### 1. Layered Architecture
명확한 계층 분리로 유지보수성과 테스트 용이성을 확보합니다.

### 2. Separation of Concerns
각 계층은 고유한 책임을 가지며, 다른 계층의 책임을 침범하지 않습니다.

### 3. Dependency Rule
상위 계층은 하위 계층에 의존할 수 있지만, 하위 계층은 상위 계층에 의존하지 않습니다.

### 4. Interface-Based Design
인터페이스를 통해 구현체를 분리하여 유연성을 확보합니다.

### 5. SOLID 원칙
객체지향 설계 원칙을 준수하여 코드 품질을 유지합니다.

## 아키텍처 다이어그램 (전체 개요)

```mermaid
graph TB
    subgraph "클라이언트"
        Browser[웹 브라우저]
    end

    subgraph "Presentation Layer"
        JSP[JSP Views]
        React[React Components]
        Controller[Controllers]
        AOP[AOP/Aspect]
    end

    subgraph "Business Layer"
        Service[Services]
        Security[Spring Security]
    end

    subgraph "Persistence Layer"
        DAO[DAO/Repository]
        QueryDSL[QueryDSL]
        JPA[Spring Data JPA]
    end

    subgraph "Domain Layer"
        Entity[JPA Entities]
    end

    subgraph "Infrastructure"
        MySQL[(MySQL)]
        S3[Amazon S3]
        Databricks[Databricks]
        Cache[Caffeine Cache]
    end

    subgraph "External Services"
        OAuth2[Google OAuth2]
        LDAP[LDAP]
        Slack[Slack]
        WebSocket[WebSocket Server]
    end

    Browser --> JSP
    Browser --> React
    JSP --> Controller
    React --> Controller
    Controller --> AOP
    AOP --> Service
    Service --> Security
    Service --> DAO
    DAO --> QueryDSL
    DAO --> JPA
    JPA --> Entity
    Entity --> MySQL
    Service --> S3
    Service --> Databricks
    Service --> Cache
    Security --> OAuth2
    Security --> LDAP
    Service --> Slack
    Service --> WebSocket

    style Browser fill:#e1f5ff
    style Controller fill:#4dabf7
    style Service fill:#51cf66
    style DAO fill:#ffd43b
    style Entity fill:#ff6b6b
    style MySQL fill:#4479a1,color:#fff
    style S3 fill:#ff9900,color:#fff
    style Databricks fill:#ff3621,color:#fff
```

## 관련 문서

- [프로젝트 개요](../overview/README.md)
- [기능 상세 문서](../features/README.md)

## 문서 정보

- **작성일**: 2026-01-11
- **버전**: 1.0
