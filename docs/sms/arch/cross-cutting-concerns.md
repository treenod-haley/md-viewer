# 횡단 관심사 (Cross-Cutting Concerns)

## 개요

횡단 관심사는 **여러 계층에 걸쳐 공통적으로 적용되는 기능**을 의미합니다.

## AOP (Aspect-Oriented Programming)

### ControllerAOP

**파일**: `com.treenod.sms.aop.ControllerAOP.java`

**주요 기능**:

#### 1. @CheckAPIAuthentication
```java
@Around("@annotation(CheckAPIAuthentication)")
public Object checkAPIAuthentication(ProceedingJoinPoint joinPoint) throws Throwable {
    String authKey = request.getHeader("Auth-Key");
    String service = request.getParameter("service");

    ServiceList serviceList = serviceListService.getService(service);

    if (!authKey.equals(serviceList.getApiAuthKey())) {
        throw new APINotAuthenticatedException();
    }

    return joinPoint.proceed();
}
```

#### 2. @MenuSetting
사용자 역할별 메뉴 생성

#### 3. @PageViewLogging
페이지 조회 로그 기록

#### 4. @CheckPageAccessAuthority
페이지 접근 권한 검증

#### 5. @CheckExecutionTime
메서드 실행 시간 측정

## 역할 기반 접근 제어 (RBAC)

### 역할 정의

| 역할 | 설명 |
|------|------|
| ADMIN | 관리자 (모든 권한) |
| LEVEL_DESIGN | 레벨 디자이너 |
| OUTSOURCING | 외주팀 (제한된 권한) |
| USER | 일반 사용자 |

### 역할별 메뉴

```java
if (isAdmin) {
    menu.add("Admin");
}
if (isLevelDesign || isOutsourcing) {
    menu.add("Workspace");
}
// 모든 사용자
menu.add("AI Test");
menu.add("Stage Storage");
menu.add("Play Log");
```

## 인증 및 권한

### 1. OAuth2 (Google)
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http.oauth2Login()
            .successHandler(customSuccessHandler);
        return http.build();
    }
}
```

### 2. LDAP
```java
auth.ldapAuthentication()
    .userSearchBase("ou=Users")
    .contextSource()
    .url("ldap://ldaps.treenod.com");
```

## 로깅

### Logback 설정

```xml
<configuration>
    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>/var/log/sms/app.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>/var/log/sms/app.%d{yyyy-MM-dd}.log</fileNamePattern>
            <maxHistory>30</maxHistory>
        </rollingPolicy>
    </appender>
</configuration>
```

## 문서 정보

- **작성일**: 2026-01-11
- **버전**: 1.0
- **관련 문서**:
  - [레이어별 구조](./layer-structure.md)
  - [컨트롤러 계층](./controller-layer.md)
