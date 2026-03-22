# Gemini CLI 整合

將所有 61 個 Agency agents 打包為一個 Gemini CLI 擴充套件。擴充套件安裝至 `~/.gemini/extensions/agency-agents/`。

## 安裝

```bash
# 先產生 Gemini CLI 整合檔案
./scripts/convert.sh --tool gemini-cli

# 然後安裝擴充套件
./scripts/install.sh --tool gemini-cli
```

## 啟用 Skill

在 Gemini CLI 中，依名稱引用 agent：

```
Use the frontend-developer skill to help me build this UI.
```

## 擴充套件結構

```
~/.gemini/extensions/agency-agents/
  gemini-extension.json
  skills/
    frontend-developer/SKILL.md
    backend-architect/SKILL.md
    reality-checker/SKILL.md
    ...
```

## 重新產生

```bash
./scripts/convert.sh --tool gemini-cli
```
