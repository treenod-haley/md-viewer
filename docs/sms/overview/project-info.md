# 프로젝트 정보

## 기본 정보

| 항목 | 내용 |
|------|------|
| **프로젝트명** | Stage Management System (SMS) |
| **버전** | 2.47.1 |
| **조직** | Treenod |
| **Group ID** | com.treenod |
| **Artifact ID** | sms |
| **Java 버전** | 1.8 (OpenJDK 11 호환) |
| **Spring Boot 버전** | 2.7.0 |

## 프로젝트 목적

Stage Management System은 **게임 레벨 디자인팀에서 제작한 맵(스테이지)을 관리하는 도구**입니다.

### 주요 목표

1. **맵 버전 관리**
   - 게임 맵 파일의 버전별 저장 및 조회
   - 히스토리 추적 및 변경 이력 관리

2. **AI 자동 테스트**
   - 제작된 맵을 AI가 자동으로 플레이
   - 클리어율, 난이도 등 통계 자동 수집
   - 테스트 결과 분석 및 리포팅

3. **플레이 로그 분석**
   - 실제 유저의 플레이 데이터 수집
   - 맵별 통계 및 난이도 분석
   - 데이터 기반 맵 개선

4. **협업 도구**
   - 팀 간 맵 공유 및 관리
   - 권한 기반 접근 제어
   - 아카이브 및 배포 관리

## 시스템 특징

### 엔터프라이즈급 구조
- 명확한 계층 분리 (Controller → Service → DAO → Entity)
- Spring Security 기반 보안
- 트랜잭션 관리 및 예외 처리

### 실시간 처리
- WebSocket 기반 AI 테스트 제어
- 실시간 테스트 진행 상황 모니터링
- 자동 재시도 메커니즘

### 클라우드 기반
- AWS RDS (MySQL 데이터베이스)
- AWS S3 (이미지 및 파일 저장)
- Databricks (데이터 분석)

### 확장 가능
- 모듈식 설계
- 수평 확장 가능 (ShedLock)
- API 기반 외부 연동

## 개발 환경

### 로컬 개발 요구사항

```bash
# Java
OpenJDK 8 or 11

# Node.js
Node.js LTS (via nvm)

# FFmpeg
FFmpeg (이미지 변환용)

# Gradle
Gradle 7.x (Wrapper 포함)
```

### IDE 설정

#### IntelliJ IDEA (권장)
1. **Active Profile**: `dev`
2. **Build > Compiler**: "Build project automatically" 체크
3. **Registry**: "compiler.automake.allow.when.app.running" 체크
4. **Lombok Plugin** 설치

#### Eclipse
1. Lombok 설치 필요
2. Gradle 플러그인 활성화

### 로컬 실행 방법

```bash
# 1. 프로젝트 클론
git clone <repository-url>
cd stage-management-system

# 2. 프론트엔드 의존성 설치
nvm install --lts
nvm use --lts
npm install

# 3. 백엔드 빌드
./gradlew clean build

# 4. 애플리케이션 실행
./gradlew bootRun

# 또는 IDE에서 SmsApplication.java 실행
```

### 프론트엔드 개발 모드

```bash
# Webpack Dev Server 실행
npm run dev

# 포트: 3000 (기본)
# 백엔드 프록시: localhost:8080
```

## 배포 환경

### 배포 방식

**Docker 컨테이너 기반**

```dockerfile
# Dockerfile
FROM openjdk:11-jre-slim
COPY build/libs/sms-2.47.1-BOOT.war app.war
ENTRYPOINT ["java", "-jar", "app.war"]
```

### 배포 플로우

```
1. 코드 커밋 및 푸시
   └─> Git Repository

2. 빌드
   └─> Gradle: ./gradlew clean bootWar
   └─> JavaScript/CSS 최소화
   └─> WAR 파일 생성

3. Docker 이미지 빌드
   └─> docker build -t sms:2.47.1 .

4. 컨테이너 배포
   └─> AWS ECS/EKS 또는 EC2
```

### 환경별 설정

| 환경 | 프로파일 | 데이터베이스 | 설명 |
|------|---------|--------------|------|
| **로컬** | `local` | 로컬 MySQL | 개발자 로컬 환경 |
| **개발** | `dev` | AWS RDS (dev) | 개발 서버 |
| **스테이징** | `staging` | AWS RDS (staging) | 테스트 서버 |
| **프로덕션** | `prod` | AWS RDS (prod) | 운영 서버 |

### 외부 의존성

#### 필수 서비스
- **MySQL 8.0**: 메인 데이터베이스
- **AWS S3**: 이미지 및 파일 저장소
- **Databricks**: 데이터 분석 플랫폼

#### 선택 서비스
- **Google OAuth2**: 사용자 인증 (선택)
- **LDAP**: 엔터프라이즈 인증 (선택)
- **Slack**: 알림 전송 (선택)

## 주요 URL

### 애플리케이션

```
로컬: http://localhost:8080
개발: https://sms-dev.treenod.com (예시)
운영: https://sms.treenod.com (예시)
```

### 주요 페이지

```
메인 페이지:        /
로그인:             /login
AI 테스트:          /aiTest/{service}
맵 저장소:          /stageStorage/{service}
플레이 로그:        /playLog/{service}
아카이브:           /archive/{service}
워크스페이스:       /workspace/mapManagement
```

### API 엔드포인트

```
맵 로드:      GET  /api/stage/load
맵 저장:      POST /api/stage/save
AI 테스트:    POST /api/aiTest/create
통계 조회:    GET  /api/playLog/search
```

## 문서 정보

- **작성일**: 2026-01-11
- **버전**: 1.0
- **관련 문서**:
  - [기술 스택](./tech-stack.md)
  - [디렉토리 구조](./directory-structure.md)
  - [아키텍처](../arch/README.md)
