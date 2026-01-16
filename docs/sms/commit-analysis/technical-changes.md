# 기술적 변경 (명확)

## 개요

기술적 맥락에 의해 변경된 것으로 사유가 명확한 커밋 목록입니다.

---

## 1. 라이브러리 및 의존성 업데이트

### Docker 이미지 업데이트

#### 커밋: `7673ef83` (2025-11-17)
```
[#DATAANAL-8440] openjdk:8-jre 지원종료로 도커 이미지 수정
```

**변경 내용**: `Dockerfile`
- openjdk:8-jre → openjdk:11-jre-slim

**사유**: OpenJDK 8 지원 종료 (EOL)

**영향**: 런타임 환경 변경, 호환성 테스트 필요

---

### 버전 업그레이드 (10건)

| 커밋 | 날짜 | 변경 내용 |
|------|------|----------|
| `0e9ba0a5` | 2025-11-17 | version up : 2.47.0 → 2.47.1 |
| `e8454ca5` | 2025-10-14 | version up : 2.46.0 → 2.47.0 |
| `0933788c` | 2025-08-27 | version up : 2.45.0 → 2.46.0 |
| `9cec3aa4` | 2025-08-11 | version up : 2.44.0 → 2.45.0 |
| `c4edbef4` | 2025-07-18 | version up : 2.43.0 → 2.44.0 |
| `b568df31` | 2025-06-17 | version up : 2.42.0 → 2.43.0 |
| `3b1d7c53` | 2025-05-27 | version up : 2.41.0 → 2.42.0 |
| `ab2f00ea` | 2025-05-13 | version up : 2.40.1 → 2.41.0 |
| `5117af5a` | 2025-05-07 | version up : 2.40.0 → 2.40.1 |
| `d80797a3` | 2025-04-08 | version up : 2.39.0 → 2.40.0 |

---

## 2. 버그 수정 및 예외 처리

### NullPointerException 수정 (2건)

#### 커밋: `b085536d` (2025-06-17)
```
stage load 시 null pointer 터지는 부분 예외 처리 추가
```

**변경 내용**: 예외 처리 추가

**사유**: NPE 발생 방지

**참고**: 근본 원인 확인 필요 (needs-clarification.md 참조)

---

#### 커밋: `d8df94cf` (2025-05-30)
```
stage load 시 null pointer 터지는 부분 처리
```

**변경 내용**: Null 체크 추가

---

### Databricks 응답 처리

#### 커밋: `aa23b90c` (2025-11-21)
```
[#DATAANAL-8440] 데이터브릭스 응답 상태가 RUNNING이거나 PENDING인 경우 성공으로 처리
```

**변경 내용**: `AITestServiceImpl.java` (7줄 추가)

**사유**:
- Databricks API 호출 시 RUNNING/PENDING 상태도 성공으로 간주
- 기존에는 SUCCEEDED만 성공으로 처리하여 타임아웃 발생

**기술적 배경**:
- Databricks SQL 실행은 비동기로 처리됨
- 상태가 RUNNING/PENDING이어도 정상 진행 중

---

### MERGE문 에러 해결

#### 커밋: `7cef4055` (2025-10-16)
```
[#DATAANAL-8121] MERGE문 에러 해결
```

**변경 내용**: `AITestServiceImpl.java` (2줄 추가, 1줄 삭제)

**사유**: SQL MERGE 문 구문 오류 수정

---

### AOP Pointcut 수정

#### 커밋: `566fc0e7` (2025-08-06)
```
aop pointcut 누락 수정(request)
```

**변경 내용**: `StageAPIController.java`

**사유**: AOP @CheckAPIAuthentication 어노테이션 누락

---

## 3. 성능 최적화

### Databricks SQL 청크 처리

#### 커밋: `63a4cdc9` (2025-11-17)
```
[#DATAANAL-8440] 데이터브릭스 내보내기 제한에 맞춰서 청크화 시도하도록 수정
```

**변경 내용**:
- `AITestServiceImpl.java` (16줄 추가, 5줄 삭제)
- `DatabricksUtil.java` (35줄 추가)

**사유**:
- Databricks SQL 실행 시 데이터 크기 제한 존재
- 대용량 데이터를 청크로 분할하여 전송

**기술적 배경**:
- Databricks SQL Warehouse의 최대 결과 크기 제한
- 청크 단위로 INSERT하여 제한 우회

---

#### 커밋: `e5295434` (2025-11-17)
```
[#DATAANAL-8440] databricks sql이 청크사이즈에 맞춰서 생성되도록 수정
```

**변경 내용**: `AITestServiceImpl.java` (21줄 추가, 15줄 삭제)

---

#### 커밋: `191985f3` (2025-11-17)
```
[#DATAANAL-8440] chunk 생성 방식 수정
```

**변경 내용**: `DatabricksUtil.java` (14줄 추가, 21줄 삭제)

---

### S3 Access Key 의존성 제거

#### 커밋: `65007cde` (2025-04-25)
```
[#DATAANAL-7590] s3 access key 의존성 제거
```

**사유**: IAM Role 기반 인증으로 전환

**보안 개선**: 하드코딩된 Access Key 제거

---

## 4. 코드 정리 및 클린업

### 불필요한 코드 제거

#### 커밋: `f3bdffc8` (2025-11-17)
```
[#DATAANAL-8440] 출력문 제거
```

**변경 내용**: `AITestServiceImpl.java` (2줄 삭제)

**사유**: 디버깅용 출력문 제거 (System.out.println)

---

#### 커밋: `cd6e2cf9` (2025-08-11)
```
[#DATAANAL-8047] 포코링클 페이지 정리 후 불필요한 코드 제거
```

**변경 내용**:
- `ArchiveServiceImpl.java` (19줄 삭제)
- `StageListServiceImpl.java` (1줄 삭제)
- `StageUtil.java` (44줄 삭제)

**사유**: 사용하지 않는 메서드 제거

**참고**: 코드 사용 여부 재확인 필요

---

#### 커밋: `63a4e7e1` (2025-06-17)
```
불필요한 클래스 제거
```

**사유**: Dead Code 제거

---

#### 커밋: `61e62d16` (2025-06-17)
```
[#DATAANAL-7813] 사용하지 않는 알림 기능 제거
```

**사유**: Deprecated 기능 제거

---

## 5. 인증 및 보안

### API 인증 개선 (5건)

#### 커밋: `0e6d4a82` (2025-05-23)
```
[#DATAANAL-7652] auth 체크 AOP 적용
```

**변경 내용**: AOP 기반 API 인증 추가

**기술적 개선**:
- 중복 코드 제거
- 관심사 분리 (AOP)

---

#### 커밋: `57bf31aa` (2025-05-26)
```
[#DATAANAL-7652] auth 인증 AOP 로직 수정
```

---

#### 커밋: `1b8a8947` (2025-05-26)
```
[#DATAANAL-7652] AOP 적용 부분 수정
```

---

#### 커밋: `f647bfa9` (2025-05-26)
```
[#DATAANAL-7652] bulkDownload auth-key 인증 제거
```

**사유**: 대량 다운로드는 내부 API로 인증 불필요

---

#### 커밋: `86bbda76` (2025-05-23)
```
[#DATAANAL-7652] API 서비스별 Auth-Key 확인 기능 추가
```

**변경 내용**: 서비스별 Auth-Key 검증 로직 추가

---

### 로깅 개선

#### 커밋: `50e3f867` (2025-05-28)
```
[#DATAANAL-7652] SMS API 인증 오류 시 path 로깅 처리
```

**변경 내용**: 인증 실패 시 요청 경로 로깅

**사유**: 디버깅 용이성 향상

---

## 6. 데이터 타입 변경

### Wrapper 타입으로 변경 (2건)

#### 커밋: `d66026cf` (2025-10-16)
```
[#DATAANAL-8121] eventId 변수를 wrapper 타입으로 수정
```

**변경 내용**: `AITestServiceImpl.java`
- int eventId → Integer eventId

**사유**: Null 허용 필요 (Optional 값)

---

#### 커밋: `3750c492` (2025-10-16)
```
[#DATAANAL-8121] eventId 변수를 wrapper 타입으로 수정
```

**변경 내용**:
- `MartLevelAI.java`
- `AITestServiceImpl.java`

---

#### 커밋: `e052f127` (2025-10-16)
```
[#DATAANAL-8121] eventId가 int로 입력되도록 수정
```

**변경 내용**: int 타입으로 변경

**참고**: 이후 다시 Integer로 변경됨 (위 커밋)

---

## 7. 빌드 및 배포

### 빌드 설정 수정 (4건)

#### 커밋: `95664b26` (2025-04-24)
```
빌드 수정
```

**작업자**: treenod-admin

---

#### 커밋: `b797c4a3` (2025-04-24)
```
build 수정
```

**작업자**: treenod-admin

---

#### 커밋: `af1e7c43` (2025-04-24)
```
build 수정
```

**작업자**: treenod-admin

---

#### 커밋: `494ddddd` (2025-04-24)
```
build 추가
```

**작업자**: treenod-admin

---

## 8. 404 응답 처리

#### 커밋: `d9c20697` (2025-06-17)
```
[#DATAANAL-7809] stage load 시 404로 빠지도록 수정
```

**변경 내용**: 맵이 없을 때 404 반환

**사유**: RESTful API 설계 원칙 준수

---

## 9. Cookie 중복 문제 해결

#### 커밋: `451e6eaf` (2025-05-27)
```
[#DATAANAL-7682] workspace cookie의 name이 같으나 path가 달라서 중복으로 쌓이는 문제 수정
```

**변경 내용**: Cookie path 통일

**사유**: 브라우저에서 쿠키 중복 생성 방지

---

## 10. 캐시 설정 추가

#### 커밋: `2eb42d56` (2025-10-21)
```
[#DATAANAL-8261] 아카이브 스테이지 검색 및 이동 기능 추가
```

**변경 내용**: `CacheConfig.java` (29줄 추가)

**기술적 개선**: 캐시 설정 추가로 성능 개선

---

## 11. 파일명 처리

#### 커밋: `6849aeea` (2025-05-07)
```
[#DATAANAL-7540] 파일명 suffix $제거 처리
```

**변경 내용**: 파일명에서 $ 문자 제거

**사유**: 특수 문자로 인한 파일 시스템 오류 방지

---

## 문서 정보

- **작성일**: 2026-01-11
- **분석 대상**: 최근 100개 커밋 중 기술적 변경 45건
- **주요 카테고리**:
  - 라이브러리 업데이트: 10건
  - 버그 수정: 8건
  - 성능 최적화: 5건
  - 코드 정리: 5건
  - 인증/보안: 6건
  - 데이터 타입 변경: 3건
  - 빌드/배포: 4건
  - 기타: 4건
