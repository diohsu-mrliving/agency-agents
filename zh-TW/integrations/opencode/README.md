# OpenCode 整合

OpenCode agents 是帶有 YAML frontmatter 的 `.md` 檔案，存放於 `.opencode/agents/`。轉換器會將具名顏色對應為十六進位色碼，並加入 `mode: subagent`，讓 agents 透過 `@agent-name` 按需呼叫，而不是佔用主要 agent 選單。

## 安裝

```bash
# 從您的專案根目錄執行
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool opencode
```

此指令會在您的專案目錄中建立 `.opencode/agents/<slug>.md` 檔案。

## 啟用 Agent

在 OpenCode 中，使用 `@` 前綴呼叫 subagent：

```
@frontend-developer help build this component.
```

```
@reality-checker review this PR.
```

您也可以從 OpenCode UI 的 agent 選擇器中選取 agents。

## Agent 格式

每個產生的 agent 檔案包含：

```yaml
---
name: Frontend Developer
description: Expert frontend developer specializing in modern web technologies...
mode: subagent
color: "#00FFFF"
---
```

- **mode: subagent** — agent 按需提供，不會顯示在主要的 Tab 切換清單中
- **color** — 十六進位色碼（來源檔案中的具名顏色會自動轉換）

## 專案範圍 vs 全域範圍

`.opencode/agents/` 中的 agents 是**專案範圍的**。若要在所有專案中全域使用，請將它們複製到您的 OpenCode 設定目錄：

```bash
mkdir -p ~/.config/opencode/agents
cp integrations/opencode/agents/*.md ~/.config/opencode/agents/
```

## 重新產生

```bash
./scripts/convert.sh --tool opencode
```
