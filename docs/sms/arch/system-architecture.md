# 전체 시스템 아키텍처

## 개요

Stage Management System은 **Spring Boot 기반의 웹 애플리케이션**으로, 게임 맵 관리 및 AI 자동 테스트를 위한 엔터프라이즈급 시스템입니다.

### 아키텍처 스타일
- **Layered Architecture** (계층형 아키텍처)
- **Monolithic Application** (모놀리식 애플리케이션)
- **MVC Pattern** (Model-View-Controller 패턴)

## 전체 시스템 구성도

```mermaid
C4Context
    title Stage Management System - 전체 시스템 컨텍스트

    Person(user, "사용자", "레벨 디자이너, 외주팀, 관리자")
    Person(gameServer, "게임 서버", "플레이 로그 전송")

    System(sms, "Stage Management System", "맵 관리 및 AI 테스트 시스템")

    System_Ext(s3, "Amazon S3", "이미지 저장소")
    System_Ext(rds, "AWS RDS", "MySQL 데이터베이스")
    System_Ext(databricks, "Databricks", "데이터 분석 플랫폼")
    System_Ext(oauth2, "Google OAuth2", "사용자 인증")
    System_Ext(ldap, "LDAP", "엔터프라이즈 인증")
    System_Ext(slack, "Slack", "알림 서비스")
    System_Ext(aiEngine, "AI Engine", "WebSocket 서버")

    Rel(user, sms, "사용", "HTTPS")
    Rel(gameServer, sms, "플레이 로그 전송", "REST API")
    Rel(sms, s3, "이미지 업로드/다운로드", "AWS SDK")
    Rel(sms, rds, "데이터 읽기/쓰기", "JDBC")
    Rel(sms, databricks, "통계 저장", "Databricks SDK")
    Rel(sms, oauth2, "사용자 인증", "OAuth2")
    Rel(sms, ldap, "조직 인증", "LDAP")
    Rel(sms, slack, "알림 전송", "Slack API")
    Rel(sms, aiEngine, "AI 테스트 제어", "WebSocket")
```

## 계층별 아키텍처

```mermaid
graph TB
    subgraph "Client Tier"
        Browser[웹 브라우저]
        Mobile[모바일 앱<br/>향후 지원]
    end

    subgraph "Web Tier - Presentation Layer"
        JSP[JSP Views<br/>Apache Tiles]
        React[React Components<br/>Webpack]
        Controller[Spring MVC Controllers<br/>REST API]
    end

    subgraph "Application Tier - Business Layer"
        AOP[AOP/Aspect<br/>횡단 관심사]
        Service[Service Layer<br/>비즈니스 로직]
        Security[Spring Security<br/>인증/권한]
    end

    subgraph "Persistence Tier - Data Layer"
        DAO[DAO/Repository<br/>Spring Data JPA]
        QueryDSL[QueryDSL<br/>동적 쿼리]
    end

    subgraph "Domain Tier"
        Entity[JPA Entities<br/>도메인 모델]
    end

    subgraph "Infrastructure Tier"
        Database[(MySQL 8.0<br/>AWS RDS)]
        FileStorage[Amazon S3<br/>파일 저장소]
        DataWarehouse[Databricks<br/>데이터 분석]
        Cache[Caffeine Cache<br/>로컬 캐시]
    end

    Browser --> JSP
    Browser --> React
    Mobile -.-> Controller
    JSP --> Controller
    React --> Controller
    Controller --> AOP
    AOP --> Service
    Service --> Security
    Service --> DAO
    DAO --> QueryDSL
    DAO --> Entity
    Entity --> Database
    Service --> FileStorage
    Service --> DataWarehouse
    Service --> Cache

    style Browser fill:#e1f5ff
    style Controller fill:#4dabf7
    style Service fill:#51cf66
    style DAO fill:#ffd43b
    style Entity fill:#ff6b6b
    style Database fill:#4479a1,color:#fff
    style FileStorage fill:#ff9900,color:#fff
    style DataWarehouse fill:#ff3621,color:#fff
```

## 기술 스택 레이어

### Presentation Layer (프레젠테이션 계층)

```
┌─────────────────────────────────────────┐
│         Client Side (클라이언트)         │
├─────────────────────────────────────────┤
│  - React (UI 컴포넌트)                   │
│  - Webpack (모듈 번들러)                 │
│  - JSP (서버 사이드 렌더링)              │
│  - Apache Tiles (레이아웃)               │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│      Server Side (서버 컨트롤러)         │
├─────────────────────────────────────────┤
│  - Spring MVC (웹 프레임워크)            │
│  - REST API (RESTful 서비스)            │
│  - AJAX API (비동기 요청)                │
│  - Exception Handler (예외 처리)        │
└─────────────────────────────────────────┘
```

### Business Layer (비즈니스 계층)

```
┌─────────────────────────────────────────┐
│          횡단 관심사 (AOP)               │
├─────────────────────────────────────────┤
│  - 인증/권한 체크                        │
│  - 페이지 뷰 로깅                        │
│  - 실행 시간 측정                        │
│  - 메뉴 설정                             │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│         비즈니스 로직 (Service)          │
├─────────────────────────────────────────┤
│  - AITestService (AI 테스트)            │
│  - StageListService (맵 저장소)         │
│  - PlayLogService (플레이 로그)         │
│  - ArchiveService (아카이브)            │
│  - WorkspaceService (워크스페이스)      │
│  - 등 13개 서비스                        │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│      보안 (Spring Security)              │
├─────────────────────────────────────────┤
│  - OAuth2 (Google 로그인)               │
│  - LDAP (엔터프라이즈 인증)             │
│  - 역할 기반 접근 제어 (RBAC)           │
│  - 세션 관리 (JDBC)                     │
└─────────────────────────────────────────┘
```

### Persistence Layer (영속성 계층)

```
┌─────────────────────────────────────────┐
│      데이터 접근 (DAO/Repository)        │
├─────────────────────────────────────────┤
│  - Spring Data JPA (기본 CRUD)          │
│  - JpaRepository (인터페이스)           │
│  - Custom Impl (커스텀 쿼리)            │
│  - QueryDSL (동적 쿼리)                 │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│         ORM (Hibernate)                  │
├─────────────────────────────────────────┤
│  - JPA 구현체                            │
│  - 엔티티 매핑                           │
│  - 영속성 컨텍스트                       │
│  - 1차 캐시                              │
└─────────────────────────────────────────┘
```

### Domain Layer (도메인 계층)

```
┌─────────────────────────────────────────┐
│       도메인 모델 (JPA Entity)           │
├─────────────────────────────────────────┤
│  - AITest, AITestSet, AITestStatistics  │
│  - StageList, StageTag                  │
│  - PlayLog, PlayLogClearStat            │
│  - User, UserAuthentication             │
│  - 등 약 60개 엔티티                     │
└─────────────────────────────────────────┘
```

### Infrastructure Layer (인프라 계층)

```
┌─────────────────────────────────────────┐
│          데이터베이스                    │
├─────────────────────────────────────────┤
│  - MySQL 8.0 (AWS RDS)                  │
│  - InnoDB 엔진                           │
│  - UTF-8 인코딩                          │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│          파일 저장소                     │
├─────────────────────────────────────────┤
│  - Amazon S3                             │
│  - 이미지 저장                           │
│  - 정적 리소스                           │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│        데이터 분석                       │
├─────────────────────────────────────────┤
│  - Databricks                            │
│  - AI 테스트 통계                        │
│  - 플레이 로그 분석                      │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│          캐시                            │
├─────────────────────────────────────────┤
│  - Caffeine (로컬 캐시)                 │
│  - TTL: 1시간                            │
│  - 최대 1000개 항목                      │
└─────────────────────────────────────────┘
```

## 배포 아키텍처

```mermaid
graph TB
    subgraph "사용자"
        User[웹 브라우저]
    end

    subgraph "AWS Cloud"
        subgraph "Application"
            ALB[Application Load Balancer]
            ECS1[ECS Container 1<br/>SMS Application]
            ECS2[ECS Container 2<br/>SMS Application]
        end

        subgraph "Database"
            RDS[(AWS RDS<br/>MySQL 8.0)]
            RDSReplica[(Read Replica)]
        end

        subgraph "Storage"
            S3[Amazon S3<br/>이미지/파일]
        end

        subgraph "Security"
            SecretsManager[AWS Secrets Manager<br/>비밀 정보]
        end
    end

    subgraph "External Services"
        Databricks[Databricks<br/>데이터 분석]
        OAuth2[Google OAuth2<br/>사용자 인증]
        LDAP[LDAP<br/>조직 인증]
        Slack[Slack<br/>알림]
        AIEngine[AI Engine<br/>WebSocket]
    end

    User --> ALB
    ALB --> ECS1
    ALB --> ECS2
    ECS1 --> RDS
    ECS2 --> RDS
    RDS --> RDSReplica
    ECS1 --> S3
    ECS2 --> S3
    ECS1 --> SecretsManager
    ECS2 --> SecretsManager
    ECS1 --> Databricks
    ECS2 --> Databricks
    ECS1 --> OAuth2
    ECS2 --> OAuth2
    ECS1 --> LDAP
    ECS2 --> LDAP
    ECS1 --> Slack
    ECS2 --> Slack
    ECS1 --> AIEngine
    ECS2 --> AIEngine

    style User fill:#e1f5ff
    style ALB fill:#ff9900,color:#fff
    style ECS1 fill:#ff9900,color:#fff
    style ECS2 fill:#ff9900,color:#fff
    style RDS fill:#527fff,color:#fff
    style RDSReplica fill:#527fff,color:#fff
    style S3 fill:#ff9900,color:#fff
    style SecretsManager fill:#dd344c,color:#fff
    style Databricks fill:#ff3621,color:#fff
```

### 배포 환경

| 환경 | 서버 수 | 데이터베이스 | 목적 |
|------|--------|--------------|------|
| **로컬** | 1 | 로컬 MySQL | 개발 |
| **개발** | 1-2 | AWS RDS (dev) | 개발 테스트 |
| **스테이징** | 2 | AWS RDS (staging) | 통합 테스트 |
| **프로덕션** | 2+ | AWS RDS (prod) + Read Replica | 운영 |

## 외부 서비스 연동

### 1. Amazon S3 (이미지 저장)

```mermaid
sequenceDiagram
    participant Client
    participant SMS
    participant S3

    Client->>SMS: 맵 이미지 업로드
    SMS->>SMS: FFmpeg로 WebP 변환
    SMS->>S3: 이미지 업로드
    S3-->>SMS: 업로드 완료 (URL)
    SMS-->>Client: 이미지 URL 반환
```

**연동 방식**:
- AWS SDK for Java
- IAM Role 기반 인증
- 버킷: `treenod-stage-warehouse`

### 2. Databricks (데이터 분석)

```mermaid
sequenceDiagram
    participant SMS
    participant Databricks

    SMS->>Databricks: SQL 쿼리 실행
    Databricks-->>SMS: Statement ID 반환
    loop 폴링
        SMS->>Databricks: 상태 확인
        Databricks-->>SMS: RUNNING/PENDING/COMPLETED
    end
    SMS->>Databricks: 결과 조회
    Databricks-->>SMS: 쿼리 결과 반환
```

**연동 방식**:
- Databricks SDK for Java (0.65.0)
- Personal Access Token 인증
- SQL Warehouse 활용

### 3. Google OAuth2 (사용자 인증)

```mermaid
sequenceDiagram
    participant User
    participant SMS
    participant Google

    User->>SMS: 로그인 버튼 클릭
    SMS->>Google: OAuth2 인증 요청
    User->>Google: 구글 계정 로그인
    Google-->>SMS: 인증 코드 반환
    SMS->>Google: Access Token 요청
    Google-->>SMS: Access Token 반환
    SMS->>Google: 사용자 정보 요청
    Google-->>SMS: 사용자 프로필 반환
    SMS-->>User: 로그인 완료
```

**연동 방식**:
- Spring Security OAuth2
- Client ID/Secret 기반 인증
- Scope: `userinfo.profile`, `userinfo.email`

### 4. LDAP (엔터프라이즈 인증)

```mermaid
sequenceDiagram
    participant User
    participant SMS
    participant LDAP

    User->>SMS: 조직 계정 로그인
    SMS->>LDAP: LDAP 바인드 요청
    LDAP-->>SMS: 인증 성공/실패
    alt 인증 성공
        SMS->>LDAP: 사용자 정보 조회
        LDAP-->>SMS: 사용자 속성 반환
        SMS-->>User: 로그인 완료
    else 인증 실패
        SMS-->>User: 로그인 실패
    end
```

**연동 방식**:
- Spring Security LDAP
- URL: `ldap://ldaps.treenod.com`
- Pattern: `cn={0},ou=Users,dc=treenod,dc=com`

### 5. Slack (알림)

```mermaid
sequenceDiagram
    participant Scheduler
    participant SMS
    participant Slack

    Scheduler->>SMS: AI 테스트 완료 체크 (매분 10초)
    SMS->>SMS: 완료된 테스트 조회
    loop 각 테스트
        SMS->>Slack: 알림 메시지 전송
        Slack-->>SMS: 전송 성공
    end
```

**연동 방식**:
- Slack API (Web API)
- Bot Token 인증
- 채널별 메시지 전송

### 6. WebSocket (AI Engine 제어)

```mermaid
sequenceDiagram
    participant SMS
    participant AIEngine

    SMS->>AIEngine: WebSocket 연결
    AIEngine-->>SMS: 연결 성공
    SMS->>AIEngine: AI 테스트 시작 명령
    loop 테스트 진행
        AIEngine-->>SMS: 실시간 플레이 데이터
        SMS->>SMS: 데이터베이스 저장
    end
    AIEngine-->>SMS: 테스트 완료
    SMS->>AIEngine: WebSocket 종료
```

**연동 방식**:
- Java-WebSocket 라이브러리 (1.5.3)
- URL: `ws://localhost:8888/sms`
- JSON 기반 메시지 전송

## 데이터 흐름

### 맵 저장 흐름

```mermaid
flowchart LR
    User[사용자] -->|1. 맵 업로드| Controller[StageAPIController]
    Controller -->|2. 비즈니스 로직| Service[StageListService]
    Service -->|3. 압축| Util[StageCompressUtil]
    Util -->|4. 저장| DAO[StageListDao]
    DAO -->|5. 영속화| Entity[StageList]
    Entity -->|6. 저장| DB[(MySQL)]
    Service -->|7. 이미지 업로드| S3[Amazon S3]
```

### AI 테스트 흐름

```mermaid
flowchart TB
    User[사용자] -->|1. 테스트 생성| Controller[AITestAjaxController]
    Controller -->|2. 비즈니스 로직| Service[AITestService]
    Service -->|3. 테스트 정보 저장| DB[(MySQL)]
    Service -->|4. 메타 정보 저장| Databricks[Databricks]

    Scheduler[Scheduler<br/>매분 30초] -->|5. 예약된 테스트 시작| Service
    Service -->|6. AI 엔진에 명령| WebSocket[WebSocket]
    WebSocket -->|7. 실시간 데이터| Service
    Service -->|8. 플레이 정보 저장| DB

    WebSocket -->|9. 테스트 완료| Service
    Service -->|10. 통계 저장| Databricks
    Service -->|11. 알림 전송| Slack[Slack]
```

## 보안 아키텍처

```mermaid
graph TB
    User[사용자] -->|HTTPS| WAF[Web Application Firewall]
    WAF --> ALB[Application Load Balancer]
    ALB --> App[Application]

    App --> Security[Spring Security]
    Security --> OAuth2[OAuth2<br/>Google]
    Security --> LDAP[LDAP<br/>조직 인증]
    Security --> Session[Session<br/>JDBC 저장]

    App --> Secrets[AWS Secrets Manager<br/>비밀 정보]
    App --> RDS[(AWS RDS<br/>암호화)]
    App --> S3[Amazon S3<br/>암호화]

    style WAF fill:#dd344c,color:#fff
    style Security fill:#dd344c,color:#fff
    style Secrets fill:#dd344c,color:#fff
```

### 보안 계층

1. **네트워크 보안**:
   - HTTPS 강제
   - WAF (웹 애플리케이션 방화벽)
   - Security Group (방화벽 규칙)

2. **애플리케이션 보안**:
   - Spring Security
   - OAuth2 인증
   - LDAP 인증
   - 역할 기반 접근 제어 (RBAC)

3. **데이터 보안**:
   - AWS Secrets Manager (비밀 정보 관리)
   - RDS 암호화 (저장 데이터 암호화)
   - S3 암호화 (객체 암호화)
   - 맵 데이터 암호화 옵션 (AES256)

4. **세션 보안**:
   - JDBC 기반 세션 저장
   - 24시간 타임아웃
   - CSRF 보호 (REST API 제외)

## 성능 최적화

### 캐싱 전략

```mermaid
graph LR
    Request[요청] --> Cache{캐시 존재?}
    Cache -->|Hit| Return[캐시 반환]
    Cache -->|Miss| DB[데이터베이스 조회]
    DB --> Store[캐시 저장]
    Store --> Return
```

**캐시 구성**:
- **Caffeine Cache**: 로컬 메모리 캐시
- **TTL**: 1시간
- **최대 크기**: 1000개 항목
- **캐시 대상**: 서비스 목록, 사용자 권한 등

### 데이터베이스 최적화

1. **인덱스 활용**:
   - 복합 인덱스 (service, fileName, version)
   - 커버링 인덱스

2. **쿼리 최적화**:
   - QueryDSL 동적 쿼리
   - Fetch Join (N+1 문제 해결)
   - Lazy Loading

3. **커넥션 풀**:
   - HikariCP
   - 최대 8개 커넥션

### 데이터 압축

```
맵 데이터 (XML) → GZip 압축 → 데이터베이스 저장
압축률: 약 10:1 (예: 10MB → 1MB)
```

## 확장성 (Scalability)

### 수평 확장 (Horizontal Scaling)

```mermaid
graph TB
    ALB[Load Balancer] --> App1[App Instance 1]
    ALB --> App2[App Instance 2]
    ALB --> App3[App Instance 3]

    App1 --> DB[(MySQL<br/>Read Replica)]
    App2 --> DB
    App3 --> DB

    App1 --> Cache1[Local Cache 1]
    App2 --> Cache2[Local Cache 2]
    App3 --> Cache3[Local Cache 3]

    Scheduler1[Scheduler 1<br/>ShedLock] --> App1
    Scheduler2[Scheduler 2<br/>ShedLock] --> App2
    Scheduler3[Scheduler 3<br/>ShedLock] --> App3
```

**수평 확장 지원**:
- 무상태(Stateless) REST API
- JDBC 기반 세션 저장 (공유)
- ShedLock (분산 스케줄링)
- 로드 밸런서 (ALB)

### 수직 확장 (Vertical Scaling)

- CPU/메모리 증설
- 데이터베이스 인스턴스 업그레이드
- S3/Databricks (무제한 확장)

## 모니터링 및 로깅

### 로깅 전략

```
로그 레벨:
- ERROR: 오류 발생 (알림 필요)
- WARN: 경고 (모니터링 필요)
- INFO: 주요 이벤트 (정상 흐름)
- DEBUG: 디버깅 정보 (개발 환경)
- TRACE: 상세 추적 (성능 분석)
```

**로그 저장**:
- 파일 로그: `/var/log/sms/`
- 로그 로테이션: 매일
- 보관 기간: 30일

### 모니터링 항목

1. **애플리케이션 메트릭**:
   - 요청 수, 응답 시간
   - 에러율
   - JVM 메모리 사용률

2. **데이터베이스 메트릭**:
   - 커넥션 풀 상태
   - 쿼리 실행 시간
   - 슬로우 쿼리

3. **인프라 메트릭**:
   - CPU/메모리 사용률
   - 디스크 I/O
   - 네트워크 대역폭

## 문서 정보

- **작성일**: 2026-01-11
- **버전**: 1.0
- **관련 문서**:
  - [레이어별 구조](./layer-structure.md)
  - [프로젝트 개요](../overview/README.md)
