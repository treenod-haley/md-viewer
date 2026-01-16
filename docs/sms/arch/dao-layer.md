# DAO 계층 (Data Access Layer)

## 개요

DAO 계층은 **데이터베이스 접근 및 영속성 관리**를 담당하는 Persistence Layer입니다.

## DAO 구조

### Hybrid 패턴

```
JpaRepository (기본 CRUD) + Custom Impl (복잡한 쿼리)
```

### 예시

```java
// 1. JpaRepository 인터페이스
public interface AITestDao extends JpaRepository<AITest, String> {
    List<AITest> findByStatus(String status);
}

// 2. Custom Implementation
@Repository
public class AITestDaoImpl {

    @Autowired
    private JPAQueryFactory queryFactory;

    public List<AITest> searchWithConditions(AITestSearchCondition condition) {
        QAITest qAITest = QAITest.aITest;

        return queryFactory
            .selectFrom(qAITest)
            .where(
                eqService(condition.getService()),
                eqStatus(condition.getStatus())
            )
            .orderBy(qAITest.createTime.desc())
            .fetch();
    }
}
```

## QueryDSL 활용

### 동적 쿼리

```java
private BooleanExpression eqService(String service) {
    return StringUtils.hasText(service) ? qStage.service.eq(service) : null;
}

private BooleanExpression eqMode(String mode) {
    return StringUtils.hasText(mode) ? qStage.mode.eq(mode) : null;
}
```

## 성능 최적화

### 1. Fetch Join
```java
@Query("SELECT s FROM StageList s " +
       "LEFT JOIN FETCH s.tags " +
       "WHERE s.service = :service")
List<StageList> findByServiceWithTags(@Param("service") String service);
```

### 2. Paging
```java
public Page<StageList> search(StageSearchCondition condition, Pageable pageable) {
    return stageListDao.findAll(pageable);
}
```

## 문서 정보

- **작성일**: 2026-01-11
- **버전**: 1.0
- **관련 문서**:
  - [레이어별 구조](./layer-structure.md)
  - [서비스 계층](./service-layer.md)
  - [도메인 계층](./domain-layer.md)
