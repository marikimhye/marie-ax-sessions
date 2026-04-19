---
description: 세션 마무리 - 작업 분석, 문서화 제안, 자동화 기회 탐지, 후속 작업 제안
allowed-tools: Bash(git *), Read, Write, Edit, Glob, Grep, Task
---

# Session Wrap-up (/wrap)

현재 세션을 마무리하고 작업 내용을 분석합니다.

## 실행 단계

### 1. Git 상태 확인
```bash
git status
git diff --stat
```

### 2. 4가지 분석 수행 (병렬)

#### 2-1. 문서화 분석 (doc-updater)
- CLAUDE.md 업데이트 필요 항목 확인
- 새로운 패턴, 규칙, 설정 발견 시 추가 제안

#### 2-2. 자동화 기회 탐지 (automation-scout)
- 반복된 작업 패턴 분석
- skill/command/agent로 만들 수 있는 기회 제안

#### 2-3. 학습 내용 추출 (learning-extractor)
- 오늘 배운 것 (TIL 형식)
- 발견한 것, 실수한 것 정리

#### 2-4. 후속 작업 제안 (followup-suggester)
- 우선순위가 지정된 다음 작업 목록
- 미완료 작업, 개선 가능 항목

### 3. 결과 통합 및 제시
분석 결과를 정리하여 사용자에게 제시:
- 📝 문서화 제안
- ⚡ 자동화 기회
- 💡 학습 내용
- 📋 후속 작업

### 4. 사용자 선택
어떤 항목을 실행할지 사용자에게 질문

### 5. 선택된 액션 실행
- 문서 업데이트
- 커밋 생성
- 후속 작업 todo 작성

## 빠른 커밋
`/wrap [커밋 메시지]` 형태로 사용하면 바로 커밋 진행

$ARGUMENTS
