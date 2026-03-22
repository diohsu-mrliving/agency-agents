# OpenClaw 整合

OpenClaw agents 以工作區的形式安裝，每個工作區包含 `SOUL.md`、`AGENTS.md` 和 `IDENTITY.md` 檔案。安裝腳本會將每個工作區複製到 `~/.openclaw/agency-agents/`，並在 `openclaw` CLI 可用時進行註冊。

安裝前，請先產生 OpenClaw 工作區：

```bash
./scripts/convert.sh --tool openclaw
```

## 安裝

```bash
./scripts/install.sh --tool openclaw
```

## 啟用 Agent

安裝完成後，agents 可在 OpenClaw 工作階段中透過 `agentId` 使用。

如果 OpenClaw gateway 已在執行中，安裝後請重新啟動：

```bash
openclaw gateway restart
```

## 重新產生

```bash
./scripts/convert.sh --tool openclaw
```
