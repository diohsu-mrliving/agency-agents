# GitHub Copilot 整合

The Agency 開箱即用，無需額外轉換 —
所有 agents 直接使用現有的 `.md` + YAML frontmatter 格式。

## 安裝

```bash
# 將所有 agents 複製到你的 GitHub Copilot agents 目錄
./scripts/install.sh --tool copilot

# 或手動複製特定分類
cp engineering/*.md ~/.github/agents/
cp engineering/*.md ~/.copilot/agents/
```

## 啟用 Agent

在任何 GitHub Copilot 工作階段中，透過名稱參照 agent：

```
Activate Frontend Developer and help me build a React component.
```

```
Use the Reality Checker agent to verify this feature is production-ready.
```

## Agent 目錄

Agents 依分工領域組織。完整名單請參閱[主要 README](../../README.md)。
