# 🚀 Runbook：新創 MVP 建置

> **模式**：NEXUS-Sprint | **時程**：4–6 週 | **代理人數**：18–22

---

## 情境

你正在建置一個新創 MVP——一個需要在短時間內驗證產品市場契合度的新產品。速度重要，品質同樣重要。你需要在 4–6 週內從想法做到有真實用戶的上線產品。

## 代理人陣容

### 核心團隊（始終啟動）
| 代理人 | 角色 |
|--------|------|
| Agents Orchestrator | 流程控制器 |
| Senior Project Manager | 規格轉任務 |
| Sprint Prioritizer | Backlog 管理 |
| UX Architect | 技術基礎 |
| Frontend Developer | UI 實作 |
| Backend Architect | API 與資料庫 |
| DevOps Automator | CI/CD 與部署 |
| Evidence Collector | 每項任務的 QA |
| Reality Checker | 最終品質關卡 |

### 成長團隊（第 3 週以後啟動）
| 代理人 | 角色 |
|--------|------|
| Growth Hacker | 獲客策略 |
| Content Creator | 上市內容 |
| Social Media Strategist | 社群活動 |

### 支援團隊（依需求啟動）
| 代理人 | 角色 |
|--------|------|
| Brand Guardian | 品牌識別 |
| Analytics Reporter | 指標與 Dashboard |
| Rapid Prototyper | 快速驗證實驗 |
| AI Engineer | 若產品包含 AI 功能 |
| Performance Benchmarker | 上市前壓力測試 |
| Infrastructure Maintainer | 生產環境設置 |

## 逐週執行計畫

### 第 1 週：探索 + 架構（壓縮版 Phase 0 + Phase 1）

```
Day 1-2: Compressed Discovery
├── Trend Researcher → Quick competitive scan (1 day, not full report)
├── UX Architect → Wireframe key user flows
└── Senior Project Manager → Convert spec to task list

Day 3-4: Architecture
├── UX Architect → CSS design system + component architecture
├── Backend Architect → System architecture + database schema
├── Brand Guardian → Quick brand foundation (colors, typography, voice)
└── Sprint Prioritizer → RICE-scored backlog + sprint plan

Day 5: Foundation Setup
├── DevOps Automator → CI/CD pipeline + environments
├── Frontend Developer → Project scaffolding
├── Backend Architect → Database + API scaffold
└── Quality Gate: Architecture Package approved
```

### 第 2–3 週：核心建置（Phase 2 + Phase 3）

```
Sprint 1 (Week 2):
├── Agents Orchestrator manages Dev↔QA loop
├── Frontend Developer → Core UI (auth, main views, navigation)
├── Backend Architect → Core API (auth, CRUD, business logic)
├── Evidence Collector → QA every completed task
├── AI Engineer → ML features if applicable
└── Sprint Review at end of week

Sprint 2 (Week 3):
├── Continue Dev↔QA loop for remaining features
├── Growth Hacker → Design viral mechanics + referral system
├── Content Creator → Begin launch content creation
├── Analytics Reporter → Set up tracking and dashboards
└── Sprint Review at end of week
```

### 第 4 週：精修 + 強化（Phase 4）

```
Day 1-2: Quality Sprint
├── Evidence Collector → Full screenshot suite
├── Performance Benchmarker → Load testing
├── Frontend Developer → Fix QA issues
├── Backend Architect → Fix API issues
└── Brand Guardian → Brand consistency audit

Day 3-4: Reality Check
├── Reality Checker → Final integration testing
├── Infrastructure Maintainer → Production readiness
└── DevOps Automator → Production deployment prep

Day 5: Gate Decision
├── Reality Checker verdict
├── IF NEEDS WORK: Quick fix cycle (2-3 days)
├── IF READY: Proceed to launch
└── Executive Summary Generator → Stakeholder briefing
```

### 第 5–6 週：上市 + 成長（Phase 5）

```
Week 5: Launch
├── DevOps Automator → Production deployment
├── Growth Hacker → Activate acquisition channels
├── Content Creator → Publish launch content
├── Social Media Strategist → Cross-platform campaign
├── Analytics Reporter → Real-time monitoring
└── Support Responder → User support active

Week 6: Optimize
├── Growth Hacker → Analyze and optimize channels
├── Feedback Synthesizer → Collect early user feedback
├── Experiment Tracker → Launch A/B tests
├── Analytics Reporter → Week 1 analysis
└── Sprint Prioritizer → Plan iteration sprint
```

## 關鍵決策點

| 決策點 | 時機 | 決策者 |
|--------|------|--------|
| 概念可行/不可行 | 第 2 天結束 | Studio Producer |
| 架構核准 | 第 4 天結束 | Senior Project Manager |
| MVP 功能範疇 | Sprint 規劃 | Sprint Prioritizer |
| 生產就緒性 | 第 4 週第 5 天 | Reality Checker |
| 上市時機 | Reality Checker READY 之後 | Studio Producer |

## 成功標準

| 指標 | 目標 |
|------|------|
| 上線時間 | ≤ 6 週 |
| 核心功能完成度 | MVP 範疇 100% |
| 首批用戶入駐 | 上市後 48 小時內 |
| 系統 uptime | 第一週 > 99% |
| 收集到的用戶回饋 | 前兩週 ≥ 50 則 |

## 常見陷阱與因應措施

| 陷阱 | 因應措施 |
|------|---------|
| 建置過程中的範疇蔓延 | Sprint Prioritizer 強制執行 MoSCoW——「不做」就是不做 |
| 為擴展性過度工程化 | 採用 Rapid Prototyper 思維——先驗證，後擴展 |
| 為求速度跳過 QA | Evidence Collector 針對每項任務執行——無例外 |
| 未建立監控就上市 | Infrastructure Maintainer 在第 1 週設置監控 |
| 沒有回饋機制 | 分析 + 回饋收集在 Sprint 1 即納入建置 |
