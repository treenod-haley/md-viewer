# 커밋 메시지 가이드라인

## 목적

명확하고 일관된 커밋 메시지를 작성하여 변경 이력을 효과적으로 관리하고, 코드 리뷰 및 문제 추적을 용이하게 합니다.

---

## 기본 원칙

### 1. 명확성 (Clarity)
- 무엇을 변경했는지 명확하게 기술
- 추상적인 표현 지양 (예: "수정", "리팩터링")

### 2. 간결성 (Conciseness)
- 제목은 50자 이내
- 본문은 72자마다 줄바꿈

### 3. 완전성 (Completeness)
- 변경 사유 포함
- 관련 티켓 번호 명시

### 4. 일관성 (Consistency)
- 정해진 형식 준수
- 용어 통일

---

## 커밋 메시지 형식

### 기본 구조

```
[티켓번호] 간단한 제목 (50자 이내)

- 변경 내용 1
- 변경 내용 2
- 변경 사유 및 배경
- 관련 이슈 또는 참고 자료
```

### 제목 (Subject)

#### 필수 요소
1. **티켓 번호**: `[#DATAANAL-XXXX]`
2. **요약**: 무엇을 변경했는지

#### 작성 규칙
- 50자 이내
- 명령형 동사 사용 (추가, 수정, 제거, 개선)
- 마침표 불필요
- 한글 또는 영문

#### ✅ 좋은 예시
```
[#DATAANAL-8440] Databricks RUNNING/PENDING 상태를 성공으로 처리
```

```
[#DATAANAL-8156] AI Test에 빈칸 블록 스위칭 기능 추가
```

#### ❌ 나쁜 예시
```
수정
```

```
리팩터링
```

```
버그 수정
```

---

### 본문 (Body)

#### 필수 요소
1. **변경 내용**: 무엇을 변경했는지
2. **변경 사유**: 왜 변경했는지
3. **영향 범위**: 어떤 부분에 영향을 주는지

#### 작성 규칙
- 72자마다 줄바꿈
- 불릿 포인트 사용
- 구체적으로 기술

#### ✅ 좋은 예시
```
[#DATAANAL-8440] Databricks RUNNING/PENDING 상태를 성공으로 처리

- Databricks API 호출 시 RUNNING/PENDING 상태도 성공으로 간주하도록 수정
- 기존에는 SUCCEEDED만 성공으로 처리하여 타임아웃이 자주 발생
- 비동기 처리 특성상 RUNNING/PENDING 상태는 정상 진행 중을 의미함

영향:
- AITestServiceImpl.java의 exportToBI 메서드
- Databricks SQL 실행 성공 판단 로직

관련 이슈: #DATAANAL-8440
```

#### ❌ 나쁜 예시
```
리팩터링

리팩터링 진행
```

---

## 커밋 유형별 가이드

### 1. 신규 기능 (Feature)

```
[#티켓번호] <기능명> 기능 추가

- 기능 설명
- 주요 변경 사항
- 비즈니스 가치

구현 내용:
- 추가된 클래스/메서드
- API 엔드포인트 (있는 경우)
```

**예시**:
```
[#DATAANAL-8121] AI 테스트 결과 Databricks 내보내기 기능 추가

- AI 테스트 완료 후 결과를 Databricks로 자동 전송
- BI 대시보드에서 실시간 통계 확인 가능
- 데이터 분석 자동화로 수동 작업 제거

구현 내용:
- AITestServiceImpl.exportToBI() 메서드 추가
- DatabricksUtil.executeMergeQuery() 추가
- MartLevelAI DTO 신규 생성

관련 이슈: #DATAANAL-8121
```

---

### 2. 버그 수정 (Bug Fix)

```
[#티켓번호] <버그 설명> 수정

- 버그 현상
- 근본 원인
- 수정 내용
- 재발 방지 대책

재현 단계:
1. ...
2. ...
```

**예시**:
```
[#DATAANAL-7912] AI 알림이 중복으로 전송되는 문제 수정

- AI 테스트 완료 시 알림이 테스트 세트 수만큼 중복 전송됨
- AITestSet별로 알림을 보내던 로직을 AITest 단위로 변경
- completedSlackSent 플래그 추가하여 중복 방지

재현 단계:
1. AI 테스트 생성 (10회 플레이)
2. 테스트 완료 대기
3. Slack 알림 10개 수신 (버그)

수정 후:
- Slack 알림 1개만 수신 (정상)
- AITestSet 테이블에 completedSlackSent 컬럼 추가

관련 이슈: #DATAANAL-7912
```

---

### 3. 리팩터링 (Refactoring)

```
[#티켓번호] <대상> 리팩터링

- 리팩터링 대상
- 리팩터링 이유
- 주요 변경 사항
- 기능 변경 여부 (없음을 명시)

개선 사항:
- 가독성, 유지보수성, 성능 등
```

**예시**:
```
[#DATAANAL-8121] AI 테스트 내보내기 로직 리팩터링

- exportToBI 메서드를 ExportElementData, ExportValidationResult로 분리
- 복잡한 검증 로직을 별도 클래스로 추출하여 가독성 향상
- 단위 테스트 작성 용이하도록 구조 개선

주요 변경:
- ExportElementData 클래스 신규 생성 (요소 데이터 캡슐화)
- ExportValidationResult 클래스 신규 생성 (검증 결과)
- AITestServiceImpl.exportToBI() 메서드 60줄 → 30줄 감소

기능 변경: 없음 (동일한 기능 유지)

관련 이슈: #DATAANAL-8121
```

---

### 4. 성능 최적화 (Performance)

```
[#티켓번호] <대상> 성능 최적화

- 성능 문제 현상
- 원인 분석
- 최적화 방법
- 성능 개선 결과

Before:
- 메트릭 (응답 시간, 처리량 등)

After:
- 메트릭 (응답 시간, 처리량 등)
```

**예시**:
```
[#DATAANAL-8440] Databricks SQL 청크 처리로 성능 개선

- 대용량 데이터 전송 시 타임아웃 발생
- Databricks SQL Warehouse의 최대 결과 크기 제한 (16MB)
- 데이터를 1000개 단위로 청크 분할하여 INSERT

최적화 방법:
- DatabricksUtil.executeChunkedInsert() 메서드 추가
- 청크 크기: 1000개 (튜닝 가능)
- 병렬 처리 지원

Before:
- 10,000개 데이터 전송 시 타임아웃 (60초+)

After:
- 10,000개 데이터 전송 성공 (15초)
- 청크 10개로 분할 처리

관련 이슈: #DATAANAL-8440
```

---

### 5. UI/UX 개선 (UI/UX)

```
[#티켓번호] <화면/컴포넌트> UI 개선

- 개선 내용
- 개선 이유
- 스크린샷 (Before/After)

변경 사항:
- UI 요소 변경 내역
```

**예시**:
```
[#DATAANAL-8262] 아카이브 페이지 노트북 반응형 UI 개선

- 노트북 해상도(1366x768)에서 UI가 깨지는 문제 수정
- 테이블 가로 스크롤 추가
- 버튼 크기 조정

변경 사항:
- CSS 미디어 쿼리 추가 (@media max-width: 1400px)
- 테이블 min-width 제거
- 버튼 padding 조정 (16px → 12px)

테스트:
- Chrome, Firefox, Safari (노트북 해상도)
- 모든 브라우저에서 정상 동작 확인

관련 이슈: #DATAANAL-8262
```

---

### 6. 설정 변경 (Configuration)

```
[#티켓번호] <설정 항목> 변경

- 변경 내용
- 변경 이유
- 영향 범위

Before:
- 기존 값

After:
- 신규 값
```

**예시**:
```
[#DATAANAL-7625] AI 테스트 아이템 사용률 기본값 변경

- 아이템 사용률 기본값을 게임 밸런스에 맞춰 조정
- 기획팀 요청에 따른 변경

변경 내용:
Before:
- apple: 30%
- bomb: 20%
- random: 10%

After:
- apple: 40%
- bomb: 15%
- random: 15%

영향:
- 신규 AI 테스트 생성 시 적용
- 기존 테스트는 영향 없음

관련 이슈: #DATAANAL-7625
기획 문서: [링크]
```

---

### 7. 문서 업데이트 (Documentation)

```
[#티켓번호] <문서명> 업데이트

- 변경 내용
- 변경 이유
```

**예시**:
```
[#DATAANAL-7652] API 문서에 Auth-Key 인증 방식 추가

- API 인증 방식 변경에 따른 문서 업데이트
- Auth-Key 헤더 사용 방법 추가
- 예시 코드 추가

변경 내용:
- Authentication 섹션 추가
- Request 예시에 Auth-Key 헤더 추가
- Error Response 코드 추가 (401 Unauthorized)

관련 이슈: #DATAANAL-7652
```

---

### 8. 테스트 추가 (Test)

```
[#티켓번호] <대상> 테스트 추가

- 테스트 대상
- 테스트 케이스
- 커버리지
```

**예시**:
```
[#DATAANAL-8121] AITestService 단위 테스트 추가

- exportToBI 메서드 테스트 케이스 추가
- 정상 케이스, 예외 케이스 포함

테스트 케이스:
1. 정상 데이터 내보내기
2. null 데이터 처리
3. Databricks 연결 실패 시 예외 처리
4. 청크 분할 로직 검증

커버리지:
- AITestServiceImpl.exportToBI: 95%
- ExportValidationResult: 100%

관련 이슈: #DATAANAL-8121
```

---

## 자주 하는 실수

### ❌ 실수 1: 추상적인 메시지

```
리팩터링
```

**문제점**: 무엇을 리팩터링했는지 알 수 없음

**개선**:
```
[#DATAANAL-8121] AI 테스트 내보내기 로직을 ExportElementData 클래스로 분리
```

---

### ❌ 실수 2: "수정"만 있는 메시지

```
버그 수정
```

**문제점**: 어떤 버그를 수정했는지 불명확

**개선**:
```
[#DATAANAL-7912] AI 알림 중복 전송 버그 수정
```

---

### ❌ 실수 3: 티켓 번호 누락

```
챕터 간격 수정
```

**문제점**: 변경 배경을 파악하기 어려움

**개선**:
```
[#DATAANAL-8225] 포코팡 타운 챕터 간격을 10에서 15로 변경
```

---

### ❌ 실수 4: 변경 사유 누락

```
[#DATAANAL-8076] 외주 권한 수정
```

**문제점**: 왜 수정했는지 알 수 없음

**개선**:
```
[#DATAANAL-8076] 외주 업체의 맵 관리 페이지 접근 차단

- 보안 정책 변경으로 외주 업체는 맵 조회만 가능
- 맵 수정/삭제 권한 제거
```

---

### ❌ 실수 5: 너무 긴 제목

```
[#DATAANAL-8440] 데이터브릭스 응답 상태가 RUNNING이거나 PENDING인 경우에도 성공으로 처리하도록 수정하여 타임아웃 문제 해결
```

**문제점**: 제목이 너무 김 (96자)

**개선**:
```
[#DATAANAL-8440] Databricks RUNNING/PENDING 상태를 성공으로 처리

- 기존에는 SUCCEEDED만 성공으로 처리하여 타임아웃 발생
- 비동기 처리 특성상 RUNNING/PENDING은 정상 진행 중
```

---

## 체크리스트

커밋 전 다음 사항을 확인하세요:

- [ ] 티켓 번호가 포함되어 있는가?
- [ ] 제목이 50자 이내인가?
- [ ] 무엇을 변경했는지 명확한가?
- [ ] 왜 변경했는지 설명되어 있는가?
- [ ] 영향 범위가 명시되어 있는가?
- [ ] 관련 이슈/문서 링크가 있는가?
- [ ] 리팩터링의 경우 기능 변경 여부를 명시했는가?
- [ ] 설정 변경의 경우 Before/After를 명시했는가?

---

## Git 명령어 팁

### 커밋 메시지 템플릿 설정

```bash
# 템플릿 파일 생성
cat > ~/.gitmessage.txt << 'EOF'
[#DATAANAL-XXXX]

-
-
-

관련 이슈: #DATAANAL-XXXX
EOF

# Git 설정
git config --global commit.template ~/.gitmessage.txt
```

### 멀티라인 커밋 메시지

```bash
# 에디터로 커밋 메시지 작성
git commit

# 또는 -m 여러 번 사용
git commit -m "[#DATAANAL-8440] Databricks RUNNING 상태 처리" \
           -m "- RUNNING/PENDING 상태를 성공으로 간주" \
           -m "- 타임아웃 문제 해결"
```

### 커밋 메시지 수정

```bash
# 마지막 커밋 메시지 수정
git commit --amend

# 이미 푸시한 경우 (주의!)
git push --force-with-lease
```

---

## 참고 자료

### Conventional Commits
- https://www.conventionalcommits.org/

### Git Commit Message 가이드
- https://chris.beams.io/posts/git-commit/

### 프로젝트 내부 문서
- [확인이 필요한 변경 사항](./needs-clarification.md)
- [커밋 분석 개요](./README.md)

---

## 문서 정보

- **작성일**: 2026-01-11
- **버전**: 1.0
- **검토자**: (검토 후 기입)
- **승인자**: (승인 후 기입)
