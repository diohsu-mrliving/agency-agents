# Claude Code 整合

The Agency 是為 Claude Code 而建的。Agents 無需轉換，原生支援現有的 `.md` + YAML frontmatter 格式。

## 安裝

```bash
# 複製所有 agents 到您的 Claude Code agents 目錄
./scripts/install.sh --tool claude-code

# 或手動複製某個分類
cp engineering/*.md ~/.claude/agents/
```

## 啟用 Agent

在任何 Claude Code 工作階段中，依名稱引用 agent：

```
Activate Frontend Developer and help me build a React component.
```

```
Use the Reality Checker agent to verify this feature is production-ready.
```

## Agent 目錄

Agents 依部門分類組織。完整的目前名單請參閱[主 README](../../README.md)。
