# 레이어별 구조

## Layered Architecture 개요

Stage Management System은 **Layered Architecture** (계층형 아키텍처) 패턴을 따릅니다.

### 핵심 원칙

1. **Separation of Concerns** (관심사의 분리)
   - 각 계층은 고유한 책임을 가짐
   - 한 계층의 변경이 다른 계층에 미치는 영향 최소화

2. **Dependency Rule** (의존성 규칙)
   - 상위 계층 → 하위 계층 의존 (허용)
   - 하위 계층 → 상위 계층 의존 (금지)

3. **Layer Independence** (계층 독립성)
   - 각 계층은 독립적으로 테스트 가능
   - 구현체 교체 가능 (Interface 기반)

## 전체 계층 구조

```mermaid
graph TB
    subgraph "Presentation Layer<br/>(프레젠테이션 계층)"
        direction TB
        View[View<br/>JSP, React]
        Controller[Controller<br/>Spring MVC]
    end

    subgraph "Business Layer<br/>(비즈니스 계층)"
        direction TB
        AOP[AOP/Aspect<br/>횡단 관심사]
        Service[Service<br/>비즈니스 로직]
    end

    subgraph "Persistence Layer<br/>(영속성 계층)"
        direction TB
        DAO[DAO/Repository<br/>데이터 접근]
        JPA[Spring Data JPA<br/>ORM]
    end

    subgraph "Domain Layer<br/>(도메인 계층)"
        Entity[Entity<br/>도메인 모델]
    end

    subgraph "Infrastructure Layer<br/>(인프라 계층)"
        DB[(MySQL)]
        S3[Amazon S3]
        Cache[Cache]
    end

    View --> Controller
    Controller --> AOP
    AOP --> Service
    Service --> DAO
    DAO --> JPA
    JPA --> Entity
    Entity --> DB
    Service --> S3
    Service --> Cache

    style View fill:#e3fafc
    style Controller fill:#4dabf7
    style Service fill:#51cf66
    style DAO fill:#ffd43b
    style Entity fill:#ff6b6b
    style DB fill:#4479a1,color:#fff
```

## 각 계층의 역할과 책임

### 1. Presentation Layer (프레젠테이션 계층)

**역할**: 사용자 인터페이스 및 요청/응답 처리

**책임**:
- HTTP 요청 수신 및 검증
- 요청 파라미터 파싱
- 비즈니스 로직 호출 (Service 호출)
- HTTP 응답 생성 (JSON, JSP 등)
- 예외 처리 및 에러 응답

**구성 요소**:
```
- View (JSP, React)
- Controller (Spring MVC)
  - REST API Controller
  - AJAX Controller
  - Page Controller
- Exception Handler
```

**규칙**:
- ✅ 비즈니스 로직은 Service에 위임
- ❌ 직접 DAO/Repository 호출 금지
- ❌ Entity를 직접 반환 금지 (DTO 사용)
- ✅ HTTP 관련 로직만 포함

**예시**:
```java
@RestController
@RequestMapping("/api/stage")
public class StageAPIController {

    @Autowired
    private StageListService stageListService; // ✅ Service 의존

    @GetMapping("/load")
    public ResponseEntity<?> load(@RequestParam String service,
                                   @RequestParam String fileName) {
        // ✅ 파라미터 검증
        if (StringUtils.isEmpty(service) || StringUtils.isEmpty(fileName)) {
            return ResponseEntity.badRequest().build();
        }

        // ✅ Service에 위임
        StageList stage = stageListService.getStage(service, fileName);

        // ✅ DTO로 변환하여 반환
        return ResponseEntity.ok(new StageDTO(stage));
    }
}
```

---

### 2. Business Layer (비즈니스 계층)

**역할**: 비즈니스 로직 처리 및 트랜잭션 관리

**책임**:
- 핵심 비즈니스 로직 구현
- 트랜잭션 관리
- 도메인 규칙 적용
- 여러 DAO 조합
- 외부 서비스 연동

**구성 요소**:
```
- Service Interface
- Service Implementation
- AOP/Aspect (횡단 관심사)
- Security (인증/권한)
```

**규칙**:
- ✅ 비즈니스 로직은 Service에 집중
- ✅ Interface 기반 설계
- ✅ @Transactional로 트랜잭션 관리
- ❌ HTTP 관련 로직 금지 (HttpServletRequest 등)
- ✅ 여러 DAO 조합 가능

**예시**:
```java
@Service
public class StageListServiceImpl implements StageListService {

    @Autowired
    private StageListDao stageListDao;

    @Autowired
    private S3Service s3Service;

    @Transactional
    @Override
    public void saveStage(StageList stage, MultipartFile image) {
        // ✅ 비즈니스 로직
        stage.setUpdateTime(new Date());
        stage.setLastVersion(true);

        // ✅ 이전 버전 처리
        stageListDao.updatePreviousVersions(stage.getService(),
                                             stage.getFileName());

        // ✅ 맵 데이터 저장
        stageListDao.save(stage);

        // ✅ 이미지 S3 업로드
        if (image != null) {
            String imageUrl = s3Service.upload(image);
            stage.setImagePath(imageUrl);
        }
    }
}
```

---

### 3. Persistence Layer (영속성 계층)

**역할**: 데이터베이스 접근 및 영속성 관리

**책임**:
- CRUD 작업
- 쿼리 실행 (JPA, QueryDSL)
- 트랜잭션 전파
- Entity 영속화
- 성능 최적화 (캐시, Batch)

**구성 요소**:
```
- DAO/Repository Interface (JpaRepository)
- DAO Implementation (Custom Query)
- QueryDSL (동적 쿼리)
- Spring Data JPA
- Hibernate (ORM)
```

**규칙**:
- ✅ 데이터 접근 로직만 포함
- ❌ 비즈니스 로직 금지
- ✅ JpaRepository 상속으로 기본 CRUD
- ✅ Custom Impl로 복잡한 쿼리
- ✅ QueryDSL로 동적 쿼리

**예시**:
```java
// Interface (JpaRepository)
public interface StageListDao extends JpaRepository<StageList, Long> {
    // ✅ Spring Data JPA 기본 메서드 자동 생성
    List<StageList> findByServiceAndFileName(String service, String fileName);
}

// Custom Implementation (QueryDSL)
@Repository
public class StageListDaoImpl {

    @Autowired
    private JPAQueryFactory queryFactory;

    public List<StageList> searchByConditions(StageSearchCondition condition) {
        // ✅ 동적 쿼리
        QStageList qStage = QStageList.stageList;

        return queryFactory
            .selectFrom(qStage)
            .where(
                eqService(condition.getService()),
                containsFileName(condition.getFileName()),
                eqMode(condition.getMode())
            )
            .orderBy(qStage.updateTime.desc())
            .fetch();
    }
}
```

---

### 4. Domain Layer (도메인 계층)

**역할**: 도메인 모델 및 비즈니스 개념 표현

**책임**:
- 엔티티 정의 (JPA Entity)
- 도메인 로직 (Entity 메서드)
- 엔티티 간 관계 정의
- 값 객체 (Value Object)

**구성 요소**:
```
- JPA Entity (@Entity)
- Embedded Types (@Embeddable)
- Enums
```

**규칙**:
- ✅ 도메인 개념 표현
- ✅ 간단한 도메인 로직 포함 가능
- ❌ 외부 서비스 호출 금지
- ❌ 다른 Entity의 Repository 주입 금지
- ✅ 불변성 유지 (Immutable)

**예시**:
```java
@Entity
@Table(name = "stage_list")
@Getter
@Setter
@NoArgsConstructor
public class StageList {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "service", nullable = false)
    private String service;

    @Column(name = "file_name", nullable = false)
    private String fileName;

    @Column(name = "version", nullable = false)
    private Integer version;

    @Lob
    @Column(name = "data", columnDefinition = "LONGBLOB")
    private byte[] data;

    @Column(name = "is_last_version")
    private Boolean lastVersion;

    @Column(name = "update_time")
    private Date updateTime;

    // ✅ 도메인 로직: 맵 데이터 압축/해제
    public void setCompressedData(String xmlData) {
        this.data = StageCompressUtil.compress(xmlData);
    }

    public String getDecompressedData() {
        return StageCompressUtil.decompress(this.data);
    }

    // ✅ 도메인 로직: 버전 키 생성
    public String getVersionKey() {
        return String.format("%s_%s_v%d", service, fileName, version);
    }
}
```

---

### 5. Infrastructure Layer (인프라 계층)

**역할**: 외부 시스템 및 기술적 관심사

**책임**:
- 데이터베이스 (MySQL)
- 파일 저장소 (S3)
- 캐시 (Caffeine)
- 외부 API (Databricks, Slack 등)
- 설정 (Config)

**구성 요소**:
```
- Database (MySQL)
- File Storage (S3)
- Cache (Caffeine)
- External APIs
- Configuration Classes
```

---

## 계층 간 통신 규칙

### 허용되는 의존성

```mermaid
graph LR
    Controller --> Service
    Service --> DAO
    DAO --> Entity
    Entity --> DB[Database]

    Service --> S3[S3]
    Service --> Cache[Cache]

    style Controller fill:#4dabf7
    style Service fill:#51cf66
    style DAO fill:#ffd43b
    style Entity fill:#ff6b6b
```

### 금지되는 의존성

```mermaid
graph LR
    Controller -.->|❌ 금지| DAO
    Controller -.->|❌ 금지| Entity
    Service -.->|❌ 금지| Controller
    DAO -.->|❌ 금지| Service
    Entity -.->|❌ 금지| Service

    style Controller fill:#4dabf7
    style Service fill:#51cf66
    style DAO fill:#ffd43b
    style Entity fill:#ff6b6b
```

### 의존성 규칙 요약

| From → To | Controller | Service | DAO | Entity |
|-----------|-----------|---------|-----|--------|
| **Controller** | ❌ | ✅ | ❌ | ❌ |
| **Service** | ❌ | ✅ | ✅ | ✅ |
| **DAO** | ❌ | ❌ | ❌ | ✅ |
| **Entity** | ❌ | ❌ | ❌ | ✅ |

## DTO (Data Transfer Object) 사용

### DTO의 역할

```mermaid
graph LR
    Client[클라이언트] -->|Request DTO| Controller
    Controller -->|DTO → Domain| Service
    Service -->|Domain Logic| DAO
    DAO -->|Entity| Service
    Service -->|Domain → DTO| Controller
    Controller -->|Response DTO| Client

    style Controller fill:#4dabf7
    style Service fill:#51cf66
    style DAO fill:#ffd43b
```

### DTO 사용 이유

1. **계층 간 데이터 전달**:
   - Entity는 영속성 컨텍스트와 연결되어 있어 직접 노출하면 안 됨
   - DTO는 순수한 데이터 전달 객체

2. **불필요한 정보 숨김**:
   - 민감한 정보 제외 (비밀번호 등)
   - 필요한 필드만 선택적 노출

3. **순환 참조 방지**:
   - Entity 간 양방향 관계에서 JSON 직렬화 시 순환 참조 발생
   - DTO로 변환하여 해결

4. **API 버전 관리**:
   - Entity 변경이 API 응답에 직접 영향 주지 않음
   - DTO로 API 인터페이스 안정성 유지

### DTO 예시

```java
// Entity (내부 도메인)
@Entity
public class User {
    private Long id;
    private String email;
    private String password; // ❌ 외부 노출 금지
    private String name;
    private List<UserAuthentication> authentications;
}

// DTO (외부 인터페이스)
@Getter
@Setter
public class UserDTO {
    private Long id;
    private String email;
    // password 제외 ✅
    private String name;
    private List<String> roles; // ✅ 간소화

    public UserDTO(User user) {
        this.id = user.getId();
        this.email = user.getEmail();
        this.name = user.getName();
        this.roles = user.getAuthentications().stream()
            .map(UserAuthentication::getAuth)
            .collect(Collectors.toList());
    }
}
```

## 트랜잭션 관리

### 트랜잭션 전파

```mermaid
sequenceDiagram
    participant Controller
    participant ServiceA
    participant ServiceB
    participant DAO

    Controller->>ServiceA: 호출 (트랜잭션 시작)
    activate ServiceA
    ServiceA->>DAO: 데이터 조회
    DAO-->>ServiceA: Entity 반환
    ServiceA->>ServiceB: 다른 서비스 호출
    activate ServiceB
    ServiceB->>DAO: 데이터 저장
    ServiceB-->>ServiceA: 완료
    deactivate ServiceB
    ServiceA-->>Controller: 완료 (트랜잭션 커밋)
    deactivate ServiceA
```

### @Transactional 사용 원칙

1. **Service 계층에 적용**:
   ```java
   @Service
   public class StageListServiceImpl {
       @Transactional // ✅ Service 계층
       public void saveStage(StageList stage) {
           // 비즈니스 로직
       }
   }
   ```

2. **읽기 전용 트랜잭션**:
   ```java
   @Transactional(readOnly = true) // ✅ 성능 최적화
   public List<StageList> search(String service) {
       return stageListDao.findByService(service);
   }
   ```

3. **트랜잭션 전파**:
   - `REQUIRED` (기본값): 기존 트랜잭션 참여 또는 새로 생성
   - `REQUIRES_NEW`: 항상 새 트랜잭션 생성
   - `NESTED`: 중첩 트랜잭션

## 예외 처리 전략

### 계층별 예외 처리

```mermaid
graph TB
    Controller[Controller<br/>예외 처리 및 응답 생성]
    Service[Service<br/>비즈니스 예외 발생]
    DAO[DAO<br/>데이터 예외 발생]

    DAO -->|DataAccessException| Service
    Service -->|BusinessException| Controller
    Controller -->|HTTP 응답| Client[클라이언트]

    style Controller fill:#4dabf7
    style Service fill:#51cf66
    style DAO fill:#ffd43b
```

### 예외 처리 규칙

1. **체크 예외 → 언체크 예외 변환**:
   ```java
   try {
       // JDBC 작업
   } catch (SQLException e) {
       throw new DataAccessException("데이터 조회 실패", e); // ✅ 언체크 예외로 변환
   }
   ```

2. **비즈니스 예외 정의**:
   ```java
   public class PermissionDeniedException extends RuntimeException {
       // ✅ 비즈니스 예외
   }
   ```

3. **Controller에서 예외 처리**:
   ```java
   @ExceptionHandler(PermissionDeniedException.class)
   public ResponseEntity<?> handlePermissionDenied(PermissionDeniedException e) {
       return ResponseEntity.status(403).body(e.getMessage());
   }
   ```

## 의존성 주입 (Dependency Injection)

### 생성자 주입 (권장)

```java
@Service
@RequiredArgsConstructor // ✅ Lombok으로 생성자 자동 생성
public class AITestServiceImpl implements AITestService {

    private final AITestDao aiTestDao;
    private final DatabricksUtil databricksUtil;

    // 생성자 주입 (불변성 보장)
}
```

### 필드 주입 (비권장)

```java
@Service
public class AITestServiceImpl implements AITestService {

    @Autowired // ❌ 테스트 어려움, 순환 참조 가능
    private AITestDao aiTestDao;
}
```

## 테스트 전략

### 단위 테스트 (Unit Test)

```java
// Service 테스트
@ExtendWith(MockitoExtension.class)
class StageListServiceTest {

    @Mock
    private StageListDao stageListDao; // ✅ DAO Mock

    @InjectMocks
    private StageListServiceImpl stageListService;

    @Test
    void testGetStage() {
        // Given
        when(stageListDao.findById(1L))
            .thenReturn(Optional.of(new StageList()));

        // When
        StageList stage = stageListService.getStage(1L);

        // Then
        assertNotNull(stage);
    }
}
```

### 통합 테스트 (Integration Test)

```java
// Controller 통합 테스트
@SpringBootTest
@AutoConfigureMockMvc
class StageAPIControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @Test
    void testLoadStage() throws Exception {
        mockMvc.perform(get("/api/stage/load")
                .param("service", "linkpang")
                .param("fileName", "test.xml"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.fileName").value("test.xml"));
    }
}
```

## 문서 정보

- **작성일**: 2026-01-11
- **버전**: 1.0
- **관련 문서**:
  - [시스템 아키텍처](./system-architecture.md)
  - [컨트롤러 계층](./controller-layer.md)
  - [서비스 계층](./service-layer.md)
  - [DAO 계층](./dao-layer.md)
  - [도메인 계층](./domain-layer.md)
