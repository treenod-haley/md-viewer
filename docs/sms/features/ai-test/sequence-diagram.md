# AI Test - 시퀀스 다이어그램

## AI 테스트 생성 및 실행

```mermaid
sequenceDiagram
    actor User
    participant Controller as AITestAjaxController
    participant Service as AITestService
    participant DAO as AITestDao
    participant DB as Database
    participant Databricks

    User->>Controller: POST /ajax/aiTest/create
    Controller->>Service: createAITest(request)

    Service->>Service: generateUID()
    Service->>Service: validateRequest()

    Service->>DAO: save(aiTest)
    DAO->>DB: INSERT ai_test
    DB-->>DAO: AITest saved
    DAO-->>Service: AITest

    Service->>Service: createTestSets(playCount)
    Service->>DAO: saveTestSets()
    DAO->>DB: INSERT ai_test_set

    Service->>Databricks: saveMetaInfo(aiTest)
    Databricks-->>Service: Success

    Service-->>Controller: AITest
    Controller-->>User: 200 OK (AITest)
```

## 예약된 테스트 시작 (Scheduler)

```mermaid
sequenceDiagram
    participant Scheduler as AITestScheduler
    participant Service as AITestService
    participant DAO as AITestSetDao
    participant WebSocket as AI Engine
    participant DB as Database

    Note over Scheduler: 매분 30초 실행

    Scheduler->>Service: startReservedTest()
    Service->>DAO: getReservedTestSets()
    DAO->>DB: SELECT (status=reserved)
    DB-->>DAO: List<AITestSet>
    DAO-->>Service: testSets

    loop 각 테스트 세트
        Service->>DAO: updateStatus(id, "wait")
        DAO->>DB: UPDATE status='wait'

        Service->>WebSocket: sendTestCommand(testSet)
        WebSocket-->>Service: ACK

        Service->>DB: UPDATE ai_test status='wait'
    end

    Service-->>Scheduler: Complete
```

## AI 테스트 실행 중 (실시간 데이터 수신)

```mermaid
sequenceDiagram
    participant AIEngine as AI Engine
    participant WebSocket as WebSocket Handler
    participant Service as AITestService
    participant DAO as AITestPlayInfoDao
    participant DB as Database

    loop 턴마다
        AIEngine->>WebSocket: WebSocket Message (play data)
        WebSocket->>Service: handlePlayData(data)

        Service->>Service: parsePlayInfo(data)

        Service->>DAO: save(playInfo)
        DAO->>DB: INSERT ai_test_play_info
        DB-->>DAO: Saved

        Service->>DAO: updateTurn(uid, turn)
        DAO->>DB: UPDATE turn, updateTime
    end

    AIEngine->>WebSocket: WebSocket Message (test complete)
    WebSocket->>Service: handleTestComplete(uid)

    Service->>Service: calculateStatistics(uid)
    Service->>DB: UPDATE ai_test status='complete'
    Service->>DAO: save(statistics)
    DAO->>DB: INSERT ai_test_statistics
```

## 테스트 완료 및 Slack 알림

```mermaid
sequenceDiagram
    participant Scheduler as AITestScheduler
    participant Service as AITestService
    participant DAO as AITestDao
    participant Databricks
    participant Slack
    participant DB as Database

    Note over Scheduler: 매분 10초 실행

    Scheduler->>Service: sendCompletionNotification()
    Service->>DAO: findCompletedTestsNotNotified()
    DAO->>DB: SELECT (status=complete, notified=false)
    DB-->>DAO: List<AITest>
    DAO-->>Service: completedTests

    loop 각 완료된 테스트
        Service->>Databricks: saveStatistics(test)
        Databricks-->>Service: Success

        Service->>Slack: sendMessage(test)
        Slack-->>Service: Message sent

        Service->>DB: UPDATE notified=true
    end

    Service-->>Scheduler: Complete
```

## 정지된 테스트 감지 및 재시작

```mermaid
sequenceDiagram
    participant Scheduler as AITestScheduler
    participant Service as AITestService
    participant DAO as AITestDao
    participant WebSocket as AI Engine
    participant DB as Database

    Note over Scheduler: 매분 정각 실행

    Scheduler->>Service: detectStoppedTestAndRestart()
    Service->>DAO: findStoppedTests()
    DAO->>DB: SELECT (status='wait', updateTime < now-30min)
    DB-->>DAO: List<AITest>
    DAO-->>Service: stoppedTests

    loop 각 정지된 테스트
        Service->>Service: Check retryCount < MAX_RETRY

        alt 재시도 가능
            Service->>DAO: incrementRetryCount(uid)
            DAO->>DB: UPDATE retryCount, lastRetryTime

            Service->>WebSocket: sendTestCommand(test)
            WebSocket-->>Service: ACK

            Service->>DB: UPDATE status='wait'
        else 최대 재시도 초과
            Service->>DB: UPDATE status='cancel'
            Service->>Slack: sendErrorMessage(test)
        end
    end

    Service-->>Scheduler: Complete
```

## AI 테스트 취소

```mermaid
sequenceDiagram
    actor User
    participant Controller as AITestAjaxController
    participant Service as AITestService
    participant DAO as AITestDao
    participant WebSocket as AI Engine
    participant DB as Database

    User->>Controller: POST /ajax/aiTest/cancel
    Controller->>Service: cancelAITest(uid)

    Service->>DAO: findById(uid)
    DAO->>DB: SELECT ai_test
    DB-->>DAO: AITest
    DAO-->>Service: AITest

    Service->>Service: Validate (not completed)

    Service->>WebSocket: sendCancelCommand(uid)
    WebSocket-->>Service: ACK

    Service->>DAO: updateStatus(uid, "cancel")
    DAO->>DB: UPDATE status='cancel', canceled=true
    DB-->>DAO: Updated

    Service-->>Controller: Success
    Controller-->>User: 200 OK
```

## 문서 정보

- **작성일**: 2026-01-11
- **버전**: 1.0
- **관련 문서**:
  - [AI Test 개요](./README.md)
  - [클래스 다이어그램](./class-diagram.md)
  - [프로세스 플로우](./process-flow.md)
