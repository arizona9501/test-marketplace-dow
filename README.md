# test-marketplace-dow

Claude Code 플러그인 마켓플레이스 테스트용 저장소입니다.

## 마켓플레이스 추가

Claude Code 안에서:

```
/plugin marketplace add arizona9501/test-marketplace-dow
```

## 플러그인 설치

```
/plugin install hello-world@test-marketplace-dow
/plugin install dev-helper@test-marketplace-dow
```

## 들어 있는 플러그인

| 플러그인 | 구성 | 확인 방법 |
|---|---|---|
| `hello-world` | 커맨드 `/hello`, 스킬 `greet` | `/hello-world:hello 도우` 또는 "인사해줘" |
| `dev-helper` | 서브에이전트 `quick-reviewer`, 커맨드 `/todos` | `/dev-helper:todos`, "quick-reviewer 로 빠르게 리뷰해줘" |

## 구조

```
.claude-plugin/marketplace.json     # 마켓플레이스 카탈로그
plugins/
  hello-world/
    .claude-plugin/plugin.json
    commands/hello.md
    skills/greet/SKILL.md
  dev-helper/
    .claude-plugin/plugin.json
    agents/quick-reviewer.md
    commands/todos.md
```

## 새 플러그인 추가

1. `plugins/<이름>/.claude-plugin/plugin.json` 생성
2. `commands/`, `skills/`, `agents/`, `hooks/` 등 필요한 구성 추가
3. `.claude-plugin/marketplace.json` 의 `plugins` 배열에 항목 추가
4. 푸시 후 Claude Code 에서 `/plugin marketplace update test-marketplace-dow`
