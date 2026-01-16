# 기능별 상세 문서 (Features)

Stage Management System의 각 기능별 상세 문서입니다.

## 목차

### 핵심 기능 (Core Features)

#### 1. [AI Test](./ai-test/README.md) 🔴 ⭐⭐⭐⭐
게임 맵을 AI가 자동으로 플레이하고 통계를 수집하는 시스템
- [클래스 다이어그램](./ai-test/class-diagram.md)
- [시퀀스 다이어그램](./ai-test/sequence-diagram.md)
- [프로세스 플로우](./ai-test/process-flow.md)

#### 2. [Stage Storage](./stage-storage/README.md) 🔴 ⭐⭐⭐
게임 맵 파일의 버전 관리 및 저장소 기능
- [클래스 다이어그램](./stage-storage/class-diagram.md)
- [시퀀스 다이어그램](./stage-storage/sequence-diagram.md)
- [프로세스 플로우](./stage-storage/process-flow.md)

#### 3. [Play Log](./play-log/README.md) 🔴 ⭐⭐⭐
실제 유저의 플레이 데이터 수집 및 분석
- [클래스 다이어그램](./play-log/class-diagram.md)
- [시퀀스 다이어그램](./play-log/sequence-diagram.md)
- [프로세스 플로우](./play-log/process-flow.md)

### 부가 기능 (Additional Features)

#### 4. [Archive](./archive/README.md) 🟡 ⭐⭐
맵 히스토리 및 아카이브 관리

#### 5. [Workspace](./workspace/README.md) 🟡 ⭐⭐
협업 도구 및 통계 대시보드

#### 6. [Map History](./map-history/README.md) 🟡 ⭐⭐
맵 수정 이력 추적

## 복잡도 및 중요도 기준

### 복잡도 (⭐)
- ⭐ - 단순 (1-2일)
- ⭐⭐ - 보통 (3-5일)
- ⭐⭐⭐ - 복잡 (1-2주)
- ⭐⭐⭐⭐ - 매우 복잡 (2주+)

### 중요도 (🔴🟡🟢)
- 🔴 - 핵심 기능 (Critical)
- 🟡 - 중요 기능 (Important)
- 🟢 - 부가 기능 (Nice to have)

## 기능 간 관계도

```mermaid
graph TB
    subgraph "핵심 기능"
        AI[AI Test<br/>🔴 ⭐⭐⭐⭐]
        Stage[Stage Storage<br/>🔴 ⭐⭐⭐]
        PlayLog[Play Log<br/>🔴 ⭐⭐⭐]
    end

    subgraph "부가 기능"
        Archive[Archive<br/>🟡 ⭐⭐]
        Workspace[Workspace<br/>🟡 ⭐⭐]
        History[Map History<br/>🟡 ⭐⭐]
    end

    Stage --> AI
    Stage --> Archive
    Stage --> History
    AI --> PlayLog

    style AI fill:#ff6b6b,color:#fff
    style Stage fill:#ff6b6b,color:#fff
    style PlayLog fill:#ff6b6b,color:#fff
    style Archive fill:#ffd43b
    style Workspace fill:#ffd43b
    style History fill:#ffd43b
```

## 관련 문서

- [프로젝트 개요](../overview/README.md)
- [아키텍처](../arch/README.md)

## 문서 정보

- **작성일**: 2026-01-11
- **버전**: 1.0
