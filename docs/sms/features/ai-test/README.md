# AI Test (AI 자동 테스트)

## 개요

**복잡도**: ⭐⭐⭐⭐ (매우 복잡)
**중요도**: 🔴 (핵심 기능)

게임 맵을 AI가 자동으로 플레이하고 통계를 수집하는 시스템입니다.

## 주요 기능

### 1. AI 테스트 생성 및 실행 ⭐⭐⭐
- 맵 파일 선택 및 테스트 설정
- 플레이 횟수, AI 설정 등 구성
- 테스트 세트 생성 및 예약

### 2. WebSocket 실시간 제어 ⭐⭐⭐⭐
- 게임 엔진과 WebSocket 연결
- 실시간 테스트 진행 상황 모니터링
- 테스트 데이터 실시간 수신

### 3. 테스트 상태 관리 ⭐⭐
- 상태 전이: reserved → wait → complete/cancel
- 진행 중인 테스트 목록 조회
- 테스트 취소 및 재시작

### 4. 통계 수집 및 분석 ⭐⭐⭐
- 클리어율, 평균 스코어, 콤보 정보
- 아이템 생성 비율, 액션 횟수
- 목표별 실패 통계

### 5. 자동 재시도 메커니즘 ⭐⭐
- 정지된 테스트 자동 감지 (1분마다)
- 30분 미업데이트 테스트 재시작
- 재시도 횟수 추적

## 도메인 모델

```
AITest (AI 테스트 정보)
├─ uid (Primary Key, UUID)
├─ status (reserved, wait, complete, cancel)
├─ fileName, version, service
├─ playCount (플레이 횟수)
├─ completeTime (완료 시간)
└─ retryCount (재시도 횟수)

AITestSet (테스트 세트)
├─ id (Primary Key)
├─ aiTestUid (Foreign Key → AITest)
├─ playOrder (플레이 순서)
└─ status (wait, playing, complete)

AITestPlayInfo (플레이 정보)
├─ id (Primary Key)
├─ aiTestUid (Foreign Key → AITest)
├─ playInfo (JSON 형식)
├─ startTime, updateTime
└─ turn (현재 턴)

AITestComplete (완료 데이터)
├─ uid (Primary Key, AITest와 1:1)
├─ clearCount (클리어 횟수)
├─ playCount (플레이 횟수)
└─ failGoalCount (목표별 실패 횟수, JSON)

AITestStatistics (통계)
├─ uid (Foreign Key → AITest)
├─ name (통계 이름: clear_rate, avg_score 등)
└─ value (통계 값)
```

## API 엔드포인트

### REST API

| 메서드 | 경로 | 기능 |
|--------|------|------|
| GET | `/api/aiTest/result` | AI 테스트 결과 조회 |

### AJAX API

| 메서드 | 경로 | 기능 |
|--------|------|------|
| POST | `/ajax/aiTest/create` | AI 테스트 생성 |
| POST | `/ajax/aiTest/cancel` | AI 테스트 취소 |
| GET | `/ajax/aiTest/list` | 테스트 목록 조회 |
| GET | `/ajax/aiTest/result/{uid}` | 테스트 결과 상세 |

## 스케줄러 작업

| Cron | 메서드 | 기능 |
|------|--------|------|
| `00 * * * * *` | detectStoppedTestAndRestart | 정지된 테스트 감지 및 재시작 |
| `30 * * * * *` | startReservedTest | 예약된 테스트 시작 |
| `10 * * * * *` | sendAITestCompletedSlackMessage | 완료 알림 전송 |

## 외부 연동

### 1. WebSocket (AI Engine)
- **URL**: `ws://localhost:8888/sms`
- **용도**: AI 엔진 제어 및 실시간 데이터 수신

### 2. Databricks
- **용도**: AI 테스트 메타 정보 및 통계 저장
- **SDK**: databricks-sdk-java 0.65.0

### 3. Slack
- **용도**: 테스트 완료 알림
- **API**: Slack Web API

## 상세 문서

- [클래스 다이어그램](./class-diagram.md) - 클래스 구조
- [시퀀스 다이어그램](./sequence-diagram.md) - 실행 흐름
- [프로세스 플로우](./process-flow.md) - 프로세스 흐름도

## 관련 코드

### Controller
- `com.treenod.sms.controller.api.AITestAPIController`
- `com.treenod.sms.controller.ajax.AITestAjaxController`

### Service
- `com.treenod.sms.service.AITestService`
- `com.treenod.sms.service.impl.AITestServiceImpl`

### DAO
- `com.treenod.sms.dao.AITestDao`
- `com.treenod.sms.dao.AITestDaoImpl`
- `com.treenod.sms.dao.AITestSetDaoImpl`

### Domain
- `com.treenod.sms.domain.AITest`
- `com.treenod.sms.domain.AITestSet`
- `com.treenod.sms.domain.AITestPlayInfo`
- `com.treenod.sms.domain.AITestComplete`
- `com.treenod.sms.domain.AITestStatistics`

### Scheduler
- `com.treenod.sms.scheduler.AITestScheduler`

### Util
- `com.treenod.sms.utils.DatabricksUtil`
- `com.treenod.sms.utils.SlackUtil`

## 문서 정보

- **작성일**: 2026-01-11
- **버전**: 1.0
- **관련 문서**:
  - [기능 목록](../README.md)
  - [아키텍처](../../arch/README.md)
