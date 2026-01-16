# 컨트롤러 계층 (Controller Layer)

## 개요

컨트롤러 계층은 **HTTP 요청을 받아 비즈니스 로직을 호출하고 응답을 반환**하는 Presentation Layer입니다.

## 컨트롤러 분류

### 1. REST API Controller
**목적**: RESTful API 제공 (JSON 응답)

**패키지**: `com.treenod.sms.controller.api`

**컨트롤러 목록**:
- `StageAPIController` - 맵 저장소 API
- `AITestAPIController` - AI 테스트 결과 API
- `PlayLogAPIController` - 플레이 로그 API
- `AdminAPIController` - 관리자 API
- `ReplayAPIController` - 리플레이 API

### 2. AJAX Controller
**목적**: 비동기 요청 처리 (AJAX)

**패키지**: `com.treenod.sms.controller.ajax`

**컨트롤러 목록**:
- `AITestAjaxController` - AI 테스트 관리
- `ArchiveAjaxController` - 아카이브 관리
- `MapHistoryAjaxController` - 맵 히스토리
- `PlayLogAjaxController` - 플레이 로그
- `WorkspaceAjaxController` - 워크스페이스
- `ClearRatePredictModelAjaxController` - 예측 모델

### 3. Page Controller
**목적**: 웹 페이지 렌더링 (JSP)

**패키지**: `com.treenod.sms.controller`

**컨트롤러**:
- `DefaultController` - 페이지 라우팅

### 4. Exception Handler
**목적**: 전역 예외 처리

**패키지**: `com.treenod.sms.controller`

**컨트롤러**:
- `ExceptionController` - 예외 처리

## 컨트롤러 구조

```mermaid
classDiagram
    class Controller {
        <<interface>>
        +handleRequest()
    }

    class RestAPIController {
        @RestController
        @RequestMapping("/api")
        +@GetMapping
        +@PostMapping
        +@PutMapping
        +@DeleteMapping
    }

    class AjaxController {
        @RestController
        @RequestMapping("/ajax")
        +@GetMapping
        +@PostMapping
    }

    class PageController {
        @Controller
        @RequestMapping("/")
        +@GetMapping
        +returns ModelAndView
    }

    Controller <|-- RestAPIController
    Controller <|-- AjaxController
    Controller <|-- PageController
```

## 주요 컨트롤러 상세

### 1. StageAPIController

**목적**: 맵 저장소 API 제공

**경로**: `/api/stage/*`

**주요 엔드포인트**:

| 메서드 | 경로 | 기능 |
|--------|------|------|
| GET | `/api/stage/load` | 맵 파일 로드 |
| POST | `/api/stage/save` | 맵 파일 저장 |
| POST | `/api/stage/delete` | 맵 파일 삭제 |
| GET | `/api/stage/search` | 맵 검색 |
| POST | `/api/stage/export` | 맵 내보내기 |
| POST | `/api/stage/bulkDownload` | 대량 다운로드 |

**예시 코드**:
```java
@RestController
@RequestMapping("/api/stage")
@CheckAPIAuthentication // ✅ API 인증 필수
public class StageAPIController {

    @Autowired
    private StageListService stageListService;

    /**
     * 맵 파일 로드
     */
    @GetMapping("/load")
    public ResponseEntity<?> load(
            @RequestParam String service,
            @RequestParam String fileName,
            @RequestParam(required = false) Integer version,
            @RequestParam(required = false) Boolean encrypted) {

        // 파라미터 검증
        if (StringUtils.isEmpty(service) || StringUtils.isEmpty(fileName)) {
            return CustomResponseEntityUtil.badRequest("필수 파라미터 누락");
        }

        // 서비스 호출
        StageList stage = stageListService.getStage(service, fileName, version);

        if (stage == null) {
            return CustomResponseEntityUtil.notFound("맵을 찾을 수 없습니다");
        }

        // 응답 생성
        return CustomResponseEntityUtil.ok(stage);
    }

    /**
     * 맵 파일 저장
     */
    @PostMapping("/save")
    public ResponseEntity<?> save(@RequestBody StageSaveRequest request) {
        try {
            stageListService.save(request);
            return CustomResponseEntityUtil.ok("저장 성공");
        } catch (Exception e) {
            return CustomResponseEntityUtil.internalServerError(e.getMessage());
        }
    }
}
```

---

### 2. AITestAjaxController

**목적**: AI 테스트 관리 AJAX API

**경로**: `/ajax/aiTest/*`

**주요 엔드포인트**:

| 메서드 | 경로 | 기능 |
|--------|------|------|
| POST | `/ajax/aiTest/create` | AI 테스트 생성 |
| POST | `/ajax/aiTest/cancel` | AI 테스트 취소 |
| GET | `/ajax/aiTest/result` | 테스트 결과 조회 |
| GET | `/ajax/aiTest/list` | 테스트 목록 조회 |

**예시 코드**:
```java
@RestController
@RequestMapping("/ajax/aiTest")
public class AITestAjaxController {

    @Autowired
    private AITestService aiTestService;

    /**
     * AI 테스트 생성
     */
    @PostMapping("/create")
    public ResponseEntity<?> create(@RequestBody AITestCreateRequest request) {
        // 권한 체크
        if (!hasPermission()) {
            return ResponseEntity.status(403).build();
        }

        // 테스트 생성
        AITest aiTest = aiTestService.createAITest(request);

        return ResponseEntity.ok(aiTest);
    }

    /**
     * AI 테스트 취소
     */
    @PostMapping("/cancel")
    public ResponseEntity<?> cancel(@RequestParam String uid) {
        aiTestService.cancelAITest(uid);
        return ResponseEntity.ok("취소 완료");
    }
}
```

---

### 3. DefaultController

**목적**: 웹 페이지 라우팅

**경로**: `/*`

**주요 엔드포인트**:

| 메서드 | 경로 | 기능 |
|--------|------|------|
| GET | `/` | 메인 페이지 |
| GET | `/aiTest/{service}` | AI 테스트 페이지 |
| GET | `/stageStorage/{service}` | 맵 저장소 페이지 |
| GET | `/playLog/{service}` | 플레이 로그 페이지 |
| GET | `/archive/{service}` | 아카이브 페이지 |
| GET | `/workspace/mapManagement` | 워크스페이스 |

**예시 코드**:
```java
@Controller
public class DefaultController {

    /**
     * AI 테스트 페이지
     */
    @MenuSetting // ✅ AOP: 메뉴 설정
    @CheckPageAccessAuthority // ✅ AOP: 페이지 권한 체크
    @GetMapping("/aiTest/{service}")
    public ModelAndView aiTest(@PathVariable String service) {
        ModelAndView mav = new ModelAndView("aiTest"); // JSP 뷰
        mav.addObject("service", service);
        return mav;
    }

    /**
     * 맵 저장소 페이지
     */
    @MenuSetting
    @CheckPageAccessAuthority
    @GetMapping("/stageStorage/{service}")
    public ModelAndView stageStorage(@PathVariable String service) {
        ModelAndView mav = new ModelAndView("stageStorage");
        mav.addObject("service", service);
        return mav;
    }
}
```

---

### 4. ExceptionController

**목적**: 전역 예외 처리

**예시 코드**:
```java
@ControllerAdvice
public class ExceptionController {

    private static final Logger logger = LoggerFactory.getLogger(ExceptionController.class);

    /**
     * 권한 없음 예외
     */
    @ExceptionHandler(PermissionDeniedException.class)
    public ResponseEntity<?> handlePermissionDenied(PermissionDeniedException e) {
        logger.error("권한 없음: {}", e.getMessage());
        return ResponseEntity.status(403).body("접근 권한이 없습니다");
    }

    /**
     * API 인증 실패 예외
     */
    @ExceptionHandler(APINotAuthenticatedException.class)
    public ResponseEntity<?> handleAPINotAuthenticated(APINotAuthenticatedException e) {
        logger.error("API 인증 실패: {}", e.getMessage());
        return ResponseEntity.status(401).body("API 인증에 실패했습니다");
    }

    /**
     * 일반 예외
     */
    @ExceptionHandler(Exception.class)
    public ResponseEntity<?> handleException(Exception e) {
        logger.error("예외 발생", e);
        return ResponseEntity.status(500).body("서버 오류가 발생했습니다");
    }
}
```

## 요청 처리 흐름

```mermaid
sequenceDiagram
    participant Client
    participant Controller
    participant AOP
    participant Service
    participant DAO

    Client->>Controller: HTTP 요청
    Controller->>AOP: @CheckAPIAuthentication
    AOP->>AOP: API 키 검증
    alt 인증 실패
        AOP-->>Client: 401 Unauthorized
    end
    AOP->>Controller: 인증 성공
    Controller->>Controller: 파라미터 검증
    alt 검증 실패
        Controller-->>Client: 400 Bad Request
    end
    Controller->>Service: 비즈니스 로직 호출
    Service->>DAO: 데이터 접근
    DAO-->>Service: 데이터 반환
    Service-->>Controller: 결과 반환
    Controller->>Controller: 응답 생성 (DTO)
    Controller-->>Client: HTTP 응답 (JSON)
```

## AOP를 통한 횡단 관심사

컨트롤러에서 사용하는 주요 AOP 어노테이션:

### 1. @CheckAPIAuthentication
**목적**: API 키 검증

**작동 방식**:
```java
@Aspect
public class ControllerAOP {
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
}
```

### 2. @MenuSetting
**목적**: 사용자 역할별 메뉴 설정

### 3. @CheckPageAccessAuthority
**목적**: 페이지 접근 권한 체크

### 4. @PageViewLogging
**목적**: 페이지 조회 로그 기록

### 5. @CheckExecutionTime
**목적**: 메서드 실행 시간 측정

## 응답 유틸리티

### CustomResponseEntityUtil

**목적**: 일관된 HTTP 응답 생성

**예시**:
```java
public class CustomResponseEntityUtil {

    public static ResponseEntity<?> ok(Object body) {
        return ResponseEntity.ok(body);
    }

    public static ResponseEntity<?> badRequest(String message) {
        return ResponseEntity.badRequest().body(message);
    }

    public static ResponseEntity<?> notFound(String message) {
        return ResponseEntity.status(404).body(message);
    }

    public static ResponseEntity<?> internalServerError(String message) {
        return ResponseEntity.status(500).body(message);
    }
}
```

## 파라미터 검증

### 1. @Valid를 통한 검증

```java
@PostMapping("/save")
public ResponseEntity<?> save(@Valid @RequestBody StageSaveRequest request) {
    // @Valid가 검증 수행
    stageListService.save(request);
    return ResponseEntity.ok("저장 성공");
}
```

### 2. 수동 검증

```java
@GetMapping("/load")
public ResponseEntity<?> load(@RequestParam String service,
                               @RequestParam String fileName) {
    // 수동 검증
    if (StringUtils.isEmpty(service) || StringUtils.isEmpty(fileName)) {
        return CustomResponseEntityUtil.badRequest("필수 파라미터 누락");
    }

    // 비즈니스 로직
    StageList stage = stageListService.getStage(service, fileName);
    return CustomResponseEntityUtil.ok(stage);
}
```

## DTO (Data Transfer Object)

### Request DTO

```java
@Getter
@Setter
public class StageSaveRequest {
    private String service;
    private String fileName;
    private Integer version;
    private String data; // XML 데이터
    private String mode;
    private String gimmicks;
    private String goal;
    // ... 기타 필드
}
```

### Response DTO

```java
@Getter
@Setter
public class StageResponse {
    private String service;
    private String fileName;
    private Integer version;
    private String imagePath;
    private String mode;
    private Date updateTime;
    // ... 기타 필드

    public StageResponse(StageList entity) {
        this.service = entity.getService();
        this.fileName = entity.getFileName();
        this.version = entity.getVersion();
        this.imagePath = entity.getImagePath();
        this.mode = entity.getMode();
        this.updateTime = entity.getUpdateTime();
    }
}
```

## HTTP 상태 코드 사용

| 상태 코드 | 사용 시나리오 |
|----------|-------------|
| **200 OK** | 성공적인 GET, PUT, PATCH |
| **201 Created** | 성공적인 POST (리소스 생성) |
| **204 No Content** | 성공적인 DELETE |
| **400 Bad Request** | 파라미터 검증 실패 |
| **401 Unauthorized** | API 인증 실패 |
| **403 Forbidden** | 권한 없음 |
| **404 Not Found** | 리소스를 찾을 수 없음 |
| **500 Internal Server Error** | 서버 오류 |

## 테스트

### Controller 단위 테스트

```java
@WebMvcTest(StageAPIController.class)
class StageAPIControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private StageListService stageListService;

    @Test
    void testLoadStage() throws Exception {
        // Given
        StageList stage = new StageList();
        stage.setService("linkpang");
        stage.setFileName("test.xml");

        when(stageListService.getStage(any(), any(), any()))
            .thenReturn(stage);

        // When & Then
        mockMvc.perform(get("/api/stage/load")
                .param("service", "linkpang")
                .param("fileName", "test.xml"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.fileName").value("test.xml"));
    }
}
```

## 모범 사례 (Best Practices)

### ✅ DO

1. **Service에 비즈니스 로직 위임**:
   ```java
   @PostMapping("/save")
   public ResponseEntity<?> save(@RequestBody Request request) {
       stageListService.save(request); // ✅ Service 호출
       return ResponseEntity.ok("저장 성공");
   }
   ```

2. **DTO 사용**:
   ```java
   @GetMapping("/load")
   public ResponseEntity<?> load(@RequestParam String service) {
       StageList entity = stageListService.getStage(service);
       return ResponseEntity.ok(new StageResponse(entity)); // ✅ DTO 변환
   }
   ```

3. **명확한 응답 상태 코드**:
   ```java
   if (entity == null) {
       return ResponseEntity.notFound().build(); // ✅ 404
   }
   ```

### ❌ DON'T

1. **비즈니스 로직 포함 금지**:
   ```java
   @PostMapping("/save")
   public ResponseEntity<?> save(@RequestBody Request request) {
       // ❌ 컨트롤러에서 직접 계산
       int total = request.getItems().stream()
           .mapToInt(Item::getPrice).sum();
       // ...
   }
   ```

2. **Entity 직접 반환 금지**:
   ```java
   @GetMapping("/load")
   public ResponseEntity<?> load() {
       return ResponseEntity.ok(stageListDao.findById(1L)); // ❌ Entity 직접 반환
   }
   ```

3. **DAO 직접 호출 금지**:
   ```java
   @Autowired
   private StageListDao stageListDao; // ❌ DAO 직접 의존

   @GetMapping("/load")
   public ResponseEntity<?> load() {
       return ResponseEntity.ok(stageListDao.findAll()); // ❌ 레이어 위반
   }
   ```

## 문서 정보

- **작성일**: 2026-01-11
- **버전**: 1.0
- **관련 문서**:
  - [레이어별 구조](./layer-structure.md)
  - [서비스 계층](./service-layer.md)
  - [횡단 관심사 (AOP)](./cross-cutting-concerns.md)
