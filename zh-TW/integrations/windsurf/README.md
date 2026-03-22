# Windsurf 整合

所有 61 個 Agency agents 會被合併成單一個 `.windsurfrules` 檔案。規則是**專案範圍的**——請從您的專案根目錄安裝。

## 安裝

```bash
# 從您的專案根目錄執行
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool windsurf
```

## 啟用 Agent

在 Windsurf 中，於提示詞中依名稱引用 agent：

```
Use the Frontend Developer agent to build this component.
```

## 重新產生

```bash
./scripts/convert.sh --tool windsurf
```
