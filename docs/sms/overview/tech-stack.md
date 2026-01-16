# 기술 스택

## 백엔드 프레임워크 및 라이브러리

### 핵심 프레임워크

#### Spring Framework
| 기술 | 버전 | 용도 |
|------|------|------|
| **Spring Boot** | 2.7.0 | 애플리케이션 프레임워크 |
| **Spring MVC** | 5.3.20 | 웹 MVC 프레임워크 |
| **Spring Security** | 5.7.1 | 인증 및 권한 관리 |
| **Spring Data JPA** | 2.7.0 | 데이터 접근 계층 |
| **Spring Session** | 2.7.0 | 세션 관리 (JDBC) |
| **Spring AOP** | 5.3.20 | 관점 지향 프로그래밍 |

#### ORM 및 데이터베이스
| 기술 | 버전 | 용도 |
|------|------|------|
| **Hibernate** | 5.4.16 | JPA 구현체 |
| **QueryDSL** | latest | 타입 안전 쿼리 작성 |
| **MySQL Connector** | 8.0.29 | MySQL 드라이버 |
| **HikariCP** | (포함) | 커넥션 풀 |

### 보안 및 인증

| 기술 | 버전 | 용도 |
|------|------|------|
| **Spring Security OAuth2** | 2.3.6 | OAuth2 인증 |
| **Google OAuth2** | - | Google 로그인 |
| **Spring Security LDAP** | 5.7.1 | LDAP 인증 |

### 클라우드 및 외부 통합

| 기술 | 버전 | 용도 |
|------|------|------|
| **AWS Secrets Manager** | 2.2.6 | 비밀 정보 관리 |
| **Databricks SDK** | 0.65.0 | 데이터 분석 쿼리 |
| **Java-WebSocket** | 1.5.3 | WebSocket 클라이언트 |
| **Slack API** | - | 알림 전송 |

### 스케줄링 및 캐싱

| 기술 | 버전 | 용도 |
|------|------|------|
| **ShedLock** | 4.48.0 | 분산 스케줄링 락 |
| **Caffeine** | 2.9.3 | 로컬 캐시 |

### 유틸리티 라이브러리

| 기술 | 버전 | 용도 |
|------|------|------|
| **Lombok** | 1.18.24 | 보일러플레이트 코드 제거 |
| **Guava** | 19.0 | Google 유틸리티 |
| **Apache Commons Lang3** | 3.5 | 유틸리티 함수 |
| **Jackson** | 2.13.3 | JSON 직렬화/역직렬화 |
| **FFmpeg** | 0.8.0 | 이미지 변환 (WebP) |

## 프론트엔드 기술

### 뷰 템플릿

| 기술 | 버전 | 용도 |
|------|------|------|
| **JSP** | 2.3 | 서버 사이드 렌더링 |
| **Apache Tiles** | 3.0 | 페이지 레이아웃 관리 |

### JavaScript 프레임워크

| 기술 | 버전 | 용도 |
|------|------|------|
| **React** | - | UI 컴포넌트 |
| **Webpack** | - | 모듈 번들러 |
| **Webpack Dev Server** | - | 개발 서버 |

### 코드 품질

| 기술 | 버전 | 용도 |
|------|------|------|
| **ESLint** | 8.23.1 | JavaScript 린팅 |
| **Husky** | 8.0.1 | Git 훅 관리 |
| **lint-staged** | 13.0.3 | Pre-commit 린팅 |

## 데이터베이스 및 스토리지

### 관계형 데이터베이스

```
MySQL 8.0.29 (AWS RDS)
├─ 엔진: InnoDB
├─ 인코딩: UTF-8
├─ 세션 저장: JDBC (SPRING_SESSION 테이블)
└─ 트랜잭션: ACID 보장
```

**주요 테이블**:
- `stage_list`: 맵 파일 저장 (LONGBLOB, 최대 1GB)
- `ai_test`: AI 테스트 정보
- `play_log`: 플레이 로그
- `user`: 사용자 정보
- `shedlock`: 스케줄러 락

### 객체 스토리지

```
Amazon S3
├─ 맵 이미지: treenod-stage-warehouse
├─ 검색 옵션 이미지: static.analytic.treenod.com
└─ 기타 파일: treenod-sms-new
```

### 데이터 웨어하우스

```
Databricks
├─ AI 테스트 통계 저장
├─ 플레이 로그 분석
└─ 머신러닝 모델 학습
```

## 빌드 및 배포

### 빌드 도구

| 기술 | 버전 | 용도 |
|------|------|------|
| **Gradle** | 7.x | 빌드 자동화 |
| **Gradle Minify** | 1.1.1 | JS/CSS 최소화 |

### 컨테이너

| 기술 | 버전 | 용도 |
|------|------|------|
| **Docker** | - | 컨테이너화 |
| **OpenJDK** | 11-jre-slim | 런타임 이미지 |

## 개발 도구

### 버전 관리

```
Git
├─ Repository: (내부 저장소)
├─ Branch Strategy: Git Flow
└─ Commit Convention: [#TICKET-ID] 메시지
```

### IDE 지원

```
IntelliJ IDEA (권장)
├─ Lombok Plugin
├─ Spring Boot Plugin
└─ Gradle Integration

Eclipse
├─ Lombok 설치 필요
└─ Gradle Plugin
```

## 기술 스택 다이어그램

```mermaid
graph TB
    subgraph "클라이언트"
        Browser[웹 브라우저]
    end

    subgraph "프론트엔드"
        React[React Components]
        JSP[JSP Views]
        Tiles[Apache Tiles]
        Webpack[Webpack]
    end

    subgraph "백엔드 - Presentation"
        Controller[Spring MVC Controllers]
        AOP[AOP/Aspect]
    end

    subgraph "백엔드 - Business"
        Service[Service Layer]
        Security[Spring Security]
    end

    subgraph "백엔드 - Data"
        DAO[DAO/Repository]
        QueryDSL[QueryDSL]
        JPA[Spring Data JPA]
        Hibernate[Hibernate ORM]
    end

    subgraph "데이터 저장소"
        MySQL[(MySQL 8.0)]
        S3[Amazon S3]
        Databricks[Databricks]
    end

    subgraph "외부 서비스"
        OAuth2[Google OAuth2]
        LDAP[LDAP]
        Slack[Slack API]
        WebSocket[WebSocket Server]
    end

    Browser --> React
    Browser --> JSP
    React --> Webpack
    JSP --> Tiles
    React --> Controller
    JSP --> Controller
    Controller --> AOP
    AOP --> Service
    Service --> Security
    Service --> DAO
    DAO --> QueryDSL
    DAO --> JPA
    JPA --> Hibernate
    Hibernate --> MySQL
    Service --> S3
    Service --> Databricks
    Security --> OAuth2
    Security --> LDAP
    Service --> Slack
    Service --> WebSocket

    style Browser fill:#e1f5ff
    style MySQL fill:#4479a1,color:#fff
    style S3 fill:#ff9900,color:#fff
    style Databricks fill:#ff3621,color:#fff
```

## 의존성 요약

### 총 의존성 수
- **Gradle 의존성**: 94개
- **Java 소스 파일**: 315개

### 주요 Spring Boot Starters

```gradle
dependencies {
    // Spring Boot Starters
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-security'
    implementation 'org.springframework.boot:spring-boot-starter-tomcat'

    // Spring Security
    implementation 'org.springframework.security:spring-security-oauth2-client'
    implementation 'org.springframework.security:spring-security-ldap'

    // Session
    implementation 'org.springframework.session:spring-session-jdbc'

    // ORM
    implementation 'org.hibernate:hibernate-core:5.4.16.Final'
    implementation 'com.querydsl:querydsl-jpa'

    // Database
    runtimeOnly 'mysql:mysql-connector-java:8.0.29'

    // Cloud
    implementation 'org.springframework.cloud:spring-cloud-starter-aws-secrets-manager-config'
    implementation 'com.databricks:databricks-sdk-java:0.65.0'

    // Utilities
    compileOnly 'org.projectlombok:lombok:1.18.24'
    annotationProcessor 'org.projectlombok:lombok:1.18.24'
    implementation 'com.google.guava:guava:19.0'
    implementation 'org.apache.commons:commons-lang3:3.5'

    // WebSocket
    implementation 'org.java-websocket:Java-WebSocket:1.5.3'

    // Scheduling
    implementation 'net.javacrumbs.shedlock:shedlock-spring:4.48.0'
    implementation 'net.javacrumbs.shedlock:shedlock-provider-jdbc-template:4.48.0'

    // Cache
    implementation 'com.github.ben-manes.caffeine:caffeine:2.9.3'

    // FFmpeg
    implementation 'net.bramp.ffmpeg:ffmpeg:0.8.0'
}
```

## 버전 업그레이드 권장 사항

| 항목 | 현재 버전 | 권장 버전 | 이유 |
|------|----------|-----------|------|
| Java | 8 | 11 또는 17 | 보안 패치 및 성능 개선 |
| Spring Boot | 2.7.0 | 3.0+ | 최신 기능 및 보안 |
| MySQL Connector | 8.0.29 | 8.0.latest | 버그 수정 |
| Guava | 19.0 | 32.0+ | 매우 오래된 버전 |
| Commons Lang3 | 3.5 | 3.14+ | 새 유틸리티 함수 |

## 문서 정보

- **작성일**: 2026-01-11
- **버전**: 1.0
- **관련 문서**:
  - [프로젝트 정보](./project-info.md)
  - [아키텍처](../arch/README.md)
