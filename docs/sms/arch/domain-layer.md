# 도메인 계층 (Domain Layer)

## 개요

도메인 계층은 **비즈니스 개념을 표현하는 JPA Entity**로 구성됩니다.

## 주요 도메인 엔티티

### 1. AI Test 도메인

```
AITest (AI 테스트 정보)
├─ AITestSet (테스트 세트)
├─ AITestPlayInfo (플레이 정보)
├─ AITestComplete (완료 데이터)
├─ AITestStatistics (통계)
└─ AIPlayerConfig (플레이어 설정)
```

### 2. Stage Storage 도메인

```
StageList (맵 저장소)
├─ StageTag (태그)
└─ StageType (타입)
```

### 3. Play Log 도메인

```
PlayLog (플레이 로그)
├─ PlayLogClearStat (클리어 통계)
├─ PlayLogFilter (필터)
└─ PlayLogMode (모드)
```

## Entity 예시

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

    // 도메인 로직
    public String getVersionKey() {
        return String.format("%s_%s_v%d", service, fileName, version);
    }
}
```

## 엔티티 관계

```mermaid
erDiagram
    AITest ||--o{ AITestPlayInfo : has
    AITest ||--|| AITestSet : belongs_to
    AITest ||--o{ AITestStatistics : has
    AITest ||--o| AITestComplete : has

    StageList ||--o{ StageTag : has

    PlayLog ||--|| PlayLogFilter : has
    PlayLog ||--|| PlayLogMode : has

    User ||--o{ UserAuthentication : has
```

## 문서 정보

- **작성일**: 2026-01-11
- **버전**: 1.0
- **관련 문서**:
  - [레이어별 구조](./layer-structure.md)
  - [DAO 계층](./dao-layer.md)
