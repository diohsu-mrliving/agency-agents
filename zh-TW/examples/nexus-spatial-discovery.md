# Nexus Spatial：完整 Agency 探索練習

> **練習類型：** 多 Agent 產品探索
> **日期：** 2026 年 3 月 5 日
> **部署 Agents 數：** 8（平行）
> **時長：** 約 10 分鐘掛鐘時間
> **目的：** 展示從機會識別到全面規劃的完整 Agency 協調

---

## 目錄

1. [機會](#1-機會)
2. [市場驗證](#2-市場驗證)
3. [技術架構](#3-技術架構)
4. [品牌策略](#4-品牌策略)
5. [上市與成長](#5-上市與成長)
6. [客戶支援藍圖](#6-客戶支援藍圖)
7. [UX 研究與設計方向](#7-ux-研究與設計方向)
8. [專案執行計畫](#8-專案執行計畫)
9. [空間介面架構](#9-空間介面架構)
10. [跨 Agent 綜合](#10-跨-agent-綜合)

---

## 1. 機會

### 如何發現的

跨多個來源的網路研究識別出三個匯聚的趨勢：

- **AI 基礎設施/協調**是成長最快的軟體類別（AI 協調市場在 2026 年估值約 135 億美元，22%+ 複合年成長率）
- **空間運算**（Vision Pro、WebXR）正在成熟，但缺乏殺手級企業應用
- 每個現有的 AI 工作流程工具（LangSmith、n8n、Flowise、CrewAI）都是**平面的 2D 儀表板**

### 概念：Nexus Spatial

空間運算中的 AI Agent 指揮中心——一個 VisionOS + WebXR 應用，為協調、監控和與 AI Agents 互動提供沉浸式 3D 指揮中心。使用者將 Agent 管線視覺化為 3D 節點圖，在空間面板中監控即時輸出，透過 3D 空間的拖放建立工作流程，並在共享空間環境中協作。

### 為何此 Agency 具有獨特定位

Agency 在空間運算方面擁有深厚的專業知識（XR 開發者、visionOS 工程師、Metal 專家、介面架構師），同時具備完整的工程、設計、行銷和運營堆疊——對於需要空間運算掌握和企業軟體嚴謹性的產品來說，這是罕見的組合。

### 來源

- [Profitable SaaS Ideas 2026 (273K+ Reviews)](https://bigideasdb.com/profitable-saas-micro-saas-ideas-2026)
- [2026 SaaS and AI Revolution: 20 Top Trends](https://fungies.io/the-2026-saas-and-ai-revolution-20-top-trends/)
- [Top 21 Underserved Markets 2026](https://mktclarity.com/blogs/news/list-underserved-niches)
- [Fastest Growing Products 2026 - G2](https://www.g2.com/best-software-companies/fastest-growing)
- [PwC 2026 AI Business Predictions](https://www.pwc.com/us/en/tech-effect/ai-analytics/ai-predictions.html)

---

## 2. 市場驗證

**Agent：** Product Trend Researcher

### 結論：有條件推進——2D 優先，空間其次

### 市場規模

| 細分市場 | 2026 估值 | 成長 |
|---------|-----------|--------|
| AI 協調工具 | 135 億美元 | 22.3% 複合年成長率 |
| 自主 AI Agents | 85 億美元 | 複合年成長率 45.8%，至 2030 年達 503 億美元 |
| 延伸實境 | 106.4 億美元 | 40.95% 複合年成長率 |
| 空間運算（廣義） | 1700-2200 億美元 | 依定義而異 |

### 競爭格局

**AI Agent 協調（均為 2D）：**

| 工具 | 優勢 | UX 缺口 |
|------|----------|--------|
| LangChain/LangSmith | 基於圖的協調，每使用者每月 39 美元 | 平面儀表板；複雜圖形在大規模下難以閱讀 |
| CrewAI | 100K+ 開發者，快速執行 | CLI 優先，視覺工具極少 |
| Microsoft Agent Framework | 企業整合 | 嵌入 Azure 入口，無獨立 UI |
| n8n | 視覺工作流程建立器，每月 20-50 美元 | 2D 畫布難以處理 Agent 關係 |
| Flowise | 拖放 AI 流程 | 僅限線性流程，無多 Agent 監控 |

**「指揮中心」產品（新興，均為 2D）：**
- cmd-deck：AI 程式碼 Agent 的看板
- Supervity Agent Command Center：企業可觀測性
- OpenClaw Command Center：Agent 艦隊管理
- Mission Control AI：合成工作者管理
- Mission Control HQ：基於小組的協調

**缺口：** 產品要麼是空間但非 AI 焦點，要麼是 AI 焦點但平面 2D。沒有產品處於交叉點。

### Vision Pro 現實檢查

- 全球安裝基礎：約 100 萬台（銷售量比發布時下降 95%）
- Apple 已將焦點轉向輕量 AR 眼鏡
- 只存在約 3,000 個 visionOS 專屬應用
- **影響：** 不要以 visionOS 為首。先以網頁為首，添加 WebXR，原生 visionOS 最後。

### WebXR 作為分發解鎖

- Safari 在 2025 年底採用 WebXR Device API
- 2026 年 WebXR 採用率提升 40%
- WebGPU 在瀏覽器中提供接近原生的渲染
- Android XR 支援 WebXR 和 OpenXR 標準

### 目標人物誌和定價

| 層級 | 價格 | 目標 |
|------|-------|--------|
| Explorer | 免費 | 開發者、獨立建造者（3 個 Agent，WebXR 檢視器） |
| Pro | 每使用者每月 99 美元 | 小型團隊（25 個 Agents，協作） |
| Team | 每使用者每月 249 美元 | 中型市場 AI 團隊（無限 Agents，分析） |
| Enterprise | 自訂（每月 2K-10K 美元） | 大型企業（SSO、RBAC、本地部署、SLA） |

### 建議的分階段策略

1. **第 1-6 個月：** 建立具有 Three.js 2.5D 能力的高級 2D 網頁儀表板。目標：50 個付費團隊，MRR 6 萬美元。
2. **第 6-12 個月：** 添加可選的 WebXR 空間模式（基於瀏覽器）。目標：200 個團隊，MRR 30 萬美元。
3. **第 12-18 個月：** 只有在空間需求得到驗證後才推出原生 visionOS 應用。目標：500 個團隊，MRR 100 萬美元以上。

### 主要風險

| 風險 | 嚴重程度 |
|------|----------|
| Vision Pro 安裝基礎極小 | 高 |
| 「尋找問題的空間解決方案」——3D 真的比 2D 好 10 倍嗎？ | 高 |
| 擁擠的「指揮中心」定位（已有 5 個以上產品） | 中 |
| 企業空間運算採用仍處於早期 | 中 |
| 跨 AI 框架的整合複雜性 | 中 |

### 來源

- [MarketsandMarkets - AI Orchestration Market](https://www.marketsandmarkets.com/Market-Reports/ai-orchestration-market-148121911.html)
- [Deloitte - AI Agent Orchestration Predictions 2026](https://www.deloitte.com/us/en/insights/industry/technology/technology-media-and-telecom-predictions/2026/ai-agent-orchestration.html)
- [Mordor Intelligence - Extended Reality Market](https://www.mordorintelligence.com/industry-reports/extended-reality-xr-market)
- [Fintool - Vision Pro Production Halted](https://fintool.com/news/apple-vision-pro-production-halt)
- [MadXR - WebXR Browser-Based Experiences 2026](https://www.madxr.io/webxr-browser-immersive-experiences-2026.html)

---

## 3. 技術架構

**Agent：** Backend Architect

### 系統概覽

具有清晰所有權邊界的 8 服務架構，設計用於水平擴展和提供者無關的 AI 整合。

```
+------------------------------------------------------------------+
|                     CLIENT TIER                                   |
|  VisionOS Native (Swift/RealityKit)  |  WebXR (React Three Fiber) |
+------------------------------------------------------------------+
                              |
+-----------------------------v------------------------------------+
|                      API GATEWAY (Kong / AWS API GW)              |
|  Rate limiting | JWT validation | WebSocket upgrade | TLS        |
+------------------------------------------------------------------+
                              |
+------------------------------------------------------------------+
|                      SERVICE TIER                                 |
|  Auth | Workspace | Workflow | Orchestration (Rust) |             |
|  Collaboration (Yjs CRDT) | Streaming (WS) | Plugin | Billing    |
+------------------------------------------------------------------+
                              |
+------------------------------------------------------------------+
|                      DATA TIER                                    |
|  PostgreSQL 16 | Redis 7 Cluster | S3 | ClickHouse | NATS        |
+------------------------------------------------------------------+
                              |
+------------------------------------------------------------------+
|                    AI PROVIDER TIER                                |
|  OpenAI | Anthropic | Google | Local Models | Custom Plugins      |
+------------------------------------------------------------------+
```

### 技術堆疊

| 元件 | 技術 | 理由 |
|-----------|------------|-----------|
| 協調引擎 | **Rust** | 毫秒以下的調度，零 GC 停頓，Agent 沙盒的記憶體安全 |
| API 服務 | TypeScript / NestJS | 以 CRUD 為主的服務的開發者速度 |
| visionOS 客戶端 | Swift 6、SwiftUI、RealityKit | 具有 Liquid Glass 的一流空間運算 |
| WebXR 客戶端 | TypeScript、React Three Fiber | 具有 React 元件模型的生產級 WebXR |
| 訊息代理 | NATS JetStream | 輕量、精確一次傳遞，比 Kafka 更簡單 |
| 協作 | Yjs (CRDT) + WebRTC | 無衝突的並發 3D 圖形編輯 |
| 主要資料庫 | PostgreSQL 16 | JSONB 用於靈活配置，行級安全用於租戶隔離 |

### 核心資料模型

14 個表涵蓋：
- **身分與存取：** users、workspaces、team_memberships、api_keys
- **工作流程：** workflows、workflow_versions、nodes、edges
- **執行：** executions、execution_steps、step_output_chunks
- **協作：** collaboration_sessions、session_participants
- **憑證：** provider_credentials（AES-256-GCM 加密）
- **計費：** subscriptions、usage_records
- **稽核：** audit_log（僅追加）

### 節點類型登錄

```
Built-in Node Types:
  ai_agent          -- Calls an AI provider with a prompt
  prompt_template   -- Renders a template with variables
  conditional       -- Routes based on expression
  transform         -- Sandboxed code snippet (JS/Python)
  input / output    -- Workflow entry/exit points
  human_review      -- Pauses for human approval
  loop              -- Repeats subgraph
  parallel_split    -- Fans out to branches
  parallel_join     -- Waits for branches
  webhook_trigger   -- External HTTP trigger
  delay             -- Timed pause
```

### WebSocket 通道

透過 WSS 的即時串流，具有：
- 每通道序列號用於排序
- 有重播請求的缺口偵測
- 落後 >1000 個事件時的快照恢復
- 低功耗裝置的客戶端節流

### 安全架構

| 層次 | 機制 |
|-------|-----------|
| 使用者驗證 | OAuth 2.0（GitHub、Google、Apple）+ 電子郵件/密碼 + 可選 TOTP MFA |
| API 金鑰 | SHA-256 雜湊，有作用域，可選過期 |
| 服務對服務 | 透過服務網格的 mTLS |
| WebSocket 驗證 | 30 秒過期的一次性票據 |
| 憑證儲存 | 信封加密（AES-256-GCM + AWS KMS） |
| 程式碼沙盒 | gVisor/Firecracker 微虛擬機（無網路，256MB RAM，30 秒 CPU） |
| 租戶隔離 | PostgreSQL 行級安全 + S3 IAM 策略 + NATS 主題作用域 |

### 擴展目標

| 指標 | 第 1 年 | 第 2 年 |
|--------|--------|--------|
| 並發 Agent 執行 | 5,000 | 50,000 |
| WebSocket 連線 | 10,000 | 100,000 |
| P95 API 延遲 | < 150 毫秒 | < 100 毫秒 |
| P95 WS 事件延遲 | < 80 毫秒 | < 50 毫秒 |

### MVP 階段

1. **第 1-6 週：** 2D 網頁編輯器，循序執行，OpenAI + Anthropic 適配器
2. **第 7-12 週：** WebXR 3D 模式，平行執行，手部追蹤，RBAC
3. **第 13-20 週：** 多使用者協作，visionOS 原生，計費
4. **第 21-30 週：** 企業 SSO，外掛程式 SDK，SOC 2，規模強化

---

## 4. 品牌策略

**Agent：** Brand Guardian

### 定位

**類別建立而非類別競爭。** Nexus Spatial 定義了一個新類別——**空間 AI 運營（SpatialAIOps）**——而不是在擁擠的 AI 可觀測性儀表板空間中爭奪位置。

**定位聲明：** 對於管理複雜 AI Agent 工作流程的技術團隊，Nexus Spatial 是沉浸式 3D 指揮中心，提供 Agent 協調的空間感知，與平面 2D 儀表板不同，因為空間運算將監控從閱讀儀表板轉變為棲居於你的基礎設施。

### 名稱驗證

「Nexus Spatial」**被驗證為強勁：**
- 「Nexus」連結到 NEXUS 協調框架（Network of EXperts, Unified in Strategy）
- 「Nexus」獨立地意味著「中央連接點」——非常適合指揮中心
- 「Spatial」是 Apple 和業界已正常化的行業標準描述詞
- 語音平衡：三個音節，然後兩個
- **需要行動：** 在尼斯分類第 9、42 和 38 類進行商標查核

### 品牌個性：指揮官

| 特質 | 表達 | 避免 |
|-------|------------|--------|
| **權威** | 清晰、直接、技術精確 | 炒作、誇大詞語、模糊的未來主義 |
| **沉著** | 乾淨的設計、有節制的節奏、留白 | 為緊迫感而緊迫，混亂 |
| **開創** | 安靜的驕傲，低調地提及新典範 | 「革命性」、「改變遊戲規則」 |
| **精確** | 確切規格、真實指標、誠實需求 | 模糊主張，行銷流行語 |
| **平易近人** | 自然的互動語言，空間隱喻 | 輕視，把持門戶 |

### 標語（按排名）

1. **「Mission Control for the Agent Era」**——推薦主要標語
2. 「See Your Agents in Space」
3. 「Orchestrate in Three Dimensions」
4. 「Where AI Operations Become Spatial」
5. 「Command Center. Reimagined in Space.」
6. 「The Dimension Your Dashboards Are Missing」
7. 「AI Agents Deserve More Than Flat Screens」

### 色彩系統

| 色彩 | 十六進位 | 用途 |
|-------|-----|-------|
| 深空靛藍 | `#1B1F3B` | 基礎深色畫布，背景 |
| Nexus 藍 | `#4A7BF7` | 標誌性品牌，主要動作 |
| 信號青色 | `#00D4FF` | 空間高光，資料連接 |
| 指令綠 | `#00E676` | 健康系統，成功 |
| 警示琥珀 | `#FFB300` | 警告，需要注意 |
| 嚴重紅 | `#FF3D71` | 錯誤，失敗 |

使用比例：深空靛藍 60%，Nexus 藍 25%，信號青色 10%，語意 5%。

### 字體

- **主要：** Inter（UI、正文、標籤）
- **等寬：** JetBrains Mono（程式碼、日誌、Agent 輸出）
- **展示：** Space Grotesk（僅行銷標題）

### 標誌概念

三個探索方向：

1. **空間 Nexus 標記**——匯聚的線條在發光的中心節點相會，帶有微妙的透視深度
2. **維度視窗**——風格化的視口，透視線創造了觀看 3D 空間的效果
3. **軌道陣列**——圍繞中心點的軌道環，暗示運動中的協調 Agents

### 品牌價值

- **空間真實性**——系統狀態的誠實呈現，無表面美化
- **運營重力**——為生產而生，不是演示
- **維度慷慨**——WebXR 確保空間價值對所有人都可及
- **複雜中的沉著**——系統越複雜，介面越平靜

### 設計 Token

```css
:root {
  --nxs-deep-space:       #1B1F3B;
  --nxs-blue:             #4A7BF7;
  --nxs-cyan:             #00D4FF;
  --nxs-green:            #00E676;
  --nxs-amber:            #FFB300;
  --nxs-red:              #FF3D71;
  --nxs-void:             #0A0E1A;
  --nxs-slate-900:        #141829;
  --nxs-slate-700:        #2A2F45;
  --nxs-slate-500:        #4A5068;
  --nxs-slate-300:        #8B92A8;
  --nxs-slate-100:        #C8CCE0;
  --nxs-cloud:            #E8EBF5;
  --nxs-white:            #F8F9FC;
  --nxs-font-primary:     'Inter', sans-serif;
  --nxs-font-mono:        'JetBrains Mono', monospace;
  --nxs-font-display:     'Space Grotesk', sans-serif;
}
```

---

## 5. 上市與成長

**Agent：** Growth Hacker

### 北極星指標

**每週活躍管線（WAP）**——在過去 7 天中至少有一次空間互動的唯一 Agent 管線。捕捉建立和投入，與價值相關，且不可被操弄。

### 定價

| 層級 | 年費 | 月費 | 目標 |
|------|--------|---------|--------|
| Explorer | 免費 | 免費 | 3 個管線，WebXR 預覽，社群 |
| Pro | 每使用者每月 29 美元 | 每使用者每月 39 美元 | 無限管線，visionOS，30 天歷史 |
| Team | 每使用者每月 59 美元 | 每使用者每月 79 美元 | 協作，RBAC，SSO，90 天歷史 |
| Enterprise | 自訂（約 150 美元以上） | 自訂 | 專用基礎設施，SLA，本地部署選項 |

策略：14 天逆向試用（Pro 功能，然後降級至免費）。目標免費轉付費轉換率 5-8%。

### 3 階段 GTM

**第一階段：創辦人主導銷售（第 1-3 個月）**
- 目標：擁有 Vision Pro 且使用 LangChain/CrewAI 的新創公司個人 AI 工程師
- 戰術：私訊 200 位高知名度 AI 工程師，每週公開建造貼文，30 秒示範片段
- 管道：X/Twitter、LinkedIn、AI 焦點 Discord 伺服器、Reddit

**第二階段：開發者社群（第 4-6 個月）**
- Product Hunt 上線（在此階段計時，非第一階段）
- Hacker News Show HN、Dev.to 文章、會議演講
- 熱門 AI 框架的整合公告

**第三階段：企業（第 7-12 個月）**
- Apple 企業推薦管線，LinkedIn ABM 活動
- 企業案例研究，分析師簡報（Gartner、Forrester）
- 第一位企業客戶主管招聘，SOC 2 合規

### 成長迴圈

1. **「震撼因素」示範迴圈**——空間示範天生具有可分享性。一鍵「分享空間預覽」生成 WebXR 連結或影片。目標 K = 0.3-0.5。
2. **範本市集**——強力使用者發布管線範本，可透過搜尋發現，推動新增註冊。
3. **協作席位擴展**——一位工程師採用，與隊友分享，團隊擴展到付費計畫（Slack/Figma 的劇本）。
4. **整合驅動的發現**——在 LangChain、n8n、OpenAI/Anthropic 夥伴目錄中的列表。

### 開放原始碼策略

**開放原始碼（Apache 2.0）：**
- `nexus-spatial-sdk` — 連接 Agent 框架的 TypeScript/Python SDK
- `nexus-webxr-components` — 用於 3D 管線的 React Three Fiber 元件庫
- `nexus-agent-schemas` — 在 3D 中表示 Agent 管線的標準化 Schema

**保持專有：** visionOS 原生應用、協作引擎、企業功能、託管基礎設施。

### 收入目標

| 指標 | 第 6 個月 | 第 12 個月 |
|--------|---------|----------|
| MRR | 8K-15K 美元 | 50K-80K 美元 |
| 免費帳戶 | 5,000 | 15,000 |
| 付費席位 | 300 | 1,200 |
| Discord 成員 | 2,000 | 5,000 |
| GitHub 星數（SDK） | 500 | 2,000 |

### 前 5 萬美元預算

| 類別 | 金額 | % |
|----------|--------|---|
| 內容製作 | 12,000 美元 | 24% |
| 開發者關係 | 10,000 美元 | 20% |
| 付費獲取測試 | 8,000 美元 | 16% |
| 社群與工具 | 5,000 美元 | 10% |
| Product Hunt 與上線 | 3,000 美元 | 6% |
| 開放原始碼維護 | 3,000 美元 | 6% |
| PR 與外部接觸 | 4,000 美元 | 8% |
| 合作夥伴關係 | 2,000 美元 | 4% |
| 儲備 | 3,000 美元 | 6% |

### 關鍵合作夥伴關係

- **第一層（關鍵）：** Anthropic、OpenAI——一流 API 整合，夥伴計畫列表
- **第二層（採用）：** LangChain、CrewAI、n8n——框架整合，社群相互傳播
- **第三層（平台）：** Apple——Vision Pro 開發者套件，App Store 特推，WWDC
- **第四層（生態系）：** GitHub、Hugging Face、Docker——開發者平台整合

### 來源

- [AI Orchestration Market Size - MarketsandMarkets](https://www.marketsandmarkets.com/Market-Reports/ai-orchestration-market-148121911.html)
- [Spatial Computing Market - Precedence Research](https://www.precedenceresearch.com/spatial-computing-market)
- [How to Price AI Products - Aakash Gupta](https://www.news.aakashg.com/p/how-to-price-ai-products)
- [Product Hunt Launch Guide 2026](https://calmops.com/indie-hackers/product-hunt-launch-guide/)

---

## 6. 客戶支援藍圖

**Agent：** Support Responder

### 支援層級結構

| 屬性 | Explorer（免費） | Builder（Pro） | Command（企業） |
|-----------|-----------------|---------------|---------------------|
| 首次回應 SLA | 盡力而為（48 小時） | 4 小時（工作時間） | 30 分鐘（P1），2 小時（P2） |
| 解決 SLA | 5 個工作天 | 24 小時（P1/P2），72 小時（P3） | 4 小時（P1），12 小時（P2） |
| 管道 | 社群、知識庫、AI 助理 | + 即時聊天、電子郵件、影片（每月 2 次） | + 專用 Slack、命名 CSE、24/7 |
| 範疇 | 一般問題、文件 | 技術疑難排解、整合 | 完整整合、自訂設計、合規 |

### 優先順序定義

- **P1 嚴重：** 協調中斷，資料遺失風險，安全漏洞
- **P2 高：** 主要功能降級，存在替代方案
- **P3 中：** 非阻塞性問題，輕微故障
- **P4 低：** 功能請求，外觀問題

### Nexus Guide：AI 驅動的產品內支援

突出的設計決策：支援 Agent 作為可見節點**存在於使用者的空間工作區內**。它擁有使用者版面、活躍 Agents 和最近錯誤的完整情境。

**能力：**
- 關於功能的自然語言問答
- 即時 Agent 診斷（「為什麼 Agent X 很慢？」）
- 配置建議（「你的拓撲作為網狀結構效能會更好」）
- 引導式空間疑難排解逐步說明
- 自動附加情境的工單建立

**自我修復：**

| 場景 | 偵測 | 自動解決 |
|----------|-----------|-----------------|
| Agent 無限迴圈 | CPU/Token 峰值 | 終止並以最後的良好配置重啟 |
| 渲染掉格 | FPS 低於閾值 | 降低視覺保真度，建議關閉面板 |
| 憑證過期 | API 401 回應 | 提示重新驗證，優雅暫停 Agents |
| 通訊逾時 | 延遲峰值 | 透過備用路徑重新路由訊息 |

### 新手引導流程

基於使用者分析的自適應引導：

| AI 經驗 | 空間體驗 | 路徑 |
|---------------|-------------------|------|
| 低 | 低 | 完整引導導覽（20 分鐘） |
| 高 | 低 | 空間焦點（12 分鐘） |
| 低 | 高 | Agent 焦點（12 分鐘） |
| 高 | 高 | 快速設置（5 分鐘） |

關鍵第一步：在任何產品互動之前進行 60 秒空間校準（手部追蹤、視線、舒適度檢查）。

**啟動里程碑**（使用者「完成引導」時）：
- 建立了至少一個自訂 Agent
- 在拓撲中連接了兩個以上 Agents
- 錨定了至少一個監控儀表板
- 第三次回訪

### 團隊建立

| 階段 | 人員數 | 角色 |
|-------|-----------|-------|
| 第 0-6 個月 | 4 | CX 主管，2 位支援工程師，技術撰稿人 |
| 第 6-12 個月 | 8 | + 2 位支援工程師，CSE，社群管理員，運營分析師 |
| 第 12-24 個月 | 16 | + 4 位工程師（24/7），空間專家，整合專家，知識庫管理員，工程主管 |

### 社群：Discord 優先

```
NEXUS SPATIAL DISCORD
  INFORMATION: #announcements, #changelog, #status
  SUPPORT: #help-getting-started, #help-agents, #help-spatial
  DISCUSSION: #general, #show-your-workspace, #feature-requests
  PLATFORMS: #visionos, #webxr, #api-and-sdk
  EVENTS: office-hours (weekly voice), community-demos (monthly)
  PRO MEMBERS: #pro-lounge, #beta-testing
  ENTERPRISE: per-customer private channels
```

**冠軍計畫（「Nexus Navigators」）：** 5-10 位初始強力使用者，附 Navigator 徽章、與產品團隊的直接 Slack、免費 Pro 層級、早期功能存取和年度峰會。

---

## 7. UX 研究與設計方向

**Agent：** UX Researcher

### 使用者人物誌

**Maya Chen — AI 平台工程師（32 歲，舊金山）**
- 管理 15-30 個活躍 Agent 工作流程，使用 n8n + LangSmith
- 花費 40% 的時間透過日誌檢查除錯 Agent 失敗
- 對空間運算持懷疑態度：「這真的更快，還是只是更酷？」
- 主要需求：將平均診斷時間從 45 分鐘縮短至 10 分鐘以下

**David Okoro — 技術產品經理（38 歲，倫敦）**
- 審查和批准 Agent 工作流程設計，向 C 字頭呈現
- 無法有效參與工作流程審查，因為工具需要程式碼級別的理解
- 主要需求：無需閱讀程式碼就能理解和溝通 Agent 架構

**Dr. Amara Osei — 研究科學家（45 歲，蘇黎世）**
- 設計具有 A/B 比較的多 Agent 研究工作流程
- 有 12 個相同管線的變體，沒有好的比較方式
- 主要需求：3D 空間中管線變體的並排比較

**Jordan Rivera — 創意技術者（27 歲，奧斯汀）**
- Vision Pro 日常使用者，建立 AI 驅動的藝術裝置
- 希望感覺像樂器而非儀表板的工具
- 主要需求：快速建立 Agent 工作流程，並立即獲得空間回饋

### 關鍵發現：除錯是殺手級使用案例

工作流程結構上的執行時間追蹤的空間疊加解決了一個真實、量化的痛點，而沒有任何 2D 工具能夠很好地處理。此工作流程應獲得最多的設計和工程投資。

### 關鍵設計洞察

空間為**結構性**任務（放置、連接、重新排列節點）增加價值，但為**參數性**任務（文字輸入、配置）造成摩擦。介面必須無縫地混合空間和 2D 模式——錨定在空間位置的 2D 面板。

### 7 項設計原則

1. **空間必須證明其價值**——如果 2D 更清晰，使用 2D。每次審查都應該問：「這會更好地用平面顯示嗎？」
2. **可瞥見，才能可檢查**——關鍵資訊在 2 秒內透過色彩、尺寸、動態、位置可感知
3. **免手是基線**——視線 + 語音涵蓋所有讀取/導航操作；手部增加精確度但非必要
4. **尊重認知重力**——延伸 2D 心理模型（從左到右的流程），不要替換它們；z 軸增加分層
5. **漸進式空間複雜度**——新使用者從接近 2D 開始；空間能力隨信心增長而顯現
6. **物理隱喻，數位能力**——節點被「拾起」（物理），但也被複製和版本控制（數位）
7. **安靜是功能**——健康系統感覺平靜；色彩和動態表示偏離正常的信號

### 導航典範：4 層語意縮放

| 層次 | 你看到什麼 |
|-------|-------------|
| 艦隊視圖 | 所有工作流程為抽象形狀，按狀態色彩編碼 |
| 工作流程視圖 | 帶有標籤和連接的節點圖 |
| 節點視圖 | 展開的配置、最近 I/O、狀態指標 |
| 追蹤視圖 | 帶有資料檢查的完整執行追蹤 |

### 競爭 UX 摘要

| 能力 | n8n | Flowise | LangSmith | Langflow | Nexus Spatial 目標 |
|-----------|-----|---------|-----------|----------|---------------------|
| 視覺工作流程建立 | A | B+ | N/A | A | A+（空間） |
| 除錯/追蹤 | C+ | C | A | B | A+（空間疊加） |
| 監控 | B | C | A | B | A（空間艦隊） |
| 協作 | D | D | C | D | A（空間共存） |
| 大型工作流程可擴展性 | C | C | B | C | A（3D 空間） |

### 無障礙需求

- 每個互動都可透過至少兩種模態實現
- 沒有任何資訊僅透過色彩傳達
- 高對比模式、減少動畫模式、深度平面化模式
- 空間元素描述的螢幕閱讀器相容性
- 每 20-30 分鐘的工作階段長度警告
- 所有核心任務可在坐著、單手、30 度動作範圍內完成

### 研究計畫（16 週）

| 階段 | 週次 | 研究 |
|-------|-------|---------|
| 基礎 | 1-4 | 心理模型訪談（15-20 位參與者），競爭任務分析 |
| 概念驗證 | 5-8 | Wizard-of-Oz 空間原型測試，3D 卡片排序用於 IA |
| 可用性測試 | 9-14 | 首次使用體驗（20 位使用者），4 週縱向日記研究，配對協作測試 |
| 無障礙審計 | 12-16 | 專家啟發式評估，與身障使用者測試 |

---

## 8. 專案執行計畫

**Agent：** Project Shepherd

### 時程：35 週（2026 年 3 月 9 日至 11 月 6 日）

| 階段 | 週次 | 時長 | 目標 |
|-------|-------|----------|------|
| 探索與研究 | W1-3 | 3 週 | 驗證可行性，定義範疇 |
| 基礎 | W4-9 | 6 週 | 核心基礎設施，兩個平台殼，設計系統 |
| MVP 建構 | W10-19 | 10 週 | 帶有協調的單使用者 Agent 指揮中心 |
| Beta | W20-27 | 8 週 | 協作、潤飾、強化，50-100 位 Beta 使用者 |
| 上線 | W28-31 | 4 週 | App Store + 網頁上線，行銷推動 |
| 擴展 | W32-35+ | 持續 | 外掛程式市集，進階功能，成長 |

### 關鍵里程碑：第 12 週（5 月 29 日）

**第一次端對端工作流程執行。** 使用者在 3D 中建立並執行一個 3 節點 Agent 工作流程。這是產品證明其核心價值主張的時刻。如果這個滑動，下游的一切都會跟著移動。

### 前 6 個衝刺（65 張工單）

**衝刺 1（3 月 9-20 日）：** visionOS SDK 審計，WebXR 相容性矩陣，協調引擎可行性，利害關係人訪談，兩個平台的一次性原型。

**衝刺 2（3 月 23 日 - 4 月 3 日）：** 架構決策記錄，MoSCoW MVP 範疇鎖定，PRD v1.0，空間 UI 模式研究，互動模型定義，設計系統啟動。

**衝刺 3（4 月 6-17 日）：** 單一儲存庫設置，驗證服務（OAuth2），資料庫 Schema，API Gateway，visionOS Xcode 專案初始化，WebXR 專案初始化，CI/CD 管線。

**衝刺 4（4 月 20 日 - 5 月 1 日）：** WebSocket 伺服器 + 客戶端 SDK，空間視窗管理，3D 元件庫，手部追蹤輸入層，團隊 CRUD，整合測試。

**衝刺 5（5 月 4-15 日）：** 協調引擎核心（Rust），Agent 狀態機，節點圖渲染器（兩個平台），外掛程式介面 v0，OpenAI 提供者外掛程式。

**衝刺 6（5 月 18-29 日）：** 工作流程持久化 + 版本控制，DAG 執行，即時執行視覺化，Anthropic 提供者外掛程式，眼球追蹤整合，空間音訊。

### 團隊分配

5 個小組跨階段運作：

| 小組 | 核心成員 | 活躍階段 |
|-------|-------------|---------------|
| 核心架構 | Backend Architect、XR Interface Architect、Senior Dev、visionOS Engineer | 探索至 MVP |
| 空間體驗 | XR Immersive Dev、XR Cockpit Specialist、Metal Engineer、UX Architect、UI Designer | 基礎至 Beta |
| 協調 | AI Engineer、Backend Architect、Senior Dev、API Tester | MVP 至 Beta |
| 平台交付 | Frontend Dev、Mobile App Builder、visionOS Engineer、DevOps | MVP 至上線 |
| 上線 | Growth Hacker、Content Creator、App Store Optimizer、Visual Storyteller、Brand Guardian | Beta 至擴展 |

### 前 5 大風險

| 風險 | 機率 | 影響 | 緩解 |
|------|------------|--------|------------|
| Apple 拒絕 visionOS 應用 | 中 | 嚴重 | 第 4 週接觸 Apple 開發者關係，第 20 週前進行預審 |
| WebXR 瀏覽器碎片化 | 高 | 高 | 第 1 週瀏覽器支援矩陣，自動跨瀏覽器測試 |
| 多使用者同步衝突 | 中 | 高 | 從一開始採用 CRDT 同步（Yjs），在基礎階段原型化 |
| 協調無法擴展 | 中 | 嚴重 | 從第一天就水平擴展，第 22 週進行 10 倍負載測試 |
| RealityKit 100 個以上節點的效能 | 中 | 高 | 早期分析，實作 LOD 剔除，實例化渲染 |

### 預算：121,500 - 155,500 美元（非人員）

| 類別 | 估計費用 |
|----------|---------------|
| 雲端基礎設施（35 週） | 35,000 - 45,000 美元 |
| 硬體（3 台 Vision Pro，2 台 Quest 3，Mac Studio） | 17,500 美元 |
| 授權和服務 | 15,000 - 20,000 美元 |
| 外部服務（法律、安全、PR） | 30,000 - 45,000 美元 |
| AI API 費用（開發/測試） | 8,000 美元 |
| 緊急備用（15%） | 16,000 - 20,000 美元 |

---

## 9. 空間介面架構

**Agent：** XR Interface Architect

### 指揮劇場

工作區圍繞使用者組織為曲線劇場：

```
                        OVERVIEW CANOPY
                     (pipeline topology)
                    ~~~~~~~~~~~~~~~~~~~~~~~~
                   /                        \
                  /     FOCUS ARC (120 deg)   \
                 /    primary node graph work   \
                /________________________________\
               |                                  |
    LEFT       |        USER POSITION             |       RIGHT
    UTILITY    |        (origin 0,0,0)            |       UTILITY
    RAIL       |                                  |       RAIL
               |__________________________________|
                \                                /
                 \      SHELF (below sightline) /
                  \   agent status, quick tools/
                   \_________________________ /
```

- **焦點弧**（120 度，1.2-2.0 米）：主要節點圖工作區
- **概覽頂篷**（上方，2.5-4.0 米）：縮小管線拓撲 + 健康熱力圖
- **實用軌道**（左右翼）：Agent 庫，監控，日誌
- **擱架**（視線以下，0.8-1.0 米）：執行/停止，撤銷/重做，快速工具

### 三層深度系統

| 層次 | 深度 | 內容 | 不透明度 |
|-------|-------|---------|---------|
| 前景 | 0.8 - 1.2 米 | 活躍面板、檢查器、模態 | 100% |
| 中景 | 1.2 - 2.5 米 | 節點圖、連接、工作區 | 100% |
| 背景 | 2.5 - 5.0 米 | 概覽地圖、環境狀態 | 40-70% |

### 3D 中的節點圖

**資料朝向使用者流動。** 節點沿 z 軸按執行順序排列：

```
USER (here)
  z=0.0m   [Output Nodes]     -- Results
  z=0.3m   [Transform Nodes]  -- Processors
  z=0.6m   [Agent Nodes]      -- LLM calls
  z=0.9m   [Retrieval Nodes]  -- RAG, APIs
  z=1.2m   [Input Nodes]      -- Triggers
```

平行分支水平展開（x 軸）。條件分支垂直展開（y 軸）。

**節點表示（3 個 LOD）：**
- **LOD-0**（靜止，>1.5 米）：12x8 厘米磨砂玻璃矩形，帶類型圖示、名稱、狀態光暈
- **LOD-1**（懸停，400 毫秒視線）：展開至 14x10 厘米，顯示端口、最後執行資訊
- **LOD-2**（選中）：滑入前景，展開至 30x40 厘米詳細面板，帶即時配置編輯

**連接為發光管：**
- 靜止時直徑 4 毫米，傳輸資料時 8 毫米
- 按資料類型色彩編碼（白色=文字，青色=結構化，洋紅色=圖像，琥珀色=音訊，綠色=工具呼叫）
- 動畫粒子顯示流動方向和速度
- 當同層之間平行運行 >3 個時自動捆綁

### 7 個 Agent 狀態

| 狀態 | 邊緣光暈 | 內部 | 聲音 | 粒子 |
|-------|-----------|----------|-------|-----------|
| 閒置 | 穩定綠色，低 | 靜態磨砂玻璃 | 無 | 無 |
| 排隊 | 脈動琥珀色，1Hz | 微弱旋轉 | 無 | 在輸入端緩慢漂移 |
| 執行中 | 穩定藍色，中 | 動畫閃光 | 柔和空間嗡嗡聲 | 連接上快速流動 |
| 串流 | 藍色 + 輸出串流 | 閃光 + 文字片段 | 嗡嗡聲 | 文字片段向前流動 |
| 完成 | 閃白色，然後綠色 | 靜態 | 完成音效 | 無 |
| 錯誤 | 脈動紅色，2Hz | 紅色色調 | 警報音（一次） | 無 |
| 暫停 | 穩定琥珀色 | 凍結畫面 + 暫停圖示 | 無 | 就地凍結 |

### 互動模型

| 動作 | visionOS | WebXR 控制器 | 語音 |
|--------|----------|-------------------|-------|
| 選擇節點 | 視線 + 捏合 | 指向射線 + 觸發 | 「選擇[名稱]」 |
| 移動節點 | 捏合 + 拖動 | 握持 + 移動 | -- |
| 連接端口 | 捏合端口 + 拖動 | 觸發端口 + 拖動 | 「連接[A]到[B]」 |
| 平移工作區 | 雙手拖動 | 拇指搖桿 | 「向左/右平移」 |
| 縮放 | 雙手展開/捏合 | 拇指搖桿推/拉 | 「放大/縮小」 |
| 檢查節點 | 捏合 + 拉向自身 | 雙觸發 | 「檢查[名稱]」 |
| 執行管線 | 點擊擱架按鈕 | 觸發按鈕 | 「執行管線」 |
| 撤銷 | 雙指雙擊 | B 鍵 | 「撤銷」 |

### 協作存在

每位協作者表示為：
- **頭部代理：** 半透明球體，帶個人資料圖片，隨頭部方向旋轉
- **手部代理：** 幽靈手部模型，顯示捏合/抓握狀態
- **視線錐：** 微妙的 10 度錐形，顯示他們在看哪裡
- **名稱標籤：** 廣告牌渲染，顯示當前動作（「正在編輯節點 X」）

**衝突解決：** 第一位編輯者獲得寫入鎖；第二位看到「由[名稱]鎖定」，可選擇請求存取或複製節點。

### 自適應版面

| 環境 | 節點比例 | 最大 LOD-2 節點 | 圖形 Z 展開 |
|-------------|-----------|-----------------|----------------|
| visionOS 視窗 | 4x3 厘米 | 5 | 每層 0.05 米 |
| visionOS 沉浸 | 12x8 厘米 | 15 | 每層 0.3 米 |
| WebXR 桌面 | 120x80 像素 | 8（疊加） | 透視投影 |
| WebXR 沉浸 | 12x8 厘米 | 12 | 每層 0.3 米 |

### 過渡編排

所有過渡服務於路徑引導。主要過渡最長 600 毫秒，次要 200 毫秒，選擇 0 毫秒。

| 過渡 | 時長 | 關鍵動態 |
|-----------|----------|------------|
| 概覽到焦點 | 600 毫秒 | 相機漂移到目標，其他區域淡出至 30% |
| 焦點到詳細 | 500 毫秒 | 節點向前滑動，展開，連接高亮 |
| 詳細到概覽 | 600 毫秒 | 面板收縮，節點後退，完整拓撲可見 |
| 區域切換 | 500 毫秒 | 當前側向滑出，新的滑入 |
| 視窗到沉浸 | 1000 毫秒 | 邊框溶解，節點展開到完整空間位置 |

### 舒適措施

- 沒有相機在沒有使用者動作的情況下啟動的移動
- 穩定地平線（水平面永不傾斜）
- 主要互動在 0.8-2.5 米，眼線 ±15 度以內
- 45 分鐘後的休息提示（環境照明變化，不是模態）
- 快速移動時的周邊暈影
- 所有常用控制在雙臂放下時可及（僅手腕/手指）

---

## 10. 跨 Agent 綜合

### 所有 8 個 Agent 的共識點

1. **2D 優先，空間其次。** 每個 Agent 都獨立得出這個結論。先建立一個出色的網頁儀表板，然後逐步添加空間能力。

2. **除錯是殺手級使用案例。** 產品研究員、UX 研究員和 XR 介面架構師都匯聚在這一點：工作流程結構上的執行時間追蹤的空間疊加是 3D 真正擊敗 2D 的地方。

3. **WebXR 優先於 visionOS 以獲得初始覆蓋率。** Vision Pro 約 100 萬台的安裝基礎無法支撐一個業務。瀏覽器中的 WebXR 是分發解鎖。

4. **「作戰室」協作場景。** 多個 Agent 強調協作事故響應作為最強的空間價值主張——團隊進入一個共享的 3D 空間，一起除錯失敗的管線。

5. **漸進揭露至關重要。** UX 研究、空間 UI 和支援都強調空間複雜度必須逐漸顯示，永遠不要傾倒在首次使用者身上。

6. **語音作為強力使用者加速器。** UX 研究員和 XR 介面架構師都識別了語音指令作為「空間運算的命令列」——對無障礙性和專家效率至關重要。

### 需要解決的關鍵張力

| 張力 | 立場 A | 立場 B | 需要解決 |
|---------|-----------|-----------|-------------------|
| **定價** | Growth Hacker：每使用者每月 29-59 美元 | 趨勢研究員：每使用者每月 99-249 美元 | Beta 中的 A/B 測試 |
| **visionOS 優先順序** | 架構：第三階段（第 13 週以後） | 空間 UI：完整規格就緒 | 先建構 WebXR，在驗證後推進 visionOS |
| **協調語言** | 架構：Rust | 專案計畫：未指定 | Rust 對於效能關鍵的 DAG 執行是正確的 |
| **MVP 範疇** | 架構：第一階段僅 2D | 品牌：以空間為首 | 2D 優先，但確保空間在每次示範中都有 |
| **社群平台** | 支援：Discord 優先 | 行銷：Discord + 開放原始碼 | 兩者都要——Discord 用於社群，GitHub 用於開發者互動 |

### 此練習展示了什麼

此探索文件由 8 個專業 Agents 平行運作產出，每個都為共同目標帶來深度領域專業知識。Agents 獨立得出一致的結論，同時呈現任何單一通才都難以產出的領域特定洞察：

- **產品趨勢研究員**找到了令人清醒的 Vision Pro 銷售資料，重新定義了整個策略
- **後端架構師**設計了一個以行銷焦點的團隊不會考慮的 Rust 協調引擎
- **品牌守護者**建立了一個類別（「SpatialAIOps」）而非在現有類別中競爭
- **UX 研究員**識別出空間運算為參數任務創造摩擦——一個反直覺的發現
- **XR 介面架構師**設計了映射到自然空間認知的「資料朝向你流動」拓撲
- **專案牧羊人**識別了可能破壞整個時程的三個關鍵瓶頸角色
- **成長駭客**設計了針對空間運算天生可分享性的病毒式迴圈
- **支援響應者**將產品本身的 AI 能力轉化為支援差異化因素

結果是一個全面的、跨職能的產品計畫，可以作為實際開發的基礎——在一個工作階段中由協同工作的 AI Agent 機構產出。
