# Cursor 整合

將所有 61 個 Agency agents 轉換為 Cursor `.mdc` 規則檔案。規則是**專案範圍的**——請從您的專案根目錄安裝。

## 安裝

```bash
# 從您的專案根目錄執行
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool cursor
```

此指令會在您的專案中建立 `.cursor/rules/<agent-slug>.mdc` 檔案。

## 啟用規則

在 Cursor 中，於提示詞中引用 agent：

```
@frontend-developer Review this React component for performance issues.
```

或透過編輯 frontmatter 將某個規則設為永遠啟用：

```yaml
---
description: Expert frontend developer...
globs: "**/*.tsx,**/*.ts"
alwaysApply: true
---
```

## 重新產生

```bash
./scripts/convert.sh --tool cursor
```
