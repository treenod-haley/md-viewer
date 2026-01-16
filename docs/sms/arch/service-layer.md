# 서비스 계층 (Service Layer)

## 개요

서비스 계층은 **비즈니스 로직을 처리하고 트랜잭션을 관리**하는 Business Layer입니다.

## 서비스 목록

| 서비스 | 인터페이스 | 구현체 | 주요 기능 |
|--------|-----------|--------|---------|
| AI Test | AITestService | AITestServiceImpl | AI 자동 테스트 |
| Stage Storage | StageListService | StageListServiceImpl | 맵 저장소 관리 |
| Play Log | PlayLogService | PlayLogServiceImpl | 플레이 로그 분석 |
| Archive | ArchiveService | ArchiveServiceImpl | 아카이브 관리 |
| Workspace | WorkspaceService | WorkspaceServiceImpl | 워크스페이스 |
| Map History | MapHistoryService | MapHistoryServiceImpl | 맵 히스토리 |
| Replay | ReplayService | ReplayServiceImpl | 리플레이 |
| User | UserService | UserServiceImpl | 사용자 관리 |
| Service List | ServiceListService | ServiceListServiceImpl | 서비스 목록 |

**총 13개 서비스** (인터페이스 + 구현체)

## 서비스 구조

```java
// Interface
public interface StageListService {
    StageList getStage(String service, String fileName, Integer version);
    void save(StageList stage);
    List<StageList> search(StageSearchCondition condition);
}

// Implementation
@Service
@RequiredArgsConstructor
public class StageListServiceImpl implements StageListService {

    private final StageListDao stageListDao;
    private final S3Service s3Service;

    @Override
    @Transactional(readOnly = true)
    public StageList getStage(String service, String fileName, Integer version) {
        return stageListDao.findByServiceAndFileNameAndVersion(service, fileName, version);
    }

    @Override
    @Transactional
    public void save(StageList stage) {
        // 비즈니스 로직
        stage.setUpdateTime(new Date());
        stageListDao.save(stage);
    }
}
```

## 트랜잭션 관리

### @Transactional 사용

```java
@Service
public class AITestServiceImpl {

    // 읽기 전용 트랜잭션
    @Transactional(readOnly = true)
    public List<AITest> getAllTests() {
        return aiTestDao.findAll();
    }

    // 쓰기 트랜잭션
    @Transactional
    public void createAITest(AITest aiTest) {
        aiTestDao.save(aiTest);
        databricksUtil.saveMetaInfo(aiTest);
    }

    // 새 트랜잭션 생성
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void updateStatus(String uid, String status) {
        AITest aiTest = aiTestDao.findById(uid).orElseThrow();
        aiTest.setStatus(status);
    }
}
```

## 주요 서비스 상세

자세한 내용은 [기능별 상세 문서](../features/README.md)를 참조하세요.

## 문서 정보

- **작성일**: 2026-01-11
- **버전**: 1.0
- **관련 문서**:
  - [레이어별 구조](./layer-structure.md)
  - [컨트롤러 계층](./controller-layer.md)
  - [DAO 계층](./dao-layer.md)
