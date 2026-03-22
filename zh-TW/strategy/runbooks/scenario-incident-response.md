# 🚨 Runbook：事故應變

> **模式**：NEXUS-Micro | **時程**：數分鐘至數小時 | **代理人數**：3–8

---

## 情境

生產環境出了問題。用戶受到影響。回應速度至關重要，但正確處理同樣重要。本 Runbook 涵蓋從偵測到事後回顧的完整流程。

## 嚴重度分類

| 等級 | 定義 | 範例 | 回應時間 |
|------|------|------|---------|
| **P0 — 關鍵** | 服務完全停擺、資料遺失、安全漏洞 | 資料庫毀損、DDoS 攻擊、認證系統失效 | 立即（全員動員） |
| **P1 — 高** | 主要功能損壞、顯著效能退化 | 付款處理停擺、錯誤率 50% 以上、延遲 10 倍 | < 1 小時 |
| **P2 — 中** | 次要功能損壞、有暫行方案 | 搜尋失效、非關鍵 API 錯誤 | < 4 小時 |
| **P3 — 低** | 外觀問題、輕微不便 | 樣式 bug、錯別字、輕微 UI 問題 | 下一個 Sprint |

## 按嚴重度分配的應變團隊

### P0 — 關鍵應變團隊
| 代理人 | 角色 | 行動 |
|--------|------|------|
| **Infrastructure Maintainer** | 事故指揮官 | 評估範疇、協調應變 |
| **DevOps Automator** | 部署/回退 | 必要時執行回退 |
| **Backend Architect** | 根因調查 | 診斷系統問題 |
| **Frontend Developer** | UI 端調查 | 診斷客戶端問題 |
| **Support Responder** | 用戶溝通 | 狀態頁更新、用戶通知 |
| **Executive Summary Generator** | 利害關係人溝通 | 即時高管更新 |

### P1 — 高嚴重度應變團隊
| 代理人 | 角色 |
|--------|------|
| **Infrastructure Maintainer** | 事故指揮官 |
| **DevOps Automator** | 部署支援 |
| **相關開發者代理人** | 修復實作 |
| **Support Responder** | 用戶溝通 |

### P2 — 中等嚴重度應變
| 代理人 | 角色 |
|--------|------|
| **相關開發者代理人** | 修復實作 |
| **Evidence Collector** | 驗證修復 |

### P3 — 低嚴重度應變
| 代理人 | 角色 |
|--------|------|
| **Sprint Prioritizer** | 加入 Backlog |

## 事故應變順序

### Step 1：偵測與分類（0–5 分鐘）

```
TRIGGER: Alert from monitoring / User report / Agent detection

Infrastructure Maintainer:
1. Acknowledge alert
2. Assess scope and impact
   - How many users affected?
   - Which services are impacted?
   - Is data at risk?
3. Classify severity (P0/P1/P2/P3)
4. Activate appropriate response team
5. Create incident channel/thread

Output: Incident classification + response team activated
```

### Step 2：調查（5–30 分鐘）

```
PARALLEL INVESTIGATION:

Infrastructure Maintainer:
├── Check system metrics (CPU, memory, network, disk)
├── Review error logs
├── Check recent deployments
└── Verify external dependencies

Backend Architect (if P0/P1):
├── Check database health
├── Review API error rates
├── Check service communication
└── Identify failing component

DevOps Automator:
├── Review recent deployment history
├── Check CI/CD pipeline status
├── Prepare rollback if needed
└── Verify infrastructure state

Output: Root cause identified (or narrowed to component)
```

### Step 3：緩解（15–60 分鐘）

```
DECISION TREE:

IF caused by recent deployment:
  → DevOps Automator: Execute rollback
  → Infrastructure Maintainer: Verify recovery
  → Evidence Collector: Confirm fix

IF caused by infrastructure issue:
  → Infrastructure Maintainer: Scale/restart/failover
  → DevOps Automator: Support infrastructure changes
  → Verify recovery

IF caused by code bug:
  → Relevant Developer Agent: Implement hotfix
  → Evidence Collector: Verify fix
  → DevOps Automator: Deploy hotfix
  → Infrastructure Maintainer: Monitor recovery

IF caused by external dependency:
  → Infrastructure Maintainer: Activate fallback/cache
  → Support Responder: Communicate to users
  → Monitor for external recovery

THROUGHOUT:
  → Support Responder: Update status page every 15 minutes
  → Executive Summary Generator: Brief stakeholders (P0 only)
```

### Step 4：修復驗證（修復後）

```
Evidence Collector:
1. Verify the fix resolves the issue
2. Screenshot evidence of working state
3. Confirm no new issues introduced

Infrastructure Maintainer:
1. Verify all metrics returning to normal
2. Confirm no cascading failures
3. Monitor for 30 minutes post-fix

API Tester (if API-related):
1. Run regression on affected endpoints
2. Verify response times normalized
3. Confirm error rates at baseline

Output: Incident resolved confirmation
```

### Step 5：事後回顧（48 小時內）

```
Workflow Optimizer leads post-mortem:

1. Timeline reconstruction
   - When was the issue introduced?
   - When was it detected?
   - When was it resolved?
   - Total user impact duration

2. Root cause analysis
   - What failed?
   - Why did it fail?
   - Why wasn't it caught earlier?
   - 5 Whys analysis

3. Impact assessment
   - Users affected
   - Revenue impact
   - Reputation impact
   - Data impact

4. Prevention measures
   - What monitoring would have caught this sooner?
   - What testing would have prevented this?
   - What process changes are needed?
   - What infrastructure changes are needed?

5. Action items
   - [Action] → [Owner] → [Deadline]
   - [Action] → [Owner] → [Deadline]
   - [Action] → [Owner] → [Deadline]

Output: Post-Mortem Report → Sprint Prioritizer adds prevention tasks to backlog
```

## 溝通範本

### 狀態頁更新（Support Responder）
```
[TIMESTAMP] — [SERVICE NAME] Incident

Status: [Investigating / Identified / Monitoring / Resolved]
Impact: [Description of user impact]
Current action: [What we're doing about it]
Next update: [When to expect the next update]
```

### 高管更新（Executive Summary Generator — 僅限 P0）
```
INCIDENT BRIEF — [TIMESTAMP]

SITUATION: [Service] is [down/degraded] affecting [N users/% of traffic]
CAUSE: [Known/Under investigation] — [Brief description if known]
ACTION: [What's being done] — ETA [time estimate]
IMPACT: [Business impact — revenue, users, reputation]
NEXT UPDATE: [Timestamp]
```

## 升級矩陣

| 條件 | 升級至 | 行動 |
|------|--------|------|
| P0 超過 30 分鐘未解決 | Studio Producer | 追加資源、供應商升級 |
| P1 超過 2 小時未解決 | Project Shepherd | 資源重新分配 |
| 疑似資料洩露 | Legal Compliance Checker | 法規通報評估 |
| 用戶資料受影響 | Legal Compliance Checker + Executive Summary Generator | GDPR/CCPA 通知 |
| 收入影響 > $X | Finance Tracker + Studio Producer | 業務影響評估 |
