# AI Test - 클래스 다이어그램

## 전체 클래스 구조

```mermaid
classDiagram
    class AITestAjaxController {
        -AITestService aiTestService
        +create(request) ResponseEntity
        +cancel(uid) ResponseEntity
        +getList(service) ResponseEntity
    }

    class AITestService {
        <<interface>>
        +createAITest(request) AITest
        +cancelAITest(uid) void
        +getAITest(uid) AITest
        +getAllTests(service) List~AITest~
    }

    class AITestServiceImpl {
        -AITestDao aiTestDao
        -AITestSetDaoImpl aiTestSetDao
        -DatabricksUtil databricksUtil
        -SlackUtil slackUtil
        +createAITest(request) AITest
        +cancelAITest(uid) void
    }

    class AITestDao {
        <<interface>>
        +findById(uid) Optional~AITest~
        +findByStatus(status) List~AITest~
        +save(aiTest) AITest
    }

    class AITestSetDaoImpl {
        -JPAQueryFactory queryFactory
        +getReservedTestSets() List~AITestSet~
        +updateStatus(id, status) void
    }

    class AITest {
        -String uid
        -String status
        -String service
        -String fileName
        -Integer version
        -Integer playCount
        -Date completeTime
        -Integer retryCount
    }

    class AITestSet {
        -Long id
        -String aiTestUid
        -Integer playOrder
        -String status
        -Date startTime
    }

    class AITestPlayInfo {
        -Long id
        -String aiTestUid
        -String playInfo
        -Date startTime
        -Date updateTime
        -Integer turn
    }

    class AITestComplete {
        -String uid
        -Integer clearCount
        -Integer playCount
        -String failGoalCount
    }

    class AITestStatistics {
        -String uid
        -String name
        -Double value
    }

    class AITestScheduler {
        -AITestService aiTestService
        +detectStoppedTestAndRestart() void
        +startReservedTest() void
        +sendSlackMessage() void
    }

    AITestAjaxController --> AITestService
    AITestService <|.. AITestServiceImpl
    AITestServiceImpl --> AITestDao
    AITestServiceImpl --> AITestSetDaoImpl
    AITestServiceImpl --> DatabricksUtil
    AITestServiceImpl --> SlackUtil

    AITestDao --> AITest
    AITestSetDaoImpl --> AITestSet

    AITest "1" --> "*" AITestSet
    AITest "1" --> "*" AITestPlayInfo
    AITest "1" --> "0..1" AITestComplete
    AITest "1" --> "*" AITestStatistics

    AITestScheduler --> AITestService
```

## 도메인 모델 상세

```mermaid
classDiagram
    class AITest {
        -String uid PK
        -String service
        -String fileName
        -Integer version
        -String status
        -Integer playCount
        -Date createTime
        -Date completeTime
        -Boolean canceled
        -Integer retryCount
        -Date lastRetryTime
        +getStatusEnum() AITestStatus
        +isCompleted() boolean
        +canRetry() boolean
    }

    class AITestSet {
        -Long id PK
        -String aiTestUid FK
        -Integer playOrder
        -String status
        -Date startTime
        -Date endTime
        +isPlaying() boolean
        +canStart() boolean
    }

    class AITestPlayInfo {
        -Long id PK
        -String aiTestUid FK
        -String playInfo JSON
        -Date startTime
        -Date updateTime
        -Integer turn
        +getPlayInfoMap() Map
    }

    class AITestComplete {
        -String uid PK
        -Integer clearCount
        -Integer playCount
        -String failGoalCount JSON
        +getClearRate() Double
        +getFailGoalMap() Map
    }

    class AITestStatistics {
        -String uid FK
        -String name PK
        -Double value
    }

    class AITestStatus {
        <<enumeration>>
        RESERVED
        WAIT
        COMPLETE
        CANCEL
    }

    AITest --> AITestStatus
    AITest "1" -- "*" AITestSet : contains
    AITest "1" -- "*" AITestPlayInfo : has
    AITest "1" -- "0..1" AITestComplete : produces
    AITest "1" -- "*" AITestStatistics : generates
```

## 서비스 계층 구조

```mermaid
classDiagram
    class AITestService {
        <<interface>>
        +createAITest(request) AITest
        +cancelAITest(uid) void
        +getAITest(uid) AITest
        +getAllTests(service) List~AITest~
        +getTestResult(uid) AITestResult
        +retryTest(uid) void
    }

    class AITestServiceImpl {
        -AITestDao aiTestDao
        -AITestSetDaoImpl aiTestSetDao
        -AITestCompleteDaoImpl aiTestCompleteDao
        -AITestStatisticsDaoImpl aiTestStatisticsDao
        -StageListService stageListService
        -DatabricksUtil databricksUtil
        -SlackUtil slackUtil
        -WebSocketUtil webSocketUtil

        +createAITest(request) AITest
        +cancelAITest(uid) void
        +startReservedTests() void
        +detectStoppedTests() void
        +sendCompletionNotification() void

        -generateUID() String
        -validateRequest(request) void
        -createTestSets(aiTest, playCount) void
        -sendToAIEngine(aiTest) void
        -calculateStatistics(uid) void
    }

    AITestService <|.. AITestServiceImpl
```

## DAO 계층 구조

```mermaid
classDiagram
    class AITestDao {
        <<interface JpaRepository>>
        +findById(uid) Optional~AITest~
        +findByStatus(status) List~AITest~
        +findByService(service) List~AITest~
        +save(aiTest) AITest
        +delete(aiTest) void
    }

    class AITestSetDaoImpl {
        -JPAQueryFactory queryFactory
        -EntityManager em

        +getReservedTestSets() List~AITestSet~
        +getPlayingTestSets() List~AITestSet~
        +updateStatus(id, status) void
        +findByAITestUid(uid) List~AITestSet~
    }

    class AITestPlayInfoDaoImpl {
        -JPAQueryFactory queryFactory

        +findByAITestUid(uid) List~AITestPlayInfo~
        +findLatestByAITestUid(uid) AITestPlayInfo
        +deleteOldPlayInfo(beforeDate) int
    }

    class AITestCompleteDaoImpl {
        -JPAQueryFactory queryFactory

        +findByUid(uid) Optional~AITestComplete~
        +save(complete) AITestComplete
    }

    AITestDao ..> QueryDSL
    AITestSetDaoImpl ..> QueryDSL
    AITestPlayInfoDaoImpl ..> QueryDSL
```

## 문서 정보

- **작성일**: 2026-01-11
- **버전**: 1.0
- **관련 문서**:
  - [AI Test 개요](./README.md)
  - [시퀀스 다이어그램](./sequence-diagram.md)
  - [프로세스 플로우](./process-flow.md)
