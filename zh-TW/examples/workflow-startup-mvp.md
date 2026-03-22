# 多 Agent 工作流程：新創 MVP

> 逐步範例，說明如何協調多個 Agents，從想法到交付的 MVP。

## 場景

你正在建立一個 SaaS MVP——一個遠端團隊的回顧工具。你有 4 週的時間來交付一個帶有使用者註冊、核心功能和 Landing Page 的可運作產品。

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
```

**步驟 2 — 啟用 UX Researcher（平行）**

```
Activate UX Researcher.

I'm building a team retrospective tool for remote teams (5-20 people).
Competitors: EasyRetro, Retrium, Parabol.

Run a quick competitive analysis and identify:
1. What features are table stakes
2. Where competitors fall short
3. One differentiator we could own

Output a 1-page research brief.
```

**步驟 3 — 移交給 Backend Architect**

```
Activate Backend Architect.

Here's our sprint plan: [paste Sprint Prioritizer output]
Here's our research brief: [paste UX Researcher output]

Design the API and database schema for RetroBoard.
Stack: Node.js, Express, PostgreSQL, Socket.io for real-time.

Deliver:
1. Database schema (SQL)
2. REST API endpoints list
3. WebSocket events for real-time board updates
4. Auth strategy recommendation
```

### 第 2 週：建立核心功能

**步驟 4 — 啟用 Frontend Developer + Rapid Prototyper**

```
Activate Frontend Developer.

Here's the API spec: [paste Backend Architect output]

Build the RetroBoard React app:
- Stack: React, TypeScript, Tailwind, Socket.io-client
- Pages: Login, Dashboard, Board view
- Components: RetroCard, VoteButton, ActionItem, BoardColumn

Start with the Board view — it's the core experience.
Focus on real-time: when one user adds a card, everyone sees it.
```

**步驟 5 — 中途的現實檢查**

```
Activate Reality Checker.

We're at week 2 of a 4-week MVP build for RetroBoard.

Here's what we have so far:
- Database schema: [paste]
- API endpoints: [paste]
- Frontend components: [paste]

Evaluate:
1. Can we realistically ship in 2 more weeks?
2. What should we cut to make the deadline?
3. Any technical debt that will bite us at launch?
```

### 第 3 週：潤飾 + Landing Page

**步驟 6 — Frontend Developer 繼續，Growth Hacker 開始**

```
Activate Growth Hacker.

Product: RetroBoard — team retrospective tool, launching in 1 week.
Target: Engineering managers and scrum masters at remote-first companies.
Budget: $0 (organic launch only).

Create a launch plan:
1. Landing page copy (hero, features, CTA)
2. Launch channels (Product Hunt, Reddit, Hacker News, Twitter)
3. Day-by-day launch sequence
4. Metrics to track in week 1
```

### 第 4 週：上線

**步驟 7 — 最終現實檢查**

```
Activate Reality Checker.

RetroBoard is ready to launch. Evaluate production readiness:

- Live URL: [url]
- Test accounts created: yes
- Error monitoring: Sentry configured
- Database backups: daily automated

Run through the launch checklist and give a GO / NO-GO decision.
Require evidence for each criterion.
```

## 關鍵模式

1. **循序移交**：每個 Agent 的輸出成為下一個 Agent 的輸入
2. **平行工作**：UX Researcher 和 Sprint Prioritizer 可以在第 1 週同時運行
3. **品質門禁**：Reality Checker 在中途和上線前防止交付損壞的程式碼
4. **情境傳遞**：始終將前一個 Agent 的輸出貼入下一個提示詞——不要摘要，使用完整輸出

## 提示

- 在步驟之間複製貼上 Agent 輸出——不要摘要，使用完整輸出
- 如果 Reality Checker 標記了問題，循回到相關專家解決它
- 一旦你熟悉了手動版本，記得考慮使用 Orchestrator Agent 來自動化此流程
