# Play Log (플레이 로그 분석)

## 개요

**복잡도**: ⭐⭐⭐ (복잡)
**중요도**: 🔴 (핵심 기능)

실제 유저의 플레이 데이터를 수집하고 분석하는 기능입니다.

## 주요 기능

### 1. 플레이로그 수집 ⭐⭐
- 게임 서버로부터 로그 수신
- 플레이 정보 파싱 및 저장

### 2. 통계 생성 ⭐⭐⭐
- 클리어율, 평균 스코어
- 난이도별 통계
- 목표별 실패율

### 3. 필터 설정 ⭐
- 플레이 모드별 필터링
- 기간별 필터링

### 4. Databricks 연동 ⭐⭐
- 대용량 데이터 분석
- SQL 쿼리 실행 및 결과 조회

## 도메인 모델

```
PlayLog (플레이 로그)
├─ id (Primary Key)
├─ service, fileName, version
├─ playLogFilterTypeId (필터 타입)
├─ uid (유저 식별자)
├─ score (점수)
├─ clear (클리어 여부)
└─ playDate (플레이 날짜)

PlayLogClearStat (클리어 통계)
├─ id (Primary Key)
├─ service, fileName, version
├─ clearCount (클리어 횟수)
├─ playCount (플레이 횟수)
└─ clearRate (클리어율)

PlayLogFilter (필터)
├─ id (Primary Key)
├─ name (필터명)
└─ description (설명)
```

## API 엔드포인트

| 메서드 | 경로 | 기능 |
|--------|------|------|
| GET | `/api/playLog/search` | 플레이 로그 검색 |
| POST | `/ajax/playLog/statistics` | 통계 조회 |

## 관련 코드

### Controller
- `com.treenod.sms.controller.api.PlayLogAPIController`
- `com.treenod.sms.controller.ajax.PlayLogAjaxController`

### Service
- `com.treenod.sms.service.PlayLogService`
- `com.treenod.sms.service.impl.PlayLogServiceImpl`

### DAO
- `com.treenod.sms.dao.PlayLogDao`
- `com.treenod.sms.dao.PlayLogDaoImpl`

### Domain
- `com.treenod.sms.domain.PlayLog`
- `com.treenod.sms.domain.PlayLogClearStat`
- `com.treenod.sms.domain.PlayLogFilter`

## 문서 정보

- **작성일**: 2026-01-11
- **버전**: 1.0
