# AI Test - 프로세스 플로우

## 전체 프로세스 개요

```mermaid
flowchart TB
    Start([사용자가 AI 테스트 생성]) --> Create[AI 테스트 생성<br/>status=reserved]
    Create --> SaveDB[(데이터베이스 저장)]
    SaveDB --> Databricks[Databricks 메타 정보 저장]

    Databricks --> Wait{스케줄러 대기<br/>매분 30초}
    Wait --> CheckReserved{예약된 테스트<br/>존재?}

    CheckReserved -->|Yes| StartTest[테스트 시작<br/>status=wait]
    CheckReserved -->|No| Wait

    StartTest --> SendWS[WebSocket으로<br/>AI 엔진에 전송]
    SendWS --> Playing[AI 플레이 진행 중]

    Playing --> ReceiveData[실시간 데이터 수신]
    ReceiveData --> UpdateDB[(플레이 정보 업데이트)]
    UpdateDB --> CheckComplete{테스트 완료?}

    CheckComplete -->|No| Playing
    CheckComplete -->|Yes| Complete[테스트 완료<br/>status=complete]

    Complete --> CalcStats[통계 계산]
    CalcStats --> SaveStats[(통계 저장)]
    SaveStats --> NotifySlack[Slack 알림 전송]
    NotifySlack --> End([종료])

    Playing --> MonitorStopped{정지 감지?<br/>매분 정각}
    MonitorStopped -->|Stopped| CheckRetry{재시도 가능?}
    CheckRetry -->|Yes| Retry[재시도<br/>retryCount++]
    CheckRetry -->|No| Cancel[취소<br/>status=cancel]
    Retry --> StartTest
    Cancel --> End

    style Start fill:#e3fafc
    style End fill:#ffe3e3
    style Create fill:#d3f9d8
    style Complete fill:#d3f9d8
    style Playing fill:#fff3bf
    style Cancel fill:#ffe3e3
```

## 테스트 생성 프로세스

```mermaid
flowchart LR
    Start([사용자 요청]) --> Validate{파라미터 검증}
    Validate -->|실패| Error400[400 Bad Request]
    Validate -->|성공| GenUID[UUID 생성]

    GenUID --> CreateEntity[AITest 엔티티 생성<br/>status=reserved]
    CreateEntity --> SaveAITest[(ai_test 저장)]

    SaveAITest --> CreateSets[테스트 세트 생성<br/>playCount만큼]
    CreateSets --> SaveSets[(ai_test_set 저장)]

    SaveSets --> SendDatabricks[Databricks에<br/>메타 정보 전송]
    SendDatabricks --> Success[200 OK<br/>AITest 반환]

    style Start fill:#e3fafc
    style Error400 fill:#ffe3e3
    style Success fill:#d3f9d8
```

## 예약된 테스트 시작 프로세스

```mermaid
flowchart TB
    Trigger([스케줄러 트리거<br/>매분 30초]) --> Query{예약된 테스트<br/>세트 조회}
    Query -->|없음| End([종료])
    Query -->|있음| Loop[각 테스트 세트 처리]

    Loop --> UpdateStatus[status 변경<br/>reserved → wait]
    UpdateStatus --> GetStageData[맵 데이터 조회]
    GetStageData --> PrepareCommand[AI 엔진 명령 준비]

    PrepareCommand --> ConnectWS{WebSocket 연결}
    ConnectWS -->|실패| LogError[오류 로그 기록]
    ConnectWS -->|성공| SendCommand[AI 엔진에 명령 전송]

    SendCommand --> UpdateAITest[(AITest 업데이트<br/>status=wait)]
    UpdateAITest --> NextSet{다음 세트?}

    NextSet -->|Yes| Loop
    NextSet -->|No| End
    LogError --> NextSet

    style Trigger fill:#e3fafc
    style End fill:#d3f9d8
```

## 실시간 데이터 수신 프로세스

```mermaid
flowchart TB
    Receive([WebSocket 메시지 수신]) --> Parse[JSON 파싱]
    Parse --> CheckType{메시지 타입}

    CheckType -->|PLAY_DATA| PlayData[플레이 데이터 처리]
    CheckType -->|COMPLETE| CompleteData[완료 데이터 처리]
    CheckType -->|ERROR| ErrorData[에러 처리]

    PlayData --> ExtractInfo[정보 추출<br/>turn, score, combo]
    ExtractInfo --> SavePlayInfo[(ai_test_play_info 저장)]
    SavePlayInfo --> UpdateTurn[(turn, updateTime 업데이트)]
    UpdateTurn --> End([대기])

    CompleteData --> ExtractResult[결과 추출<br/>clearCount, failGoal]
    ExtractResult --> CalcStats[통계 계산]
    CalcStats --> SaveComplete[(ai_test_complete 저장)]
    SaveComplete --> SaveStats[(ai_test_statistics 저장)]
    SaveStats --> UpdateComplete[(AITest status=complete)]
    UpdateComplete --> End

    ErrorData --> LogError[에러 로그 기록]
    LogError --> UpdateError[(AITest에 에러 기록)]
    UpdateError --> End

    style Receive fill:#e3fafc
    style End fill:#d3f9d8
```

## 정지된 테스트 감지 및 재시도 프로세스

```mermaid
flowchart TB
    Trigger([스케줄러 트리거<br/>매분 정각]) --> Query{정지된 테스트 조회<br/>30분 미업데이트}
    Query -->|없음| End([종료])
    Query -->|있음| Loop[각 테스트 처리]

    Loop --> CheckRetry{재시도 횟수<br/>< MAX_RETRY?}

    CheckRetry -->|Yes| IncrementRetry[retryCount++<br/>lastRetryTime 업데이트]
    IncrementRetry --> ResetStatus[status 초기화]
    ResetStatus --> Reconnect[WebSocket 재연결]
    Reconnect --> ResendCommand[AI 엔진에 재전송]
    ResendCommand --> LogRetry[재시도 로그 기록]
    LogRetry --> NextTest{다음 테스트?}

    CheckRetry -->|No| CancelTest[status=cancel<br/>canceled=true]
    CancelTest --> SendSlack[Slack 에러 알림]
    SendSlack --> LogCancel[취소 로그 기록]
    LogCancel --> NextTest

    NextTest -->|Yes| Loop
    NextTest -->|No| End

    style Trigger fill:#e3fafc
    style End fill:#d3f9d8
    style CancelTest fill:#ffe3e3
```

## 완료 알림 전송 프로세스

```mermaid
flowchart TB
    Trigger([스케줄러 트리거<br/>매분 10초]) --> Query{완료되었으나<br/>미알림 테스트 조회}
    Query -->|없음| End([종료])
    Query -->|있음| Loop[각 테스트 처리]

    Loop --> GetStats[통계 데이터 조회]
    GetStats --> SendDatabricks[Databricks에<br/>통계 저장]

    SendDatabricks --> CheckSuccess{저장 성공?}
    CheckSuccess -->|실패| LogError[에러 로그]
    CheckSuccess -->|성공| PrepareMessage[Slack 메시지 준비]

    PrepareMessage --> FormatMessage[메시지 포맷팅<br/>clearRate, avgScore 등]
    FormatMessage --> SendSlack[Slack 전송]

    SendSlack --> UpdateFlag[(notified=true 업데이트)]
    LogError --> NextTest
    UpdateFlag --> NextTest{다음 테스트?}

    NextTest -->|Yes| Loop
    NextTest -->|No| End

    style Trigger fill:#e3fafc
    style End fill:#d3f9d8
```

## 테스트 취소 프로세스

```mermaid
flowchart LR
    Start([사용자 취소 요청]) --> GetTest[AITest 조회]
    GetTest --> Validate{상태 검증}

    Validate -->|이미 완료됨| Error400[400 Bad Request<br/>취소 불가]
    Validate -->|취소 가능| SendCancel[WebSocket으로<br/>취소 명령 전송]

    SendCancel --> UpdateStatus[(status=cancel<br/>canceled=true)]
    UpdateStatus --> LogCancel[취소 로그 기록]
    LogCancel --> Success[200 OK]

    style Start fill:#e3fafc
    style Error400 fill:#ffe3e3
    style Success fill:#d3f9d8
```

## 상태 전이 다이어그램

```mermaid
stateDiagram-v2
    [*] --> reserved : 테스트 생성
    reserved --> wait : 스케줄러가 시작
    wait --> complete : 테스트 완료
    wait --> cancel : 사용자 취소 또는<br/>최대 재시도 초과
    wait --> wait : 정지 감지 후 재시도
    complete --> [*]
    cancel --> [*]

    note right of reserved
        예약 상태
        대기 중
    end note

    note right of wait
        실행 중
        AI 플레이 중
    end note

    note right of complete
        완료
        통계 생성됨
    end note

    note right of cancel
        취소됨
        중단됨
    end note
```

## 문서 정보

- **작성일**: 2026-01-11
- **버전**: 1.0
- **관련 문서**:
  - [AI Test 개요](./README.md)
  - [클래스 다이어그램](./class-diagram.md)
  - [시퀀스 다이어그램](./sequence-diagram.md)
