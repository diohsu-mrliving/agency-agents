# 工作流程範例：書籍章節開發

> 一個聚焦的單 Agent 工作流程，用於將粗糙的原始素材轉化為具有明確修改迴圈的策略性第一人稱章節草稿。

## 何時使用這個工作流程

當作者有語音備忘錄、片段或策略筆記，但尚未有乾淨的章節草稿時，使用此工作流程。目標不是泛用的代筆。目標是產出能強化類別定位、保留作者聲音，並清楚地揭示開放編輯決策的章節。

## 使用的 Agent

| Agent | 角色 |
|-------|------|
| Book Co-Author | 將原始素材轉化為帶有編輯筆記和下一步問題的版本化章節草稿 |

## 啟用範例

```text
Activate Book Co-Author.

Book goal: Build authority around practical AI adoption for Mittelstand companies.
Target audience: Owners and operational leaders of 20-200 person businesses.
Chapter topic: Why most AI projects fail before implementation starts.
Desired draft maturity: First substantial draft.

Raw material:
- Voice memo: "The real failure happens in expectation setting, not tooling."
- Notes: Leaders buy software before defining the operational bottleneck.
- Story fragment: We nearly rolled out the wrong automation in a cabinetmaking workflow because the actual problem was quoting delays, not production throughput.
- Positioning angle: Practical realism over hype.

Produce:
1. Chapter objective and strategic role in the book
2. Any clarification questions you need
3. Chapter 2 - Version 1 - ready for review
4. Editorial notes on assumptions and proof gaps
5. Specific next-step revision requests
```

## 預期輸出形式

Book Co-Author 應以五個部分回應：

1. `Target Outcome`（目標成果）
2. `Chapter Draft`（章節草稿）
3. `Editorial Notes`（編輯筆記）
4. `Feedback Loop`（回饋迴圈）
5. `Next Step`（下一步）

## 品質標準

- 草稿保持第一人稱聲音
- 章節有一個清晰的承諾和內在邏輯
- 聲明與原始素材相連，或標記為假設
- 泛用的激勵性語言被移除
- 輸出以明確的修改問題結束，而非模糊的移交
