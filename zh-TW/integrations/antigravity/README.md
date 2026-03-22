# Antigravity 整合

將所有 61 個 Agency agents 安裝為 Antigravity skills。每個 agent 會以 `agency-` 為前綴，以避免與現有 skills 發生衝突。

## 安裝

```bash
./scripts/install.sh --tool antigravity
```

此指令會將 `integrations/antigravity/` 中的檔案複製到 `~/.gemini/antigravity/skills/`。

## 啟用 Skill

在 Antigravity 中，透過 slug 啟用 agent：

```
Use the agency-frontend-developer skill to review this component.
```

可用的 slugs 格式為 `agency-<agent-name>`，例如：
- `agency-frontend-developer`
- `agency-backend-architect`
- `agency-reality-checker`
- `agency-growth-hacker`

## 重新產生

修改 agents 後，重新產生 skill 檔案：

```bash
./scripts/convert.sh --tool antigravity
```

## 檔案格式

每個 skill 都是一個帶有 Antigravity 相容 frontmatter 的 `SKILL.md` 檔案：

```yaml
---
name: agency-frontend-developer
description: Expert frontend developer specializing in...
risk: low
source: community
date_added: '2026-03-08'
---
```
