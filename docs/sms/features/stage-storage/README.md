# Stage Storage (맵 저장소)

## 개요

**복잡도**: ⭐⭐⭐ (복잡)
**중요도**: 🔴 (핵심 기능)

게임 맵 파일의 버전 관리 및 저장소 기능입니다.

## 주요 기능

### 1. 맵 파일 업로드/다운로드 ⭐⭐
- XML 형식 맵 파일 업로드
- 압축 저장 (GZip)
- 버전별 다운로드

### 2. 버전 관리 ⭐⭐⭐
- 각 맵의 여러 버전 지원
- 최신 버전 자동 설정 (isLastVersion)
- 버전 히스토리 조회

### 3. 메타데이터 관리 ⭐⭐
- 이미지, 모드, 기믹, 목표, 블록비율
- 작성자, 이메일, 설명
- 라이브 상태, 권장 여부

### 4. S3 이미지 저장 ⭐⭐
- 맵 이미지를 S3에 업로드
- FFmpeg를 통한 WebP 변환
- 이미지 URL 자동 생성

### 5. 검색 및 필터링 ⭐⭐
- 메타데이터 기반 고급 검색
- 서비스별, 모드별 필터링
- 페이지네이션

## 도메인 모델

```
StageList (맵 저장소)
├─ id (Primary Key)
├─ service (서비스 이름)
├─ fileName (파일명)
├─ version (버전 번호)
├─ data (압축된 XML, LONGBLOB)
├─ imagePath (S3 이미지 URL)
├─ mode (플레이 모드)
├─ gimmicks (기믹)
├─ goal (목표)
├─ blockRatio (블록 비율, JSON)
├─ author (작성자)
├─ email (이메일)
├─ description (설명)
├─ updateTime (최종 수정 시간)
├─ isLastVersion (최신 버전 여부)
├─ isLive (라이브 여부)
├─ isRecommended (권장 여부)
└─ encrypted (암호화 여부)
```

## API 엔드포인트

### REST API

| 메서드 | 경로 | 기능 |
|--------|------|------|
| GET | `/api/stage/load` | 맵 파일 로드 |
| POST | `/api/stage/save` | 맵 파일 저장 |
| POST | `/api/stage/delete` | 맵 파일 삭제 |
| GET | `/api/stage/search` | 맵 검색 |
| POST | `/api/stage/export` | 맵 내보내기 |
| POST | `/api/stage/bulkDownload` | 대량 다운로드 |

## 외부 연동

### Amazon S3
- **용도**: 맵 이미지 저장
- **버킷**: `treenod-stage-warehouse`
- **SDK**: AWS SDK for Java

### FFmpeg
- **용도**: 이미지 WebP 변환
- **라이브러리**: ffmpeg 0.8.0

## 관련 코드

### Controller
- `com.treenod.sms.controller.api.StageAPIController`

### Service
- `com.treenod.sms.service.StageListService`
- `com.treenod.sms.service.impl.StageListServiceImpl`

### DAO
- `com.treenod.sms.dao.StageListDao`
- `com.treenod.sms.dao.StageListDaoImpl`

### Domain
- `com.treenod.sms.domain.StageList`
- `com.treenod.sms.domain.StageTag`

### Util
- `com.treenod.sms.utils.StageCompressUtil` - 압축/해제
- `com.treenod.sms.utils.FFmpegUtil` - 이미지 변환
- `com.treenod.sms.utils.AES256Util` - 암호화

## 문서 정보

- **작성일**: 2026-01-11
- **버전**: 1.0
- **관련 문서**:
  - [기능 목록](../README.md)
  - [아키텍처](../../arch/README.md)
