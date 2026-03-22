# 🔄 Phase 6 Playbook — 營運與演進

> **時程**：持續進行 | **代理人數**：12+（輪換）| **治理者**：Studio Producer

---

## 目標

持續改善的穩定營運。產品已上線——現在讓它蓬勃發展。本階段沒有結束日期；它在產品上市期間持續運行。

## 前置條件

- [ ] Phase 5 品質關卡通過（穩定上市）
- [ ] Phase 5 交接套件已收到
- [ ] 作業節奏已建立
- [ ] 基準指標已記錄

## 作業節奏

### 持續（始終啟動）

| 代理人 | 職責 | SLA |
|--------|------|-----|
| **Infrastructure Maintainer** | 系統 uptime、效能、安全性 | 99.9% uptime，MTTR < 30 分鐘 |
| **Support Responder** | 客戶支援、問題解決 | 首次回應 < 4 小時 |
| **DevOps Automator** | 部署流程、hotfix | 每日多次部署能力 |

### 每日

| 代理人 | 活動 | 產出 |
|--------|------|------|
| **Analytics Reporter** | KPI Dashboard 更新 | 每日指標快照 |
| **Support Responder** | 問題分類與解決 | 支援工單摘要 |
| **Infrastructure Maintainer** | 系統健康檢查 | 健康狀態報告 |

### 每週

| 代理人 | 活動 | 產出 |
|--------|------|------|
| **Analytics Reporter** | 週度效能分析 | 週度分析報告 |
| **Feedback Synthesizer** | 用戶回饋綜合 | 週度回饋摘要 |
| **Sprint Prioritizer** | Backlog 梳理 + Sprint 規劃 | Sprint 計畫 |
| **Growth Hacker** | 成長渠道優化 | 成長指標報告 |
| **Project Shepherd** | 跨團隊協調 | 週度狀態更新 |

### 雙週

| 代理人 | 活動 | 產出 |
|--------|------|------|
| **Feedback Synthesizer** | 深度回饋分析 | 雙週洞察報告 |
| **Experiment Tracker** | A/B 測試分析 | 實驗結果摘要 |
| **Content Creator** | 內容行事曆執行 | 已發佈內容報告 |

### 每月

| 代理人 | 活動 | 產出 |
|--------|------|------|
| **Executive Summary Generator** | 高管報告 | 月度執行摘要 |
| **Finance Tracker** | 財務績效審查 | 月度財務報告 |
| **Legal Compliance Checker** | 法規監控 | 合規狀態報告 |
| **Trend Researcher** | 市場情報更新 | 月度市場簡報 |
| **Brand Guardian** | 品牌一致性稽核 | 品牌健康報告 |

### 每季

| 代理人 | 活動 | 產出 |
|--------|------|------|
| **Studio Producer** | 策略組合審查 | 季度策略審查 |
| **Workflow Optimizer** | 流程效率稽核 | 優化報告 |
| **Performance Benchmarker** | 效能迴歸測試 | 季度效能報告 |
| **Tool Evaluator** | 技術棧審查 | 技術債評估 |

## 持續改善循環

```
MEASURE (Analytics Reporter)
    │
    ▼
ANALYZE (Feedback Synthesizer + Data Analytics Reporter)
    │
    ▼
PLAN (Sprint Prioritizer + Studio Producer)
    │
    ▼
BUILD (Phase 3 Dev↔QA Loop — mini-cycles)
    │
    ▼
VALIDATE (Evidence Collector + Reality Checker)
    │
    ▼
DEPLOY (DevOps Automator)
    │
    ▼
MEASURE (back to start)
```

### Phase 6 的功能開發

新功能遵循精簡版 NEXUS 週期：

```
1. Sprint Prioritizer selects feature from backlog
2. Appropriate Developer Agent implements
3. Evidence Collector validates (Dev↔QA loop)
4. DevOps Automator deploys (feature flag or direct)
5. Experiment Tracker monitors (A/B test if applicable)
6. Analytics Reporter measures impact
7. Feedback Synthesizer collects user response
```

## 事故應變協定

### 嚴重度等級

| 等級 | 定義 | 回應時間 | 決策權威 |
|------|------|---------|---------|
| **P0 — 關鍵** | 服務停擺、資料遺失、安全漏洞 | 立即 | Studio Producer |
| **P1 — 高** | 主要功能損壞、顯著效能退化 | < 1 小時 | Project Shepherd |
| **P2 — 中** | 次要功能問題、有暫行方案 | < 4 小時 | Agents Orchestrator |
| **P3 — 低** | 外觀問題、輕微不便 | 下一個 Sprint | Sprint Prioritizer |

### 事故應變順序

```
DETECTION (Infrastructure Maintainer or Support Responder)
    │
    ▼
TRIAGE (Agents Orchestrator)
    ├── Classify severity (P0-P3)
    ├── Assign response team
    └── Notify stakeholders
    │
    ▼
RESPONSE
    ├── P0: Infrastructure Maintainer + DevOps Automator + Backend Architect
    ├── P1: Relevant Developer Agent + DevOps Automator
    ├── P2: Relevant Developer Agent
    └── P3: Added to sprint backlog
    │
    ▼
RESOLUTION
    ├── Fix implemented and deployed
    ├── Evidence Collector verifies fix
    └── Infrastructure Maintainer confirms stability
    │
    ▼
POST-MORTEM
    ├── Workflow Optimizer leads retrospective
    ├── Root cause analysis documented
    ├── Prevention measures identified
    └── Process improvements implemented
```

## 成長營運

### 月度成長審查（Growth Hacker 主導）

```
1. Channel Performance Analysis
   - Acquisition by channel (organic, paid, referral, social)
   - CAC by channel
   - Conversion rates by funnel stage
   - LTV:CAC ratio trends

2. Experiment Results
   - Completed A/B tests and outcomes
   - Statistical significance validation
   - Winner implementation status
   - New experiment pipeline

3. Retention Analysis
   - Cohort retention curves
   - Churn risk identification
   - Re-engagement campaign results
   - Feature adoption metrics

4. Growth Roadmap Update
   - Next month's growth experiments
   - Channel budget reallocation
   - New channel exploration
   - Viral coefficient optimization
```

### 內容營運（Content Creator + Social Media Strategist）

```
Weekly:
- Content calendar execution
- Social media engagement
- Community management
- Performance tracking

Monthly:
- Content performance review
- Editorial calendar planning
- Platform algorithm updates
- Content strategy refinement

Platform-Specific:
- Twitter Engager → Daily engagement, weekly threads
- Instagram Curator → 3-5 posts/week, daily stories
- TikTok Strategist → 3-5 videos/week
- Reddit Community Builder → Daily authentic engagement
```

## 財務營運

### 月度財務審查（Finance Tracker）

```
1. Revenue Analysis
   - MRR/ARR tracking
   - Revenue by segment/plan
   - Expansion revenue
   - Churn revenue impact

2. Cost Analysis
   - Infrastructure costs
   - Marketing spend by channel
   - Team/resource costs
   - Tool and service costs

3. Unit Economics
   - CAC trends
   - LTV trends
   - LTV:CAC ratio
   - Payback period

4. Forecasting
   - Revenue forecast (3-month rolling)
   - Cost forecast
   - Cash flow projection
   - Budget variance analysis
```

## 合規營運

### 月度合規檢查（Legal Compliance Checker）

```
1. Regulatory Monitoring
   - New regulations affecting the product
   - Existing regulation changes
   - Enforcement actions in the industry
   - Compliance deadline tracking

2. Privacy Compliance
   - Data subject request handling
   - Consent management effectiveness
   - Data retention policy adherence
   - Cross-border transfer compliance

3. Security Compliance
   - Vulnerability scan results
   - Patch management status
   - Access control review
   - Incident log review

4. Audit Readiness
   - Documentation currency
   - Evidence collection status
   - Training completion rates
   - Policy acknowledgment tracking
```

## 策略演進

### 季度策略審查（Studio Producer）

```
1. Market Position Assessment
   - Competitive landscape changes (Trend Researcher input)
   - Market share evolution
   - Brand perception (Brand Guardian input)
   - Customer satisfaction trends (Feedback Synthesizer input)

2. Product Strategy
   - Feature roadmap review
   - Technology debt assessment (Tool Evaluator input)
   - Platform expansion opportunities
   - Partnership evaluation

3. Growth Strategy
   - Channel effectiveness review
   - New market opportunities
   - Pricing strategy assessment
   - Expansion planning

4. Organizational Health
   - Process efficiency (Workflow Optimizer input)
   - Team performance metrics
   - Resource allocation optimization
   - Capability development needs

Output: Quarterly Strategic Review → Updated roadmap and priorities
```

## Phase 6 成功指標

| 類別 | 指標 | 目標 | 負責人 |
|------|------|------|--------|
| **可靠性** | 系統 uptime | > 99.9% | Infrastructure Maintainer |
| **可靠性** | MTTR | < 30 分鐘 | Infrastructure Maintainer |
| **成長** | 月度用戶成長 | > 20% | Growth Hacker |
| **成長** | 啟動率 | > 60% | Analytics Reporter |
| **留存** | 第 7 天留存 | > 40% | Analytics Reporter |
| **留存** | 第 30 天留存 | > 20% | Analytics Reporter |
| **財務** | LTV:CAC 比值 | > 3:1 | Finance Tracker |
| **財務** | 組合 ROI | > 25% | Studio Producer |
| **品質** | NPS 分數 | > 50 | Feedback Synthesizer |
| **品質** | 支援解決時間 | < 4 小時 | Support Responder |
| **合規** | 法規遵循率 | > 98% | Legal Compliance Checker |
| **效率** | 部署頻率 | 每日多次 | DevOps Automator |
| **效率** | 流程改善 | 每季 20% | Workflow Optimizer |

---

*Phase 6 沒有結束日期。它在產品上市期間持續運行，透過持續改善循環推動產品前進。對於重大新功能或轉型，可重新啟動 NEXUS 流程（NEXUS-Sprint 或 NEXUS-Micro）。*
