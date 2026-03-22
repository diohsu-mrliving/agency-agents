# 🔌 整合工具

此目錄包含 The Agency 的整合工具，以及支援的 agentic 編程工具的轉換格式。

## 支援的工具

- **[Claude Code](#claude-code)** — `.md` agents，直接使用本儲存庫
- **[GitHub Copilot](#github-copilot)** — `.md` agents，直接使用本儲存庫
- **[Antigravity](#antigravity)** — 每個 agent 在 `antigravity/` 中有對應的 `SKILL.md`
- **[Gemini CLI](#gemini-cli)** — 擴充套件 + `gemini-cli/` 中的 `SKILL.md` 檔案
- **[OpenCode](#opencode)** — `opencode/` 中的 `.md` agent 檔案
- **[OpenClaw](#openclaw)** — `SOUL.md` + `AGENTS.md` + `IDENTITY.md` 工作區
- **[Cursor](#cursor)** — `cursor/` 中的 `.mdc` 規則檔案
- **[Aider](#aider)** — `aider/` 中的 `CONVENTIONS.md`
- **[Windsurf](#windsurf)** — `windsurf/` 中的 `.windsurfrules`

## 快速安裝

```bash
# 自動偵測並安裝所有工具
./scripts/install.sh

# 安裝特定的全域範圍工具
./scripts/install.sh --tool antigravity
./scripts/install.sh --tool copilot
./scripts/install.sh --tool openclaw
./scripts/install.sh --tool claude-code

# Gemini CLI 在全新複製的儲存庫中需要先產生整合檔案
./scripts/convert.sh --tool gemini-cli
./scripts/install.sh --tool gemini-cli
```

對於專案範圍的工具，例如 OpenCode、Cursor、Aider 和 Windsurf，請從目標專案根目錄執行安裝腳本，詳見各工具的專屬章節。

## 重新產生整合檔案

若您新增或修改了 agents，請重新產生所有整合檔案：

```bash
./scripts/convert.sh
```

---

## Claude Code

The Agency 最初是為 Claude Code 設計的。Agents 原生支援，無需轉換，直接使用現有的 `.md` + YAML frontmatter 格式。

```bash
cp -r <category>/*.md ~/.claude/agents/
# 或一次安裝所有項目：
./scripts/install.sh --tool claude-code
```

詳見 [claude-code/README.md](claude-code/README.md)。

---

## GitHub Copilot

The Agency 同樣原生支援 GitHub Copilot。Agents 可直接複製到 `~/.github/agents/` 和 `~/.copilot/agents/`，無需轉換。

```bash
./scripts/install.sh --tool copilot
```

詳見 [github-copilot/README.md](github-copilot/README.md)。

---

## Antigravity

Skills 安裝至 `~/.gemini/antigravity/skills/`。每個 agent 會成為一個獨立的 skill，並以 `agency-` 為前綴，以避免命名衝突。

```bash
./scripts/install.sh --tool antigravity
```

詳見 [antigravity/README.md](antigravity/README.md)。

---

## Gemini CLI

Agents 被打包為一個 Gemini CLI 擴充套件，包含各自的 skill 檔案。擴充套件安裝至 `~/.gemini/extensions/agency-agents/`。由於 Gemini manifest 和 skill 資料夾是產生的成品，在全新複製的儲存庫中安裝前請先執行 `./scripts/convert.sh --tool gemini-cli`。

```bash
./scripts/convert.sh --tool gemini-cli
./scripts/install.sh --tool gemini-cli
```

詳見 [gemini-cli/README.md](gemini-cli/README.md)。

---

## OpenCode

每個 agent 會成為 `.opencode/agents/` 中一個專案範圍的 `.md` 檔案。

```bash
cd /your/project && /path/to/agency-agents/scripts/install.sh --tool opencode
```

詳見 [opencode/README.md](opencode/README.md)。

---

## OpenClaw

每個 agent 會成為一個包含 `SOUL.md`、`AGENTS.md` 和 `IDENTITY.md` 的 OpenClaw 工作區。

安裝前，請先產生 OpenClaw 工作區：

```bash
./scripts/convert.sh --tool openclaw
```

然後進行安裝：

```bash
./scripts/install.sh --tool openclaw
```

詳見 [openclaw/README.md](openclaw/README.md)。

---

## Cursor

每個 agent 會成為一個 `.mdc` 規則檔案。規則是專案範圍的——請從您的專案根目錄執行安裝腳本。

```bash
cd /your/project && /path/to/agency-agents/scripts/install.sh --tool cursor
```

詳見 [cursor/README.md](cursor/README.md)。

---

## Aider

所有 agents 會被合併成單一個 `CONVENTIONS.md` 檔案，當該檔案存在於您的專案根目錄時，Aider 會自動讀取它。

```bash
cd /your/project && /path/to/agency-agents/scripts/install.sh --tool aider
```

詳見 [aider/README.md](aider/README.md)。

---

## Windsurf

所有 agents 會被合併成單一個 `.windsurfrules` 檔案，放置於您的專案根目錄。

```bash
cd /your/project && /path/to/agency-agents/scripts/install.sh --tool windsurf
```

詳見 [windsurf/README.md](windsurf/README.md)。
