# Aider 整合

所有 61 個 Agency agents 會被合併成單一個 `CONVENTIONS.md` 檔案。當該檔案存在於您的專案根目錄時，Aider 會自動讀取它。

## 安裝

```bash
# 從您的專案根目錄執行
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool aider
```

## 啟用 Agent

在您的 Aider 工作階段中，依名稱引用 agent：

```
Use the Frontend Developer agent to refactor this component.
```

```
Apply the Reality Checker agent to verify this is production-ready.
```

## 手動使用

您也可以直接傳入 conventions 檔案：

```bash
aider --read CONVENTIONS.md
```

## 重新產生

```bash
./scripts/convert.sh --tool aider
```
