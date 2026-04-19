# Claude Code 커스텀 커맨드

Claude Code에서 `/명령어`로 실행할 수 있는 커스텀 커맨드 모음입니다.

## 포함된 커맨드

| 커맨드 | 기능 | 언제 쓰나 |
|--------|------|----------|
| `/wrap` | 세션 마무리 — 작업 분석, 문서화 제안, 자동화 기회 탐지, 후속 작업 제안 | 작업 끝날 때 |
| `/handoff` | 핸드오프 문서 생성 — 다음 세션에서 맥락 이어가기 | 대화가 길어질 때 |

## 설치 방법

### 1. 이 repo 다운로드

**방법 A) git clone**
```bash
git clone https://github.com/marikimhye/claude-code-commands.git
```

**방법 B) ZIP 다운로드**
- 이 페이지 상단의 초록색 `<> Code` 버튼 → `Download ZIP` → 압축 해제

### 2. commands 폴더에 파일 복사

```bash
# commands 폴더가 없으면 먼저 생성
mkdir -p ~/.claude/commands

# 파일 복사
cp claude-code-commands/commands/wrap.md ~/.claude/commands/
cp claude-code-commands/commands/handoff.md ~/.claude/commands/
```

### 3. Claude Code 재시작

VS Code (또는 Antigravity)에서 Claude Code 채팅창을 닫았다가 다시 열면 적용됩니다.

### 4. 실행

```
/wrap        ← 세션 마무리
/handoff     ← 핸드오프 문서 생성
```

## 참고

- Claude Code는 **Claude Pro 이상** 구독이 필요합니다.
- 커맨드 파일은 `~/.claude/commands/` 폴더에 넣으면 모든 프로젝트에서 사용 가능합니다.
- 특정 프로젝트에서만 쓰고 싶다면 프로젝트 폴더 안에 `.claude/commands/` 폴더를 만들어 넣으세요.
