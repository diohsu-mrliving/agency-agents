# MCP Memory 整合

> 透過 Model Context Protocol (MCP)，賦予任何 agent 跨工作階段的持久記憶。

## 功能說明

預設情況下，The Agency 中的 agents 每次工作階段都從零開始。Context 需要在 agents 和工作階段之間手動以複製貼上的方式傳遞。MCP memory server 改變了這一點：

- **跨工作階段記憶**：Agent 能記住先前工作階段的決策、交付成果和背景資訊
- **交接連續性**：當一個 agent 交接給另一個時，接收方 agent 可以精確回想之前完成的工作——無需複製貼上
- **失敗時回溯**：當 QA 檢查失敗或架構決策出錯時，可以回溯到已知的良好狀態，而不必從頭開始

## 設定

您需要一個提供 `remember`、`recall`、`rollback` 和 `search` 工具的 MCP server。將其加入您的 MCP client 設定（Claude Code、Cursor 等）：

```json
{
  "mcpServers": {
    "memory": {
      "command": "your-mcp-memory-server",
      "args": []
    }
  }
}
```

任何提供 `remember`、`recall`、`rollback` 和 `search` 工具的 MCP server 皆可使用。請查閱 [MCP ecosystem](https://modelcontextprotocol.io) 以尋找可用的實作。

## 如何為任何 Agent 加入記憶功能

若要為現有 agent 增強持久記憶，請在 agent 的提示詞中加入一個 **Memory Integration** 章節。此章節會指示 agent 在關鍵時刻使用 MCP memory 工具。

### 模式

```markdown
## Memory Integration

When you start a session:
- Recall relevant context from previous sessions using your role and the current project as search terms
- Review any memories tagged with your agent name to pick up where you left off

When you make key decisions or complete deliverables:
- Remember the decision or deliverable with descriptive tags (your agent name, the project, the topic)
- Include enough context that a future session — or a different agent — can understand what was done and why

When handing off to another agent:
- Remember your deliverables tagged for the receiving agent
- Include the handoff metadata: what you completed, what's pending, and what the next agent needs to know

When something fails and you need to recover:
- Search for the last known-good state
- Use rollback to restore to that point rather than rebuilding from scratch
```

### Agent 如何使用這些指示

在給予這些指示後，LLM 會自動使用 MCP memory 工具：

- `remember` — 儲存決策、交付成果或帶有標籤的 context 快照
- `recall` — 透過關鍵字、標籤或語意相似度搜尋相關記憶
- `rollback` — 在出錯時回溯到先前的狀態
- `search` — 跨工作階段和 agents 搜尋特定記憶

無需修改 agent 檔案的程式碼，無需撰寫 API 呼叫。MCP 工具會處理一切。

## 範例：增強 Backend Architect

完整範例請見 [backend-architect-with-memory.md](backend-architect-with-memory.md)——這是標準的 Backend Architect agent 加上 Memory Integration 章節。

## 範例：記憶驅動的工作流程

請見 [../../examples/workflow-with-memory.md](../../examples/workflow-with-memory.md)，這是 Startup MVP 工作流程加上持久記憶的增強版，展示了 agents 如何透過記憶傳遞 context，而非使用複製貼上。

## 使用技巧

- **保持標籤一致性**：每次記憶都使用 agent 名稱和專案名稱作為標籤，這讓回溯更加可靠。
- **讓 LLM 決定什麼重要**：記憶指示是指導方針，不是硬性規則。LLM 會自行判斷何時需要記憶以及要回溯什麼。
- **回溯是殺手級功能**：當 Reality Checker 否決一個交付成果時，原始 agent 可以回溯到上一個檢查點，而不是試圖手動復原變更。
