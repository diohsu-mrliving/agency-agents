# 🔨 Phase 3 Playbook — 建置與迭代

> **時程**：2–12 週（依範疇而定）| **代理人數**：15–30+ | **關卡守護者**：Agents Orchestrator

---

## 目標

透過持續的 Dev↔QA 循環實作所有功能。每項任務在下一項開始前必須通過驗證。這是大量工作發生的地方——也是 NEXUS 協調機制發揮最大價值之處。

## 前置條件

- [ ] Phase 2 品質關卡通過（基礎已驗證）
- [ ] Sprint Prioritizer backlog 已備妥，含 RICE 分數
- [ ] CI/CD 流程正常運作
- [ ] 設計系統與元件庫已就緒
- [ ] 含認證系統的 API 鷹架已就緒

## Dev↔QA 循環 — 核心機制

Agents Orchestrator 透過以下循環管理每項任務：

```
FOR EACH task IN sprint_backlog (ordered by RICE score):

  1. ASSIGN task to appropriate Developer Agent (see assignment matrix)
  2. Developer IMPLEMENTS task
  3. Evidence Collector TESTS task
     - Visual screenshots (desktop, tablet, mobile)
     - Functional verification against acceptance criteria
     - Brand consistency check
  4. IF verdict == PASS:
       Mark task complete
       Move to next task
     ELIF verdict == FAIL AND attempts < 3:
       Send QA feedback to Developer
       Developer FIXES specific issues
       Return to step 3
     ELIF attempts >= 3:
       ESCALATE to Agents Orchestrator
       Orchestrator decides: reassign, decompose, defer, or accept
  5. UPDATE pipeline status report
```

## 代理人分配矩陣

### 主要開發者分配

| 任務類別 | 主要代理人 | 備援代理人 | QA 代理人 |
|---------|---------|---------|---------|
| **React/Vue/Angular UI** | Frontend Developer | Rapid Prototyper | Evidence Collector |
| **REST/GraphQL API** | Backend Architect | Senior Developer | API Tester |
| **資料庫操作** | Backend Architect | — | API Tester |
| **行動端（iOS/Android）** | Mobile App Builder | — | Evidence Collector |
| **ML 模型/流程** | AI Engineer | — | Test Results Analyzer |
| **CI/CD/基礎設施** | DevOps Automator | Infrastructure Maintainer | Performance Benchmarker |
| **高級/複雜功能** | Senior Developer | Backend Architect | Evidence Collector |
| **快速原型/POC** | Rapid Prototyper | Frontend Developer | Evidence Collector |
| **WebXR/沉浸式** | XR Immersive Developer | — | Evidence Collector |
| **visionOS** | visionOS Spatial Engineer | macOS Spatial/Metal Engineer | Evidence Collector |
| **駕駛艙控制** | XR Cockpit Interaction Specialist | XR Interface Architect | Evidence Collector |
| **CLI/Terminal 工具** | Terminal Integration Specialist | — | API Tester |
| **程式碼智慧** | LSP/Index Engineer | — | Test Results Analyzer |
| **效能優化** | Performance Benchmarker | Infrastructure Maintainer | Performance Benchmarker |

### 專家支援（依需求啟動）

| 專家 | 何時啟動 | 觸發條件 |
|------|---------|---------|
| UI Designer | 元件需要視覺精修 | 開發者請求設計指引 |
| Whimsy Injector | 功能需要趣味感/個性 | UX 審查發現機會 |
| Visual Storyteller | 需要視覺敘事內容 | 內容需要視覺資源 |
| Brand Guardian | 品牌一致性疑慮 | QA 發現品牌偏差 |
| XR Interface Architect | 需要空間互動設計 | XR 功能需要 UX 指引 |
| Data Analytics Reporter | 需要深度數據分析 | 功能需要分析整合 |

## 平行建置軌道

NEXUS-Full 部署時，四條軌道同時運行：

### Track A：核心產品開發
```
Managed by: Agents Orchestrator (Dev↔QA loop)
Agents: Frontend Developer, Backend Architect, AI Engineer,
        Mobile App Builder, Senior Developer
QA: Evidence Collector, API Tester, Test Results Analyzer

Sprint cadence: 2-week sprints
Daily: Task implementation + QA validation
End of sprint: Sprint review + retrospective
```

### Track B：成長與行銷準備
```
Managed by: Project Shepherd
Agents: Growth Hacker, Content Creator, Social Media Strategist,
        App Store Optimizer

Sprint cadence: Aligned with Track A milestones
Activities:
- Growth Hacker → Design viral loops and referral mechanics
- Content Creator → Build launch content pipeline
- Social Media Strategist → Plan cross-platform campaign
- App Store Optimizer → Prepare store listing (if mobile)
```

### Track C：品質與營運
```
Managed by: Agents Orchestrator
Agents: Evidence Collector, API Tester, Performance Benchmarker,
        Workflow Optimizer, Experiment Tracker

Continuous activities:
- Evidence Collector → Screenshot QA for every task
- API Tester → Endpoint validation for every API task
- Performance Benchmarker → Periodic load testing
- Workflow Optimizer → Process improvement identification
- Experiment Tracker → A/B test setup for validated features
```

### Track D：品牌與體驗精修
```
Managed by: Brand Guardian
Agents: UI Designer, Brand Guardian, Visual Storyteller,
        Whimsy Injector

Triggered activities:
- UI Designer → Component refinement when QA identifies visual issues
- Brand Guardian → Periodic brand consistency audit
- Visual Storyteller → Visual narrative assets as features complete
- Whimsy Injector → Micro-interactions and delight moments
```

## Sprint 執行範本

### Sprint 規劃（第 1 天）

```
Sprint Prioritizer activates:
1. Review backlog with updated RICE scores
2. Select tasks for sprint based on team velocity
3. Assign tasks to developer agents
4. Identify dependencies and ordering
5. Set sprint goal and success criteria

Output: Sprint Plan with task assignments
```

### 每日執行（第 2 天至第 N-1 天）

```
Agents Orchestrator manages:
1. Current task status check
2. Dev↔QA loop execution
3. Blocker identification and resolution
4. Progress tracking and reporting

Status report format:
- Tasks completed today: [list]
- Tasks in QA: [list]
- Tasks in development: [list]
- Blocked tasks: [list with reason]
- QA pass rate: [X/Y]
```

### Sprint 檢視（第 N 天）

```
Project Shepherd facilitates:
1. Demo completed features
2. Review QA evidence for each task
3. Collect stakeholder feedback
4. Update backlog based on learnings

Participants: All active agents + stakeholders
Output: Sprint Review Summary
```

### Sprint 回顧

```
Workflow Optimizer facilitates:
1. What went well?
2. What could improve?
3. What will we change next sprint?
4. Process efficiency metrics

Output: Retrospective Action Items
```

## Orchestrator 決策邏輯

### 任務失敗處理

```
WHEN task fails QA:
  IF attempt == 1:
    → Send specific QA feedback to developer
    → Developer fixes ONLY the identified issues
    → Re-submit for QA
    
  IF attempt == 2:
    → Send accumulated QA feedback
    → Consider: Is the developer agent the right fit?
    → Developer fixes with additional context
    → Re-submit for QA
    
  IF attempt == 3:
    → ESCALATE
    → Options:
      a) Reassign to different developer agent
      b) Decompose task into smaller sub-tasks
      c) Revise approach/architecture
      d) Accept with known limitations (document)
      e) Defer to future sprint
    → Document decision and rationale
```

### 平行任務管理

```
WHEN multiple tasks have no dependencies:
  → Assign to different developer agents simultaneously
  → Each runs independent Dev↔QA loop
  → Orchestrator tracks all loops concurrently
  → Merge completed tasks in dependency order

WHEN task has dependencies:
  → Wait for dependency to pass QA
  → Then assign dependent task
  → Include dependency context in handoff
```

## 品質關卡檢查清單

| # | 標準 | 佐證來源 | 狀態 |
|---|------|---------|------|
| 1 | 所有 Sprint 任務通過 QA（完成率 100%） | 每項任務的 Evidence Collector 截圖 | ☐ |
| 2 | 所有 API 端點已驗證 | API Tester 迴歸報告 | ☐ |
| 3 | 效能基準已達標（P95 < 200ms） | Performance Benchmarker 報告 | ☐ |
| 4 | 品牌一致性已驗證（符合度 95% 以上） | Brand Guardian 稽核 | ☐ |
| 5 | 無關鍵 Bug（零個 P0/P1 未解決） | Test Results Analyzer 摘要 | ☐ |
| 6 | 所有驗收標準已達標 | 逐任務驗證 | ☐ |
| 7 | 所有 PR 的 Code Review 已完成 | Git 歷史佐證 | ☐ |

## 關卡決策

**關卡守護者**：Agents Orchestrator

- **PASS**：功能完整的應用程式 → 啟動 Phase 4
- **CONTINUE**：需要更多 Sprint → 繼續 Phase 3
- **ESCALATE**：系統性問題 → Studio Producer 介入

## 交接至 Phase 4

```markdown
## Phase 3 → Phase 4 Handoff Package

### For Reality Checker:
- Complete application (all features implemented)
- All QA evidence from Dev↔QA loops
- API Tester regression results
- Performance Benchmarker baseline data
- Brand Guardian consistency audit
- Known issues list (if any accepted limitations)

### For Legal Compliance Checker:
- Data handling implementation details
- Privacy policy implementation
- Consent management implementation
- Security measures implemented

### For Performance Benchmarker:
- Application URLs for load testing
- Expected traffic patterns
- Performance budgets from architecture

### For Infrastructure Maintainer:
- Production environment requirements
- Scaling configuration needs
- Monitoring alert thresholds
```

---

*Phase 3 完成的標誌：所有 Sprint 任務通過 QA、所有 API 端點已驗證、效能基準已達標，且無關鍵 Bug 尚未解決。*
