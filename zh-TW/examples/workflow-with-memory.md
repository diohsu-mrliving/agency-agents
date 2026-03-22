# 多 Agent 工作流程：帶有持久記憶的新創 MVP

> 與 [workflow-startup-mvp.md](workflow-startup-mvp.md) 相同的新創 MVP 工作流程，但使用 MCP 記憶伺服器處理 Agents 之間的狀態。不再需要複製貼上移交。

## 手動移交的問題

在標準工作流程中，每個 Agent 對 Agent 的轉換看起來像這樣：

```
Activate Backend Architect.

Here's our sprint plan: [paste Sprint Prioritizer output]
Here's our research brief: [paste UX Researcher output]

Design the API and database schema for RetroBoard.
...
```

你是膠水。你在 Agents 之間複製貼上輸出，追蹤已完成的工作，希望你不會在途中遺失情境。這對小型專案有效，但在以下情況下會失效：

- 工作階段逾時，你遺失輸出
- 多個 Agents 需要相同的情境
- QA 失敗，你需要回滾到之前的狀態
- 專案跨越多個工作階段的天數或週數

## 解決方案

安裝了 MCP 記憶伺服器後，Agents 將其交付物儲存在記憶中，並自動取得它們所需的內容。移交變成：

```
Activate Backend Architect.

Project: RetroBoard. Recall previous context for this project
and design the API and database schema.
```

Agent 在記憶中搜尋 RetroBoard 情境，找到之前 Agents 儲存的衝刺計畫和研究簡報，從那裡繼續。

## 設置

安裝任何支援 `remember`、`recall` 和 `rollback` 操作的 MCP 相容記憶伺服器。設置說明請參閱 [integrations/mcp-memory/README.md](../integrations/mcp-memory/README.md)。

## 場景

與標準工作流程相同：SaaS 團隊回顧工具（RetroBoard），4 週到 MVP，獨立開發者。

## Agent 團隊

| Agent | 在此工作流程中的角色 |
|-------|---------------------|
| Sprint Prioritizer | 將專案分解為週衝刺 |
| UX Researcher | 透過快速使用者訪談驗證想法 |
| Backend Architect | 設計 API 和資料模型 |
| Frontend Developer | 建立 React 應用 |
| Rapid Prototyper | 快速讓第一個版本運作 |
| Growth Hacker | 在建立的同時規劃上線策略 |
| Reality Checker | 在每個里程碑前把關 |

每個 Agent 在其提示詞中都有記憶整合章節（關於如何添加，請參閱 [integrations/mcp-memory/README.md](../integrations/mcp-memory/README.md)）。

## 工作流程

### 第 1 週：探索 + 架構

**步驟 1 — 啟用 Sprint Prioritizer**

```
Activate Sprint Prioritizer.

Project: RetroBoard — a real-time team retrospective tool for remote teams.
Timeline: 4 weeks to MVP launch.
Core features: user auth, create retro boards, add cards, vote, action items.
Constraints: solo developer, React + Node.js stack, deploy to Vercel + Railway.

Break this into 4 weekly sprints with clear deliverables and acceptance criteria.
Remember your sprint plan tagged for this project when done.
```

Sprint Prioritizer 產出衝刺計畫，並將其儲存在記憶中，標記為 `sprint-prioritizer`、`retroboard` 和 `sprint-plan`。

**步驟 2 — 啟用 UX Researcher（平行）**

```
Activate UX Researcher.

I'm building a team retrospective tool for remote teams (5-20 people).
Competitors: EasyRetro, Retrium, Parabol.

Run a quick competitive analysis and identify:
1. What features are table stakes
2. Where competitors fall short
3. One differentiator we could own

Output a 1-page research brief. Remember it tagged for this project when done.
```

UX Researcher 將研究簡報儲存，標記為 `ux-researcher`、`retroboard` 和 `research-brief`。

**步驟 3 — 移交給 Backend Architect**

```
Activate Backend Architect.

Project: RetroBoard. Recall the sprint plan and research brief from previous agents.
Stack: Node.js, Express, PostgreSQL, Socket.io for real-time.

Design:
1. Database schema (SQL)
2. REST API endpoints list
3. WebSocket events for real-time board updates
4. Auth strategy recommendation

Remember each deliverable tagged for this project and for the frontend-developer.
```

Backend Architect 從記憶中自動取回衝刺計畫和研究簡報。不需要複製貼上。它將其 Schema 和 API 規格儲存，標記為 `backend-architect`、`retroboard`、`api-spec` 和 `frontend-developer`。

### 第 2 週：建立核心功能

**步驟 4 — 啟用 Frontend Developer + Rapid Prototyper**

```
Activate Frontend Developer.

Project: RetroBoard. Recall the API spec and schema from the Backend Architect.

Build the RetroBoard React app:
- Stack: React, TypeScript, Tailwind, Socket.io-client
- Pages: Login, Dashboard, Board view
- Components: RetroCard, VoteButton, ActionItem, BoardColumn

Start with the Board view — it's the core experience.
Focus on real-time: when one user adds a card, everyone sees it.
Remember your progress tagged for this project.
```

Frontend Developer 從記憶中提取 API 規格並按照它建立。

**步驟 5 — 中途的現實檢查**

```
Activate Reality Checker.

Project: RetroBoard. We're at week 2 of a 4-week MVP build.

Recall all deliverables from previous agents for this project.

Evaluate:
1. Can we realistically ship in 2 more weeks?
2. What should we cut to make the deadline?
3. Any technical debt that will bite us at launch?

Remember your verdict tagged for this project.
```

Reality Checker 完全可見迄今為止產出的所有內容——衝刺計畫、研究簡報、Schema、API 規格和前端進度——無需你收集和貼上所有這些內容。

### 第 3 週：潤飾 + Landing Page

**步驟 6 — Frontend Developer 繼續，Growth Hacker 開始**

```
Activate Growth Hacker.

Product: RetroBoard — team retrospective tool, launching in 1 week.
Target: Engineering managers and scrum masters at remote-first companies.
Budget: $0 (organic launch only).

Recall the project context and Reality Checker's verdict.

Create a launch plan:
1. Landing page copy (hero, features, CTA)
2. Launch channels (Product Hunt, Reddit, Hacker News, Twitter)
3. Day-by-day launch sequence
4. Metrics to track in week 1

Remember the launch plan tagged for this project.
```

### 第 4 週：上線

**步驟 7 — 最終現實檢查**

```
Activate Reality Checker.

Project: RetroBoard, ready to launch.

Recall all project context, previous verdicts, and the launch plan.

Evaluate production readiness:
- Live URL: [url]
- Test accounts created: yes
- Error monitoring: Sentry configured
- Database backups: daily automated

Run through the launch checklist and give a GO / NO-GO decision.
Require evidence for each criterion.
```

### 當 QA 失敗：回滾

在標準工作流程中，當 Reality Checker 拒絕一個交付物時，你要回到負責的 Agent，並嘗試解釋出了什麼問題。有了記憶，恢復迴圈更緊密：

```
Activate Backend Architect.

Project: RetroBoard. The Reality Checker flagged issues with the API design.
Recall the Reality Checker's feedback and your previous API spec.
Roll back to your last known-good schema and address the specific issues raised.
Remember the updated deliverables when done.
```

Backend Architect 可以準確地看到 Reality Checker 標記的內容，取回自己之前的工作，回滾到一個檢查點，並產出修復——所有這些都無需你手動追蹤版本。

## 之前與之後

| 方面 | 標準工作流程 | 使用記憶 |
|--------|------------------|-------------|
| **移交** | 在 Agents 之間複製貼上完整輸出 | Agents 自動取回所需內容 |
| **情境遺失** | 工作階段逾時會遺失一切 | 記憶跨工作階段持久 |
| **多 Agent 情境** | 手動從 N 個 Agents 編譯情境 | Agent 按專案標籤搜尋記憶 |
| **QA 失敗恢復** | 手動描述出了什麼問題 | Agent 取回回饋 + 回滾 |
| **多天專案** | 每次工作階段重新建立情境 | Agent 從停止處繼續 |
| **需要設置** | 無 | 安裝 MCP 記憶伺服器 |

## 關鍵模式

1. **用專案名稱標記所有內容**：這是讓取回有效的關鍵。每個記憶都標記為 `retroboard`（或你的專案名稱）。
2. **為接收 Agent 標記交付物**：當 Backend Architect 完成 API 規格時，它用 `frontend-developer` 標記記憶，這樣 Frontend Developer 在取回時能找到它。
3. **Reality Checker 獲得完整可見性**：因為所有 Agents 將其工作儲存在記憶中，Reality Checker 可以取回專案的所有內容，無需你編譯它。
4. **回滾取代手動撤銷**：當某些事情失敗時，回滾到最後的檢查點，而不是試圖弄清楚什麼改變了。

## 提示

- 你不需要一次修改每個 Agent。從你最常使用的 Agents 添加記憶整合開始，然後擴展。
- 記憶指令是提示詞，不是程式碼。LLM 解釋它們並根據需要呼叫 MCP 工具。你可以調整措辭以符合你的風格。
- 任何支援 `remember`、`recall`、`rollback` 和 `search` 工具的 MCP 相容記憶伺服器都可以使用此工作流程。
