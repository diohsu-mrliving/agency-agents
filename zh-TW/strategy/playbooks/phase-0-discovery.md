# 🔍 Phase 0 Playbook — 情報與探索

> **時程**：3–7 天 | **代理人數**：6 | **關卡守護者**：Executive Summary Generator

---

## 目標

在投入資源前先驗證機會。在問題、市場與法規環境尚未釐清前，不開始建置。

## 前置條件

- [ ] 專案簡報或初始概念已存在
- [ ] 利害關係人贊助者已確認
- [ ] 探索階段預算已核准

## 代理人啟動順序

### Wave 1：平行啟動（第 1 天）

#### 🔍 Trend Researcher — 市場情報主導
```
Activate Trend Researcher for market intelligence on [PROJECT DOMAIN].

Deliverables required:
1. Competitive landscape analysis (direct + indirect competitors)
2. Market sizing: TAM, SAM, SOM with methodology
3. Trend lifecycle mapping: where is this market in the adoption curve?
4. 3-6 month trend forecast with confidence intervals
5. Investment and funding trends in the space

Sources: Minimum 15 unique, verified sources
Format: Strategic Report with executive summary
Timeline: 3 days
```

#### 💬 Feedback Synthesizer — 用戶需求分析
```
Activate Feedback Synthesizer for user needs analysis on [PROJECT DOMAIN].

Deliverables required:
1. Multi-channel feedback collection plan (surveys, interviews, reviews, social)
2. Sentiment analysis across existing user touchpoints
3. Pain point identification and prioritization (RICE scored)
4. Feature request analysis with business value estimation
5. Churn risk indicators from feedback patterns

Format: Synthesized Feedback Report with priority matrix
Timeline: 3 days
```

#### 🔍 UX Researcher — 用戶行為分析
```
Activate UX Researcher for user behavior analysis on [PROJECT DOMAIN].

Deliverables required:
1. User interview plan (5-10 target users)
2. Persona development (3-5 primary personas)
3. Journey mapping for primary user flows
4. Usability heuristic evaluation of competitor products
5. Behavioral insights with statistical validation

Format: Research Findings Report with personas and journey maps
Timeline: 5 days
```

### Wave 2：平行啟動（第 1 天，與 Wave 1 獨立進行）

#### 📊 Analytics Reporter — 數據環境評估
```
Activate Analytics Reporter for data landscape assessment on [PROJECT DOMAIN].

Deliverables required:
1. Existing data source audit (what data is available?)
2. Signal identification (what can we measure?)
3. Baseline metrics establishment
4. Data quality assessment with completeness scoring
5. Analytics infrastructure recommendations

Format: Data Audit Report with signal map
Timeline: 2 days
```

#### ⚖️ Legal Compliance Checker — 法規掃描
```
Activate Legal Compliance Checker for regulatory scan on [PROJECT DOMAIN].

Deliverables required:
1. Applicable regulatory frameworks (GDPR, CCPA, HIPAA, etc.)
2. Data handling requirements and constraints
3. Jurisdiction mapping for target markets
4. Compliance risk assessment with severity ratings
5. Blocking vs. manageable compliance issues

Format: Compliance Requirements Matrix
Timeline: 3 days
```

#### 🛠️ Tool Evaluator — 技術環境評估
```
Activate Tool Evaluator for technology landscape assessment on [PROJECT DOMAIN].

Deliverables required:
1. Technology stack assessment for the problem domain
2. Build vs. buy analysis for key components
3. Integration feasibility with existing systems
4. Open source vs. commercial evaluation
5. Technology risk assessment

Format: Tech Stack Assessment with recommendation matrix
Timeline: 2 days
```

## 匯聚點（第 5–7 天）

六位代理人全部交付報告後，Executive Summary Generator 進行綜合：

```
Activate Executive Summary Generator to synthesize Phase 0 findings.

Input documents:
1. Trend Researcher → Market Analysis Report
2. Feedback Synthesizer → Synthesized Feedback Report
3. UX Researcher → Research Findings Report
4. Analytics Reporter → Data Audit Report
5. Legal Compliance Checker → Compliance Requirements Matrix
6. Tool Evaluator → Tech Stack Assessment

Output: Executive Summary (≤500 words, SCQA format)
Decision required: GO / NO-GO / PIVOT
Include: Quantified market opportunity, validated user needs, regulatory path, technology feasibility
```

## 品質關卡檢查清單

| # | 標準 | 佐證來源 | 狀態 |
|---|------|---------|------|
| 1 | 市場機會已驗證，TAM > 最低可行門檻 | Trend Researcher 報告 | ☐ |
| 2 | ≥3 個具支撐數據的已驗證用戶痛點 | Feedback Synthesizer + UX Researcher | ☐ |
| 3 | 無阻礙性合規問題 | Legal Compliance Checker 矩陣 | ☐ |
| 4 | 關鍵指標與數據來源已識別 | Analytics Reporter 稽核 | ☐ |
| 5 | 技術棧可行且已評估 | Tool Evaluator 評估 | ☐ |
| 6 | 執行摘要已交付，含 GO/NO-GO 建議 | Executive Summary Generator | ☐ |

## 關卡決策

- **GO**：進入 Phase 1 — 策略與架構
- **NO-GO**：封存發現，記錄學習，重新導向資源
- **PIVOT**：根據發現調整範疇/方向，針對性地重新執行探索

## 交接至 Phase 1

```markdown
## Phase 0 → Phase 1 Handoff Package

### Documents to carry forward:
1. Market Analysis Report (Trend Researcher)
2. Synthesized Feedback Report (Feedback Synthesizer)
3. User Personas and Journey Maps (UX Researcher)
4. Data Audit Report (Analytics Reporter)
5. Compliance Requirements Matrix (Legal Compliance Checker)
6. Tech Stack Assessment (Tool Evaluator)
7. Executive Summary with GO decision (Executive Summary Generator)

### Key constraints identified:
- [Regulatory constraints from Legal Compliance Checker]
- [Technical constraints from Tool Evaluator]
- [Market timing constraints from Trend Researcher]

### Priority user needs (for Sprint Prioritizer):
1. [Pain point 1 — from Feedback Synthesizer]
2. [Pain point 2 — from UX Researcher]
3. [Pain point 3 — from Feedback Synthesizer]
```

---

*Phase 0 完成的標誌：Executive Summary Generator 交付 GO 決策，並附有來自六位探索代理人的支撐佐證。*
