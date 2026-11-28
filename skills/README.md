# Claude Code 스킬

Claude Code에서 `/이름`으로 불러 쓰는 스킬 모음입니다. 비개발자가 처음 셋팅할 때 쓰도록 단순하게 만들었습니다.

## 기본 (처음에 깔아 두기)

| 스킬 | 하는 일 | 언제 쓰나 |
|---|---|---|
| `handoff` | 오늘 한 일·이유·다음 시작 문구를 문서 한 장으로 남김 | 대화가 길어졌을 때, 내일 이어서 할 때 |
| `skill-create` | 질문에 답하면 새 스킬(SKILL.md)을 만들어 등록함 | 같은 일을 세 번쯤 시켰을 때 |

## 선택 (필요할 때)

| 스킬 | 하는 일 | 언제 쓰나 |
|---|---|---|
| `interview` | 만들고 싶은 것 한 단락 → 빈칸은 Claude가 채우고 결정만 물음 → 기획서 한 장 | 무언가 만들기 전에 |
| `wrap` | 오늘 한 일 요약 + CLAUDE.md에 남길 것·스킬 후보·다음 할 일 제안 | 작업을 마칠 때 |
| `doc` | 문서를 매번 같은 형식(파일명·머리말·목차)으로 만듦 | 문서를 쓰거나 고칠 때 |
| `slides` | 문서를 발표용 HTML 슬라이드로 만듦 | 발표 자료가 필요할 때 |

## 설치

[Node.js](https://nodejs.org)가 필요합니다. 터미널에서:

```bash
# 하나만
npx skills add marikimhye/marie-ax-sessions -s handoff -g -a claude-code -y

# 여러 개
npx skills add marikimhye/marie-ax-sessions -s handoff -s skill-create -g -a claude-code -y

# 설치할 수 있는 목록 보기
npx skills add marikimhye/marie-ax-sessions -l
```

설치 후 Claude Code 입력창에 `/` 를 치면 목록에 보입니다.

> 남이 만든 스킬은 그대로 쓰지 말고 먼저 읽어 보세요. 내 파일을 마음대로 고치라는 지시, 외부 명령, 비밀 키 요구가 있는지 확인하고 내 방식에 맞게 고쳐 쓰면 됩니다.
