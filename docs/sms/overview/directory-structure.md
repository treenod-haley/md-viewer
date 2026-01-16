# 디렉토리 구조

## 전체 프로젝트 구조

```
stage-management-system/
├── src/
│   ├── main/
│   │   ├── java/com/treenod/sms/          # Java 소스 코드
│   │   ├── resources/                      # 설정 파일 및 리소스
│   │   └── webapp/                         # 웹 리소스 (JSP, JS, CSS)
│   └── test/java/                          # 테스트 코드
├── build/                                   # 빌드 산출물 (자동 생성)
├── gradle/                                  # Gradle Wrapper
├── doc/                                     # 프로젝트 문서 (이 문서)
├── build.gradle                            # Gradle 빌드 설정
├── settings.gradle                         # Gradle 프로젝트 설정
├── Dockerfile                              # Docker 이미지 빌드
├── package.json                            # Node.js 의존성
├── .gitignore                              # Git 제외 파일
└── README.md                               # 프로젝트 README
```

## Java 소스 코드 구조

### 패키지 구조

```
src/main/java/com/treenod/sms/
├── config/                     (7개 파일)
│   ├── AwsSecretsManagerConfig.java        # AWS Secrets Manager 설정
│   ├── CacheConfig.java                    # Caffeine 캐시 설정
│   ├── DatasourceConfig.java               # 데이터소스 설정
│   ├── QuerydslConfig.java                 # QueryDSL 설정
│   ├── SchedulingConfig.java               # 스케줄링 설정
│   ├── SecurityConfig.java                 # Spring Security 설정
│   └── TilesConfig.java                    # Apache Tiles 설정
│
├── controller/                 (17개 파일)
│   ├── ajax/                               # AJAX 요청 처리
│   │   ├── AITestAjaxController.java
│   │   ├── ArchiveAjaxController.java
│   │   ├── ClearRatePredictModelAjaxController.java
│   │   ├── MapHistoryAjaxController.java
│   │   ├── PlayLogAjaxController.java
│   │   └── WorkspaceAjaxController.java
│   ├── api/                                # REST API
│   │   ├── AdminAPIController.java
│   │   ├── AITestAPIController.java
│   │   ├── PlayLogAPIController.java
│   │   ├── ReplayAPIController.java
│   │   └── StageAPIController.java
│   ├── DefaultController.java              # 페이지 라우팅
│   └── ExceptionController.java            # 예외 처리
│
├── service/                    (13개 인터페이스)
│   ├── AITestService.java
│   ├── ArchiveService.java
│   ├── MapHistoryService.java
│   ├── PlayLogService.java
│   ├── ReplayService.java
│   ├── StageListService.java
│   ├── WorkspaceService.java
│   └── ... (기타 서비스)
│
├── service/impl/               (13개 구현체)
│   ├── AITestServiceImpl.java
│   ├── ArchiveServiceImpl.java
│   ├── MapHistoryServiceImpl.java
│   ├── PlayLogServiceImpl.java
│   ├── ReplayServiceImpl.java
│   ├── StageListServiceImpl.java
│   ├── WorkspaceServiceImpl.java
│   └── ... (기타 구현체)
│
├── dao/                        (57개 DAO 클래스)
│   ├── AITestDao.java                      # JpaRepository 인터페이스
│   ├── AITestDaoImpl.java                  # Custom 쿼리 구현
│   ├── AITestSetDaoImpl.java
│   ├── StageListDao.java
│   ├── StageListDaoImpl.java
│   └── ... (기타 DAO)
│
├── domain/                     (약 60개 Entity)
│   ├── AITest.java                         # AI 테스트 엔티티
│   ├── AITestSet.java
│   ├── AITestStatistics.java
│   ├── StageList.java                      # 맵 저장소 엔티티
│   ├── PlayLog.java                        # 플레이 로그 엔티티
│   ├── User.java                           # 사용자 엔티티
│   └── ... (기타 도메인)
│
├── pojo/                       (다양한 DTO 및 POJO)
│   ├── aitest/                             # AI 테스트 관련 DTO
│   ├── archive/                            # 아카이브 관련 DTO
│   ├── playlog/                            # 플레이 로그 관련 DTO
│   ├── stage/                              # 맵 관련 DTO
│   ├── workspace/                          # 워크스페이스 관련 DTO
│   └── common/                             # 공통 DTO
│
├── utils/                      (15개 유틸리티)
│   ├── AES256Util.java                     # 암호화 유틸
│   ├── ApiKeyUtil.java                     # API 키 유틸
│   ├── CustomResponseEntityUtil.java       # HTTP 응답 유틸
│   ├── DatabricksUtil.java                 # Databricks 연동
│   ├── FFmpegUtil.java                     # FFmpeg 이미지 변환
│   ├── SlackUtil.java                      # Slack 알림
│   ├── StageCompressUtil.java              # 맵 데이터 압축
│   ├── UserUtil.java                       # 사용자 정보 조회
│   └── ... (기타 유틸리티)
│
├── aop/                        (1개 AOP 클래스)
│   └── ControllerAOP.java                  # 컨트롤러 AOP (인증, 권한 등)
│
├── scheduler/                  (1개 스케줄러)
│   └── AITestScheduler.java                # AI 테스트 자동화 작업
│
├── annotation/                             # 커스텀 어노테이션
│   ├── CheckAPIAuthentication.java         # API 인증 체크
│   ├── CheckExecutionTime.java             # 실행 시간 측정
│   ├── CheckPageAccessAuthority.java       # 페이지 권한 체크
│   ├── MenuSetting.java                    # 메뉴 설정
│   └── PageViewLogging.java                # 페이지 조회 로그
│
├── oauth2/                                 # OAuth2 인증
│   ├── CustomOAuth2UserService.java
│   └── OAuth2AuthenticationSuccessHandler.java
│
├── security/                               # 보안 관련
│   ├── CustomAuthenticationProvider.java
│   └── UserDetailsServiceImpl.java
│
├── constants/                              # 상수 정의
│   ├── AITestConstants.java
│   ├── ArchiveConstants.java
│   ├── CommonConstants.java
│   └── ... (기타 상수)
│
├── exception/                  (2개 예외 클래스)
│   ├── APINotAuthenticatedException.java
│   └── PermissionDeniedException.java
│
└── SmsApplication.java                     # Spring Boot 메인 클래스
```

### 계층별 파일 개수

| 계층 | 파일 수 | 설명 |
|------|--------|------|
| **Config** | 7개 | Spring Boot 설정 클래스 |
| **Controller** | 17개 | REST API 및 페이지 컨트롤러 |
| **Service** | 26개 | 비즈니스 로직 (인터페이스 + 구현) |
| **DAO** | 57개 | 데이터 접근 계층 |
| **Domain** | ~60개 | JPA Entity |
| **POJO/DTO** | 다수 | 데이터 전송 객체 |
| **Utils** | 15개 | 유틸리티 클래스 |
| **AOP** | 1개 | 관점 지향 프로그래밍 |
| **Scheduler** | 1개 | 스케줄러 |
| **기타** | 다수 | 어노테이션, 예외, 보안 등 |

**총 Java 파일 수**: 약 **315개**

## 리소스 구조

```
src/main/resources/
├── application.properties              # 메인 설정 파일
├── bootstrap.properties                # Bootstrap 설정
├── bootstrap-dev.properties            # 개발 환경 설정
├── bootstrap-prod.properties           # 운영 환경 설정
├── bootstrap-staging.properties        # 스테이징 환경 설정
├── logback.xml                         # 로깅 설정
└── static/                             # 정적 리소스 (이미지, 폰트 등)
```

### 주요 설정 파일

| 파일 | 용도 |
|------|------|
| **application.properties** | 애플리케이션 전역 설정 |
| **bootstrap.properties** | Spring Cloud Config 설정 |
| **bootstrap-*.properties** | 환경별 설정 (dev, staging, prod) |
| **logback.xml** | 로그 출력 설정 |

## 웹 리소스 구조

```
src/main/webapp/WEB-INF/
├── views/                              # JSP 뷰 파일 (약 18개)
│   ├── aiTest.jsp                      # AI 테스트 페이지
│   ├── stageStorage.jsp                # 맵 저장소 페이지
│   ├── playLog.jsp                     # 플레이 로그 페이지
│   ├── archive.jsp                     # 아카이브 페이지
│   ├── workspace/
│   │   ├── mapManagement.jsp           # 맵 관리
│   │   ├── statistics.jsp              # 통계
│   │   └── constitution.jsp            # 구성 정보
│   └── ... (기타 페이지)
│
├── resources/                          # 정적 리소스
│   ├── scripts/                        # JavaScript
│   │   ├── common/                     # 공통 스크립트
│   │   ├── aiTest/                     # AI 테스트 관련
│   │   ├── stageStorage/               # 맵 저장소 관련
│   │   └── ... (기타)
│   ├── styles/                         # CSS
│   │   ├── common.css
│   │   ├── aiTest.css
│   │   └── ... (기타)
│   └── images/                         # 이미지
│
└── tiles/                              # Tiles 레이아웃
    ├── layouts/                        # 레이아웃 템플릿
    │   ├── default.jsp                 # 기본 레이아웃
    │   └── simple.jsp                  # 간단한 레이아웃
    └── tiles.xml                       # Tiles 설정
```

## 테스트 코드 구조

```
src/test/java/com/treenod/sms/
├── service/                            # 서비스 테스트
│   ├── AITestServiceTest.java
│   ├── StageListServiceTest.java
│   └── ... (기타 테스트)
├── controller/                         # 컨트롤러 테스트
│   └── StageAPIControllerTest.java
└── util/                               # 유틸리티 테스트
    ├── StageCompressUtilTest.java
    └── ... (기타 테스트)
```

**총 테스트 파일 수**: 약 **10개**

## 빌드 산출물 구조

```
build/
├── classes/                            # 컴파일된 클래스 파일
│   └── java/main/com/treenod/sms/
├── resources/                          # 처리된 리소스
│   ├── main/
│   ├── scripts/                        # 최소화된 JavaScript
│   └── styles/                         # 최소화된 CSS
├── libs/                               # 빌드된 WAR 파일
│   └── sms-2.47.1-BOOT.war
└── tmp/                                # 임시 파일
```

### 빌드 프로세스

```
1. Java 컴파일
   └─> build/classes/java/main/

2. JavaScript 최소화
   └─> src/main/webapp/WEB-INF/resources/scripts/
   └─> build/resources/scripts/

3. CSS 최소화
   └─> src/main/webapp/WEB-INF/resources/styles/
   └─> build/resources/styles/

4. WAR 패키징
   └─> build/libs/sms-2.47.1-BOOT.war
```

## Node.js 구조

```
프로젝트 루트/
├── node_modules/                       # npm 의존성 (자동 생성)
├── package.json                        # Node.js 설정
├── package-lock.json                   # 의존성 잠금 파일
├── .eslintrc.js                        # ESLint 설정
├── .husky/                             # Git 훅
│   └── pre-commit                      # Pre-commit 훅
└── webpack.config.js                   # Webpack 설정 (있다면)
```

## 문서 구조 (doc/)

```
doc/
├── overview/                           # 프로젝트 개요
│   ├── README.md                       # 개요 목차
│   ├── project-info.md                 # 프로젝트 정보
│   ├── tech-stack.md                   # 기술 스택
│   ├── directory-structure.md          # 디렉토리 구조 (이 문서)
│   └── features.md                     # 기능 목록
│
├── arch/                               # 아키텍처
│   ├── README.md                       # 아키텍처 개요
│   ├── system-architecture.md          # 전체 시스템 아키텍처
│   ├── layer-structure.md              # 레이어별 구조
│   ├── controller-layer.md             # 컨트롤러 계층
│   ├── service-layer.md                # 서비스 계층
│   ├── dao-layer.md                    # DAO 계층
│   └── domain-layer.md                 # 도메인 계층
│
└── features/                           # 기능별 상세
    ├── README.md                       # 기능 목록
    ├── ai-test/                        # AI 테스트 기능
    │   ├── README.md
    │   ├── class-diagram.md
    │   ├── sequence-diagram.md
    │   └── process-flow.md
    ├── stage-storage/                  # 맵 저장소 기능
    │   ├── README.md
    │   ├── class-diagram.md
    │   ├── sequence-diagram.md
    │   └── process-flow.md
    └── ... (기타 기능별 폴더)
```

## 디렉토리 네이밍 규칙

### Java 패키지
- **소문자** 사용
- **복수형** 사용 (예: controllers, services, utils)
- **명확한 의미** 전달 (예: oauth2, scheduler)

### JSP 뷰 파일
- **camelCase** 사용
- **명확한 페이지명** (예: aiTest.jsp, stageStorage.jsp)

### JavaScript/CSS
- **camelCase** 사용 (JS)
- **kebab-case** 사용 (CSS 클래스)

### 설정 파일
- **kebab-case** 사용 (예: bootstrap-dev.properties)

## 주요 디렉토리 설명

### `/src/main/java/com/treenod/sms/`
프로젝트의 **핵심 Java 소스 코드**가 위치한 디렉토리입니다.

**주요 하위 디렉토리**:
- `config/`: Spring Boot 설정 클래스
- `controller/`: REST API 및 웹 페이지 컨트롤러
- `service/`: 비즈니스 로직
- `dao/`: 데이터 접근 계층
- `domain/`: JPA Entity
- `utils/`: 유틸리티 클래스

### `/src/main/resources/`
**설정 파일 및 정적 리소스**가 위치한 디렉토리입니다.

**주요 파일**:
- `application.properties`: 애플리케이션 설정
- `bootstrap*.properties`: 환경별 설정

### `/src/main/webapp/WEB-INF/`
**웹 리소스 (JSP, JS, CSS)**가 위치한 디렉토리입니다.

**주요 하위 디렉토리**:
- `views/`: JSP 뷰 파일
- `resources/`: JavaScript, CSS, 이미지
- `tiles/`: Apache Tiles 레이아웃

### `/src/test/java/`
**테스트 코드**가 위치한 디렉토리입니다.

### `/build/`
**빌드 산출물**이 위치한 디렉토리입니다 (자동 생성).

### `/doc/`
**프로젝트 문서**가 위치한 디렉토리입니다 (이 문서).

## 파일 탐색 팁

### 특정 기능 찾기

1. **컨트롤러 찾기**:
   ```
   /src/main/java/com/treenod/sms/controller/
   - REST API: /api/ 폴더
   - AJAX: /ajax/ 폴더
   ```

2. **서비스 로직 찾기**:
   ```
   /src/main/java/com/treenod/sms/service/impl/
   - 예: AITestServiceImpl.java
   ```

3. **데이터베이스 쿼리 찾기**:
   ```
   /src/main/java/com/treenod/sms/dao/
   - JpaRepository: *Dao.java
   - Custom 쿼리: *DaoImpl.java
   ```

4. **페이지 뷰 찾기**:
   ```
   /src/main/webapp/WEB-INF/views/
   - 예: aiTest.jsp, stageStorage.jsp
   ```

5. **JavaScript 찾기**:
   ```
   /src/main/webapp/WEB-INF/resources/scripts/
   - 기능별 폴더로 구성
   ```

## 문서 정보

- **작성일**: 2026-01-11
- **버전**: 1.0
- **관련 문서**:
  - [프로젝트 정보](./project-info.md)
  - [기술 스택](./tech-stack.md)
  - [아키텍처](../arch/README.md)
