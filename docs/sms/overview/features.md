# 기능 목록

## 기능 분류 체계

### 복잡도 표시
- ⭐ - 단순 (1-2일)
- ⭐⭐ - 보통 (3-5일)
- ⭐⭐⭐ - 복잡 (1-2주)
- ⭐⭐⭐⭐ - 매우 복잡 (2주+)

### 중요도 표시
- 🔴 - 핵심 기능 (Critical)
- 🟡 - 중요 기능 (Important)
- 🟢 - 부가 기능 (Nice to have)

## 주요 기능 목록

### 1. AI Test (AI 자동 테스트) 🔴 ⭐⭐⭐⭐

게임 맵을 AI가 자동으로 플레이하고 통계를 수집하는 핵심 기능입니다.

**하위 기능**:
- **AI 테스트 생성 및 실행** 🔴 ⭐⭐⭐
  - 맵 파일 선택 및 테스트 설정
  - 플레이 횟수, AI 설정 등 구성
  - 테스트 세트 생성 및 예약

- **WebSocket 실시간 제어** 🔴 ⭐⭐⭐⭐
  - 게임 엔진과 WebSocket 연결
  - 실시간 테스트 진행 상황 모니터링
  - 테스트 데이터 실시간 수신

- **테스트 상태 관리** 🔴 ⭐⭐
  - 상태 전이: reserved → wait → complete/cancel
  - 진행 중인 테스트 목록 조회
  - 테스트 취소 및 재시작

- **통계 수집 및 분석** 🔴 ⭐⭐⭐
  - 클리어율, 평균 스코어, 콤보 정보
  - 아이템 생성 비율, 액션 횟수
  - 목표별 실패 통계

- **자동 재시도 메커니즘** 🟡 ⭐⭐
  - 정지된 테스트 자동 감지 (1분마다)
  - 30분 미업데이트 테스트 재시작
  - 재시도 횟수 추적

- **Slack 알림** 🟡 ⭐
  - 테스트 완료 시 알림 전송
  - 에러 발생 시 알림

- **클리어율 예측 모델** 🟢 ⭐⭐⭐
  - 정규분포 기반 클리어율 예측
  - 신뢰도 계산
  - 예측 모델 학습

- **Databricks 연동** 🟡 ⭐⭐
  - 테스트 결과 Databricks에 저장
  - 머신러닝 모델 학습 데이터 제공

**관련 문서**: [AI Test 상세 문서](../features/ai-test/README.md)

---

### 2. Stage Storage (맵 저장소) 🔴 ⭐⭐⭐

게임 맵 파일의 버전 관리 및 저장소 기능입니다.

**하위 기능**:
- **맵 파일 업로드/다운로드** 🔴 ⭐⭐
  - XML 형식 맵 파일 업로드
  - 압축 저장 (GZip)
  - 버전별 다운로드

- **버전 관리** 🔴 ⭐⭐⭐
  - 각 맵의 여러 버전 지원
  - 최신 버전 자동 설정
  - 버전 히스토리 조회

- **메타데이터 관리** 🔴 ⭐⭐
  - 이미지, 모드, 기믹, 목표, 블록비율
  - 작성자, 이메일, 설명
  - 라이브 상태, 권장 여부

- **S3 이미지 저장** 🟡 ⭐⭐
  - 맵 이미지를 S3에 업로드
  - 이미지 URL 자동 생성
  - FFmpeg를 통한 WebP 변환

- **암호화 지원** 🟢 ⭐⭐
  - 보안이 필요한 맵 암호화 저장
  - AES256 암호화

- **검색 및 필터링** 🔴 ⭐⭐
  - 메타데이터 기반 고급 검색
  - 서비스별, 모드별 필터링
  - 페이지네이션

- **파일명 변경 및 이동** 🟡 ⭐
  - 서비스 간 파일 복사
  - 파일명 변경

- **내보내기 기능** 🟡 ⭐
  - 다른 서비스로 맵 내보내기
  - 대량 다운로드 (Bulk Download)

- **데이터 압축** 🟡 ⭐⭐
  - GZip 기반 압축
  - 저장소 최적화 (최대 1GB 지원)

**관련 문서**: [Stage Storage 상세 문서](../features/stage-storage/README.md)

---

### 3. Play Log (플레이 로그 분석) 🔴 ⭐⭐⭐

실제 유저의 플레이 데이터를 수집하고 분석하는 기능입니다.

**하위 기능**:
- **플레이로그 수집** 🔴 ⭐⭐
  - 게임 서버로부터 로그 수신
  - 플레이 정보 파싱 및 저장

- **통계 생성** 🔴 ⭐⭐⭐
  - 클리어율, 평균 스코어
  - 난이도별 통계
  - 목표별 실패율

- **필터 설정** 🟡 ⭐
  - 플레이 모드별 필터링
  - 기간별 필터링

- **UID 변환** 🟢 ⭐
  - 플레이어 식별자 매핑
  - 익명화 처리

- **데이터 조회** 🔴 ⭐⭐
  - 특정 맵의 플레이 분석
  - 통계 대시보드

- **Databricks 연동** 🟡 ⭐⭐
  - 대용량 데이터 분석
  - 쿼리 실행 및 결과 조회

**관련 문서**: [Play Log 상세 문서](../features/play-log/README.md)

---

### 4. Archive (아카이브) 🟡 ⭐⭐

맵 히스토리 및 아카이브 관리 기능입니다.

**하위 기능**:
- **맵 버전 히스토리 관리** 🟡 ⭐⭐
  - 모든 변경 추적
  - 버전별 비교

- **아카이브 생성** 🟡 ⭐⭐
  - 특정 시점의 맵 스냅샷
  - 아카이브 메타데이터 저장

- **변경 로그** 🟡 ⭐
  - PDF 형식 출력
  - 변경 이력 조회

- **허들(Hurdle) 관리** 🟢 ⭐
  - 맵 다운로드/업로드 제한
  - 권한 설정

**관련 문서**: [Archive 상세 문서](../features/archive/README.md)

---

### 5. Workspace (워크스페이스) 🟡 ⭐⭐

협업 도구 및 통계 기능입니다.

**하위 기능**:
- **맵 구성 정보** 🟡 ⭐⭐
  - 챕터, 미션, 팁 등 구조 정보
  - 구성 정보 편집

- **통계 대시보드** 🟡 ⭐⭐⭐
  - 서비스별 통계 분석
  - 차트 및 그래프
  - 데이터 시각화

- **계정 설정** 🟢 ⭐
  - 사용자 옵션 관리
  - 개인화 설정

**관련 문서**: [Workspace 상세 문서](../features/workspace/README.md)

---

### 6. Map History (맵 히스토리) 🟡 ⭐⭐

맵 수정 이력 추적 기능입니다.

**하위 기능**:
- **맵 변경 이력** 🟡 ⭐⭐
  - 모든 수정 기록
  - 작업자, 시간, 변경 내용

- **변경 로그** 🟡 ⭐
  - 변경 로그 조회
  - 타임라인 뷰

- **버전 비교** 🟢 ⭐⭐
  - 버전 간 비교
  - Diff 뷰

**관련 문서**: [Map History 상세 문서](../features/map-history/README.md)

---

### 7. Replay (리플레이) 🟢 ⭐⭐

게임 플레이 재생 기능입니다.

**하위 기능**:
- **Linkpang Replay 관리** 🟢 ⭐⭐
  - 리플레이 데이터 저장
  - 리플레이 조회 및 재생

- **AB 테스트 데이터** 🟢 ⭐⭐
  - A/B 테스트 리플레이 저장
  - 테스트 결과 비교

**관련 문서**: [Replay 상세 문서](../features/replay/README.md)

---

### 8. User & Authentication (사용자 및 인증) 🔴 ⭐⭐⭐

사용자 관리 및 인증 기능입니다.

**하위 기능**:
- **Google OAuth2 로그인** 🔴 ⭐⭐
  - Google 계정 인증
  - 자동 회원가입

- **LDAP 인증** 🟡 ⭐⭐
  - 엔터프라이즈 LDAP 연동
  - 조직 계정 인증

- **역할 기반 접근 제어 (RBAC)** 🔴 ⭐⭐⭐
  - ADMIN: 관리자 권한
  - LEVEL_DESIGN: 맵 설계자 권한
  - OUTSOURCING: 외주팀 권한
  - USER: 일반 사용자 권한

- **세션 관리** 🔴 ⭐⭐
  - JDBC 기반 세션 저장
  - 24시간 세션 타임아웃

- **페이지 권한 관리** 🟡 ⭐⭐
  - 페이지별 접근 권한 설정
  - 권한 없는 접근 차단

- **API 키 인증** 🟡 ⭐
  - 서비스별 API 키
  - API 키 검증

**관련 문서**: [User & Authentication 상세 문서](../features/user-authentication/README.md)

---

### 9. Admin (관리자) 🟡 ⭐⭐

관리자 전용 기능입니다.

**하위 기능**:
- **사용자 관리** 🟡 ⭐⭐
  - 사용자 목록 조회
  - 권한 설정
  - 사용자 활성화/비활성화

- **서비스 관리** 🟡 ⭐
  - 서비스 목록 관리
  - API 키 발급

- **페이지 권한 설정** 🟡 ⭐⭐
  - 페이지별 권한 설정
  - 사용자별 접근 권한

- **시스템 로그** 🟢 ⭐
  - 페이지 조회 로그
  - 시스템 이벤트 로그

**관련 문서**: [Admin 상세 문서](../features/admin/README.md)

---

## 기능별 복잡도 및 중요도 요약

| 기능 | 복잡도 | 중요도 | 개발 기간 (예상) |
|------|--------|--------|------------------|
| **AI Test** | ⭐⭐⭐⭐ | 🔴 | 2주+ |
| **Stage Storage** | ⭐⭐⭐ | 🔴 | 1-2주 |
| **Play Log** | ⭐⭐⭐ | 🔴 | 1-2주 |
| **Archive** | ⭐⭐ | 🟡 | 3-5일 |
| **Workspace** | ⭐⭐ | 🟡 | 3-5일 |
| **Map History** | ⭐⭐ | 🟡 | 3-5일 |
| **Replay** | ⭐⭐ | 🟢 | 3-5일 |
| **User & Authentication** | ⭐⭐⭐ | 🔴 | 1-2주 |
| **Admin** | ⭐⭐ | 🟡 | 3-5일 |

## 기능 간 관계도

```mermaid
graph TB
    subgraph "핵심 기능"
        AI[AI Test]
        Stage[Stage Storage]
        PlayLog[Play Log]
    end

    subgraph "부가 기능"
        Archive[Archive]
        Workspace[Workspace]
        History[Map History]
        Replay[Replay]
    end

    subgraph "시스템 기능"
        Auth[User & Authentication]
        Admin[Admin]
    end

    subgraph "외부 서비스"
        S3[Amazon S3]
        DB[Databricks]
        Slack[Slack]
        WS[WebSocket Server]
    end

    Auth --> AI
    Auth --> Stage
    Auth --> PlayLog
    Auth --> Archive
    Auth --> Workspace
    Auth --> Admin

    Stage --> AI
    Stage --> Archive
    Stage --> History

    AI --> DB
    AI --> Slack
    AI --> WS

    PlayLog --> DB

    Stage --> S3

    Admin --> Auth

    style AI fill:#ff6b6b,color:#fff
    style Stage fill:#ff6b6b,color:#fff
    style PlayLog fill:#ff6b6b,color:#fff
    style Auth fill:#ff6b6b,color:#fff
```

## 기술별 기능 분류

### WebSocket 기반
- AI Test (실시간 제어)

### S3 기반
- Stage Storage (이미지 저장)

### Databricks 기반
- AI Test (통계 저장)
- Play Log (대용량 분석)

### Slack 기반
- AI Test (알림)

### OAuth2 기반
- User & Authentication (Google 로그인)

### LDAP 기반
- User & Authentication (엔터프라이즈 인증)

## 스케줄러 작업

| 작업 | 실행 주기 | 기능 |
|------|----------|------|
| **정지된 테스트 재시작** | 매분 정각 | AI Test 자동 재시도 |
| **예약된 테스트 시작** | 매분 30초 | AI Test 예약 실행 |
| **Slack 알림 전송** | 매분 10초 | AI Test 완료 알림 |

## 캐시 사용 기능

| 기능 | 캐시 키 | TTL | 최대 크기 |
|------|---------|-----|----------|
| **서비스 목록** | services | 1시간 | 1000개 |

## 파일 크기 제한

| 기능 | 파일 타입 | 최대 크기 |
|------|----------|----------|
| **Stage Storage** | XML (압축) | 1GB |
| **Stage Storage** | 이미지 | 제한 없음 (S3) |

## 데이터 보관 정책

| 데이터 | 보관 기간 | 비고 |
|-------|----------|------|
| **맵 파일** | 영구 | 모든 버전 보관 |
| **AI 테스트 결과** | 영구 | Databricks에 저장 |
| **플레이 로그** | 영구 | Databricks에 저장 |
| **세션** | 24시간 | JDBC 저장 |
| **캐시** | 1시간 | Caffeine |

## 향후 개선 계획

### 단기 (1-3개월)
- [ ] AI Test 성능 최적화
- [ ] Stage Storage 검색 개선
- [ ] Play Log 실시간 대시보드

### 중기 (3-6개월)
- [ ] 마이크로서비스 아키텍처 전환
- [ ] GraphQL API 지원
- [ ] 모바일 앱 지원

### 장기 (6개월+)
- [ ] 머신러닝 기반 난이도 예측
- [ ] 실시간 협업 기능
- [ ] 다국어 지원

## 문서 정보

- **작성일**: 2026-01-11
- **버전**: 1.0
- **관련 문서**:
  - [프로젝트 정보](./project-info.md)
  - [아키텍처](../arch/README.md)
  - [기능 상세 문서](../features/README.md)
