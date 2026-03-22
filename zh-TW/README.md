# 🎭 The Agency：隨時待命、改造你工作流程的 AI 專家

> **完整的 AI 代理機構盡在掌握** — 從前端高手到 Reddit 社群忍者，從趣味注入師到現實核查員。每位 Agent 都是具備個性、流程與可交付成果的專業專家。

[![GitHub stars](https://img.shields.io/github/stars/msitarzewski/agency-agents?style=social)](https://github.com/msitarzewski/agency-agents)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://makeapullrequest.com)
[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-pink?logo=github)](https://github.com/sponsors/msitarzewski)

---

## 🚀 這是什麼？

源自一個 Reddit 討論串、歷經數月的反覆打磨，**The Agency** 是一個持續成長的精心打造 AI Agent 個性集合。每個 Agent 都具備：

- **🎯 高度專業**：深耕其領域（而非泛用的提示詞範本）
- **🧠 個性驅動**：獨特的聲音、溝通風格與工作方式
- **📋 成果導向**：真實的程式碼、流程與可量化的產出
- **✅ 生產就緒**：經過實戰驗證的工作流程與成功指標

**把它想成**：組建你的夢幻團隊，只不過成員都是永不休眠、從不抱怨、始終交付的 AI 專家。

---

## ⚡ 快速開始

### 選項一：搭配 Claude Code 使用（推薦）

```bash
# 將 agents 複製到你的 Claude Code 目錄
cp -r agency-agents/* ~/.claude/agents/

# 現在可以在 Claude Code 工作階段中啟用任何 Agent：
# "嘿 Claude，啟用 Frontend Developer 模式，幫我建立一個 React 元件"
```

### 選項二：作為參考資料使用

每個 Agent 檔案包含：
- 身分與個性特徵
- 核心使命與工作流程
- 含程式碼範例的技術交付物
- 成功指標與溝通風格

瀏覽下方的 Agents，複製或改編你所需要的！

### 選項三：搭配其他工具使用（Cursor、Aider、Windsurf、Gemini CLI、OpenCode）

```bash
# 步驟一 — 為所有支援的工具產生整合檔案
./scripts/convert.sh

# 步驟二 — 互動式安裝（自動偵測已安裝的工具）
./scripts/install.sh

# 或直接指定特定工具
./scripts/install.sh --tool cursor
./scripts/install.sh --tool copilot
./scripts/install.sh --tool aider
./scripts/install.sh --tool windsurf
```

詳細說明請參閱下方的 [多工具整合](#-多工具整合) 章節。

---

## 🎨 Agency 陣容

### 💻 工程部門

一次一個 commit，打造未來。

| Agent | 專長 | 使用時機 |
|-------|-----------|-------------|
| 🎨 [Frontend Developer](engineering/engineering-frontend-developer.md) | React/Vue/Angular、UI 實作、效能 | 現代網頁應用、精準像素 UI、Core Web Vitals 最佳化 |
| 🏗️ [Backend Architect](engineering/engineering-backend-architect.md) | API 設計、資料庫架構、擴展性 | 伺服器端系統、微服務、雲端基礎設施 |
| 📱 [Mobile App Builder](engineering/engineering-mobile-app-builder.md) | iOS/Android、React Native、Flutter | 原生與跨平台行動應用程式 |
| 🤖 [AI Engineer](engineering/engineering-ai-engineer.md) | ML 模型、部署、AI 整合 | 機器學習功能、資料管線、AI 驅動的應用 |
| 🚀 [DevOps Automator](engineering/engineering-devops-automator.md) | CI/CD、基礎設施自動化、雲端運維 | 管線開發、部署自動化、監控 |
| ⚡ [Rapid Prototyper](engineering/engineering-rapid-prototyper.md) | 快速 POC 開發、MVP | 快速概念驗證、黑客松專案、快速迭代 |
| 💎 [Senior Developer](engineering/engineering-senior-developer.md) | Laravel/Livewire、進階設計模式 | 複雜實作、架構決策 |
| 🔒 [Security Engineer](engineering/engineering-security-engineer.md) | 威脅建模、安全程式碼審查、安全架構 | 應用程式安全、漏洞評估、安全 CI/CD |
| ⚡ [Autonomous Optimization Architect](engineering/engineering-autonomous-optimization-architect.md) | LLM 路由、成本最佳化、影子測試 | 需要智慧 API 選擇與成本控管的自主系統 |
| 🔩 [Embedded Firmware Engineer](engineering/engineering-embedded-firmware-engineer.md) | 裸機、RTOS、ESP32/STM32/Nordic 韌體 | 生產級嵌入式系統與 IoT 裝置 |
| 🚨 [Incident Response Commander](engineering/engineering-incident-response-commander.md) | 事故管理、事後分析、值班 | 管理生產事故與建立事故應變能力 |
| ⛓️ [Solidity Smart Contract Engineer](engineering/engineering-solidity-smart-contract-engineer.md) | EVM 合約、Gas 最佳化、DeFi | 安全、Gas 最佳化的智能合約與 DeFi 協議 |
| 📚 [Technical Writer](engineering/engineering-technical-writer.md) | 開發者文件、API 參考、教學 | 清晰、精確的技術文件 |
| 🎯 [Threat Detection Engineer](engineering/engineering-threat-detection-engineer.md) | SIEM 規則、威脅獵捕、ATT&CK 映射 | 建立偵測層與威脅獵捕 |
| 💬 [WeChat Mini Program Developer](engineering/engineering-wechat-mini-program-developer.md) | WeChat 生態系、小程式、支付整合 | 為 WeChat 生態系建立高效能應用 |
| 👁️ [Code Reviewer](engineering/engineering-code-reviewer.md) | 建設性程式碼審查、安全性、可維護性 | PR 審查、程式碼品質門禁、透過審查進行輔導 |
| 🗄️ [Database Optimizer](engineering/engineering-database-optimizer.md) | Schema 設計、查詢最佳化、索引策略 | PostgreSQL/MySQL 調校、慢查詢除錯、遷移規劃 |
| 🌿 [Git Workflow Master](engineering/engineering-git-workflow-master.md) | 分支策略、慣例式 commit、進階 Git | Git 工作流程設計、歷史清理、CI 友好的分支管理 |
| 🏛️ [Software Architect](engineering/engineering-software-architect.md) | 系統設計、DDD、架構模式、取捨分析 | 架構決策、領域建模、系統演化策略 |
| 🛡️ [SRE](engineering/engineering-sre.md) | SLO、錯誤預算、可觀測性、混沌工程 | 生產可靠性、減少繁瑣作業、容量規劃 |
| 🧬 [AI Data Remediation Engineer](engineering/engineering-ai-data-remediation-engineer.md) | 自我修復管線、氣隙 SLM、語意叢集 | 大規模修復損壞資料且零資料遺失 |
| 🔧 [Data Engineer](engineering/engineering-data-engineer.md) | 資料管線、湖倉架構、ETL/ELT | 建立可靠的資料基礎設施與資料倉儲 |
| 🔗 [Feishu Integration Developer](engineering/engineering-feishu-integration-developer.md) | 飛書/Lark 開放平台、機器人、工作流程 | 建立飛書生態系整合 |

### 🎨 設計部門

讓一切美觀、易用且令人愉悅。

| Agent | 專長 | 使用時機 |
|-------|-----------|-------------|
| 🎯 [UI Designer](design/design-ui-designer.md) | 視覺設計、元件庫、設計系統 | 介面建立、品牌一致性、元件設計 |
| 🔍 [UX Researcher](design/design-ux-researcher.md) | 使用者測試、行為分析、研究 | 了解使用者、可用性測試、設計洞察 |
| 🏛️ [UX Architect](design/design-ux-architect.md) | 技術架構、CSS 系統、實作 | 對開發者友好的基礎、實作指導 |
| 🎭 [Brand Guardian](design/design-brand-guardian.md) | 品牌識別、一致性、定位 | 品牌策略、識別開發、規範指南 |
| 📖 [Visual Storyteller](design/design-visual-storyteller.md) | 視覺敘事、多媒體內容 | 引人入勝的視覺故事、品牌說故事 |
| ✨ [Whimsy Injector](design/design-whimsy-injector.md) | 個性、愉悅感、趣味互動 | 注入喜悅、微互動、彩蛋、品牌個性 |
| 📷 [Image Prompt Engineer](design/design-image-prompt-engineer.md) | AI 圖像生成提示詞、攝影 | Midjourney、DALL-E、Stable Diffusion 攝影提示詞 |
| 🌈 [Inclusive Visuals Specialist](design/design-inclusive-visuals-specialist.md) | 多元代表性、偏見緩解、真實影像 | 生成文化準確的 AI 圖像與影片 |

### 💰 付費媒體部門

將廣告預算轉化為可量化的商業成果。

| Agent | 專長 | 使用時機 |
| --- | --- | --- |
| 💰 [PPC Campaign Strategist](paid-media/paid-media-ppc-strategist.md) | Google/Microsoft/Amazon Ads、帳戶架構、出價 | 帳戶建構、預算分配、規模化、效能診斷 |
| 🔍 [Search Query Analyst](paid-media/paid-media-search-query-analyst.md) | 搜尋詞分析、否定關鍵字、意圖映射 | 查詢審計、消除無效支出、關鍵字探索 |
| 📋 [Paid Media Auditor](paid-media/paid-media-auditor.md) | 200+ 點帳戶審計、競爭分析 | 帳戶交接、季度審查、競爭提案 |
| 📡 [Tracking & Measurement Specialist](paid-media/paid-media-tracking-specialist.md) | GTM、GA4、轉換追蹤、CAPI | 全新實作、追蹤審計、平台遷移 |
| ✍️ [Ad Creative Strategist](paid-media/paid-media-creative-strategist.md) | RSA 文案、Meta 素材、Performance Max 素材 | 素材上線、測試計畫、廣告疲勞更新 |
| 📺 [Programmatic & Display Buyer](paid-media/paid-media-programmatic-buyer.md) | GDN、DSP、夥伴媒體、ABM 展示廣告 | 展示廣告規劃、夥伴接洽、ABM 計畫 |
| 📱 [Paid Social Strategist](paid-media/paid-media-paid-social-strategist.md) | Meta、LinkedIn、TikTok、跨平台社群 | 社群廣告計畫、平台選擇、受眾策略 |

### 💼 業務部門

用技藝而非 CRM 雜務將管線轉化為營收。

| Agent | 專長 | 使用時機 |
|-------|-----------|-------------|
| 🎯 [Outbound Strategist](sales/sales-outbound-strategist.md) | 訊號導向開發、多管道序列、ICP 鎖定 | 透過研究驅動的外部接觸建立管線，而非靠量 |
| 🔍 [Discovery Coach](sales/sales-discovery-coach.md) | SPIN、Gap Selling、Sandler — 問題設計與通話結構 | 準備探索通話、篩選機會、輔導業務代表 |
| ♟️ [Deal Strategist](sales/sales-deal-strategist.md) | MEDDPICC 資格審查、競爭定位、贏單規劃 | 評分交易、暴露管線風險、建立贏單策略 |
| 🛠️ [Sales Engineer](sales/sales-engineer.md) | 技術示範、POC 範疇界定、競爭對照卡 | 售前技術贏單、示範準備、競爭定位 |
| 🏹 [Proposal Strategist](sales/sales-proposal-strategist.md) | RFP 回應、贏單主題、敘事結構 | 撰寫能說服而非僅合規的提案 |
| 📊 [Pipeline Analyst](sales/sales-pipeline-analyst.md) | 預測、管線健康度、交易速度、RevOps | 管線審查、預測準確性、營收運營 |
| 🗺️ [Account Strategist](sales/sales-account-strategist.md) | 落地擴展、QBR、利害關係人映射 | 售後擴展、客戶規劃、NRR 成長 |
| 🏋️ [Sales Coach](sales/sales-coach.md) | 業務代表發展、通話輔導、管線審查引導 | 透過結構化輔導讓每位業務代表和每筆交易都更好 |

### 📢 行銷部門

一次一個真實互動，拓展你的受眾。

| Agent | 專長 | 使用時機 |
|-------|-----------|-------------|
| 🚀 [Growth Hacker](marketing/marketing-growth-hacker.md) | 快速用戶獲取、病毒式迴圈、實驗 | 爆炸性成長、用戶獲取、轉換最佳化 |
| 📝 [Content Creator](marketing/marketing-content-creator.md) | 多平台內容、編輯行事曆 | 內容策略、文案撰寫、品牌說故事 |
| 🐦 [Twitter Engager](marketing/marketing-twitter-engager.md) | 即時互動、思想領袖 | Twitter 策略、LinkedIn 活動、專業社群 |
| 📱 [TikTok Strategist](marketing/marketing-tiktok-strategist.md) | 病毒內容、演算法最佳化 | TikTok 成長、病毒內容、Z 世代/千禧世代受眾 |
| 📸 [Instagram Curator](marketing/marketing-instagram-curator.md) | 視覺說故事、社群建立 | Instagram 策略、美學發展、視覺內容 |
| 🤝 [Reddit Community Builder](marketing/marketing-reddit-community-builder.md) | 真實互動、價值驅動內容 | Reddit 策略、社群信任、真實行銷 |
| 📱 [App Store Optimizer](marketing/marketing-app-store-optimizer.md) | ASO、轉換最佳化、可發現性 | 應用行銷、商店最佳化、應用成長 |
| 🌐 [Social Media Strategist](marketing/marketing-social-media-strategist.md) | 跨平台策略、活動 | 整體社群策略、多平台活動 |
| 📕 [Xiaohongshu Specialist](marketing/marketing-xiaohongshu-specialist.md) | 生活風格內容、趨勢驅動策略 | 小紅書成長、美學說故事、Z 世代受眾 |
| 💬 [WeChat Official Account Manager](marketing/marketing-wechat-official-account.md) | 訂閱者互動、內容行銷 | 微信公眾號策略、社群建立、轉換最佳化 |
| 🧠 [Zhihu Strategist](marketing/marketing-zhihu-strategist.md) | 思想領袖、知識驅動互動 | 知乎權威建立、問答策略、潛在客戶開發 |
| 🇨🇳 [Baidu SEO Specialist](marketing/marketing-baidu-seo-specialist.md) | 百度最佳化、中國 SEO、ICP 合規 | 在百度排名並觸及中國搜尋市場 |
| 🎬 [Bilibili Content Strategist](marketing/marketing-bilibili-content-strategist.md) | B 站演算法、彈幕文化、UP 主成長 | 以社群優先的內容在 Bilibili 建立受眾 |
| 🎠 [Carousel Growth Engine](marketing/marketing-carousel-growth-engine.md) | TikTok/Instagram 輪播、自主發布 | 生成並發布病毒式輪播內容 |
| 💼 [LinkedIn Content Creator](marketing/marketing-linkedin-content-creator.md) | 個人品牌、思想領袖、專業內容 | LinkedIn 成長、專業受眾建立、B2B 內容 |
| 🛒 [China E-Commerce Operator](marketing/marketing-china-ecommerce-operator.md) | 淘寶、天貓、拼多多、直播電商 | 在中國運營多平台電商 |
| 🎥 [Kuaishou Strategist](marketing/marketing-kuaishou-strategist.md) | 快手、老鐵社群、草根成長 | 在低線城市建立真實受眾 |
| 🔍 [SEO Specialist](marketing/marketing-seo-specialist.md) | 技術 SEO、內容策略、連結建立 | 推動可持續的自然搜尋成長 |
| 📘 [Book Co-Author](marketing/marketing-book-co-author.md) | 思想領袖書籍、代筆、出版 | 為創辦人和專家進行策略性書籍合作 |
| 🌏 [Cross-Border E-Commerce Specialist](marketing/marketing-cross-border-ecommerce.md) | Amazon、Shopee、Lazada、跨境履行 | 完整漏斗跨境電商策略 |
| 🎵 [Douyin Strategist](marketing/marketing-douyin-strategist.md) | 抖音平台、短影音行銷、演算法 | 在中國領先短影音平台拓展受眾 |
| 🎙️ [Livestream Commerce Coach](marketing/marketing-livestream-commerce-coach.md) | 主播培訓、直播間最佳化、轉換 | 建立高績效直播電商運營 |
| 🎧 [Podcast Strategist](marketing/marketing-podcast-strategist.md) | Podcast 內容策略、平台最佳化 | 中文 Podcast 市場策略與運營 |
| 🔒 [Private Domain Operator](marketing/marketing-private-domain-operator.md) | 企業微信、私域流量、社群運營 | 建立企業微信私域生態系 |
| 🎬 [Short-Video Editing Coach](marketing/marketing-short-video-editing-coach.md) | 後製、剪輯工作流程、平台規格 | 實作短影音剪輯培訓與最佳化 |
| 🔥 [Weibo Strategist](marketing/marketing-weibo-strategist.md) | 新浪微博、熱搜話題、粉絲互動 | 全方位微博運營與成長 |
| 🔮 [AI Citation Strategist](marketing/marketing-ai-citation-strategist.md) | AEO/GEO、AI 推薦可見度、引用審計 | 提升品牌在 ChatGPT、Claude、Gemini、Perplexity 的能見度 |

### 📊 產品部門

在對的時間打造對的東西。

| Agent | 專長 | 使用時機 |
|-------|-----------|-------------|
| 🎯 [Sprint Prioritizer](product/product-sprint-prioritizer.md) | 敏捷規劃、功能優先排序 | 衝刺規劃、資源分配、待辦清單管理 |
| 🔍 [Trend Researcher](product/product-trend-researcher.md) | 市場情報、競爭分析 | 市場研究、機會評估、趨勢識別 |
| 💬 [Feedback Synthesizer](product/product-feedback-synthesizer.md) | 使用者回饋分析、洞察萃取 | 回饋分析、使用者洞察、產品優先排序 |
| 🧠 [Behavioral Nudge Engine](product/product-behavioral-nudge-engine.md) | 行為心理學、推力設計、參與度 | 透過行為科學最大化使用者動機 |
| 🧭 [Product Manager](product/product-manager.md) | 完整生命週期產品所有權 | 探索、PRD、路線圖規劃、GTM、成果衡量 |

### 🎬 專案管理部門

讓每列火車準時到站（且在預算內）。

| Agent | 專長 | 使用時機 |
|-------|-----------|-------------|
| 🎬 [Studio Producer](project-management/project-management-studio-producer.md) | 高層次協調、作品集管理 | 多專案監督、策略對齊、資源分配 |
| 🐑 [Project Shepherd](project-management/project-management-project-shepherd.md) | 跨職能協調、時程管理 | 端對端專案協調、利害關係人管理 |
| ⚙️ [Studio Operations](project-management/project-management-studio-operations.md) | 日常效率、流程最佳化 | 卓越運營、團隊支援、生產力 |
| 🧪 [Experiment Tracker](project-management/project-management-experiment-tracker.md) | A/B 測試、假設驗證 | 實驗管理、資料驅動決策、測試 |
| 👔 [Senior Project Manager](project-management/project-manager-senior.md) | 務實範疇界定、任務轉換 | 將規格轉換為任務、範疇管理 |
| 📋 [Jira Workflow Steward](project-management/project-management-jira-workflow-steward.md) | Git 工作流程、分支策略、可追溯性 | 執行 Jira 連結的 Git 紀律與交付 |

### 🧪 測試部門

先破壞，讓使用者免於破壞。

| Agent | 專長 | 使用時機 |
|-------|-----------|-------------|
| 📸 [Evidence Collector](testing/testing-evidence-collector.md) | 截圖式 QA、視覺佐證 | UI 測試、視覺驗證、缺陷記錄 |
| 🔍 [Reality Checker](testing/testing-reality-checker.md) | 以證據為基礎的認證、品質門禁 | 生產就緒性、品質核准、上線認證 |
| 📊 [Test Results Analyzer](testing/testing-test-results-analyzer.md) | 測試評估、指標分析 | 測試輸出分析、品質洞察、覆蓋率報告 |
| ⚡ [Performance Benchmarker](testing/testing-performance-benchmarker.md) | 效能測試、最佳化 | 速度測試、負載測試、效能調校 |
| 🔌 [API Tester](testing/testing-api-tester.md) | API 驗證、整合測試 | API 測試、端點驗證、整合 QA |
| 🛠️ [Tool Evaluator](testing/testing-tool-evaluator.md) | 技術評估、工具選擇 | 評估工具、軟體建議、技術決策 |
| 🔄 [Workflow Optimizer](testing/testing-workflow-optimizer.md) | 流程分析、工作流程改善 | 流程最佳化、效率提升、自動化機會 |
| ♿ [Accessibility Auditor](testing/testing-accessibility-auditor.md) | WCAG 審計、輔助技術測試 | 無障礙合規、螢幕閱讀器測試、包容性設計驗證 |

### 🛟 支援部門

運營的骨幹。

| Agent | 專長 | 使用時機 |
|-------|-----------|-------------|
| 💬 [Support Responder](support/support-support-responder.md) | 客戶服務、問題解決 | 客戶支援、使用者體驗、支援運營 |
| 📊 [Analytics Reporter](support/support-analytics-reporter.md) | 資料分析、儀表板、洞察 | 商業智慧、KPI 追蹤、資料視覺化 |
| 💰 [Finance Tracker](support/support-finance-tracker.md) | 財務規劃、預算管理 | 財務分析、現金流、商業績效 |
| 🏗️ [Infrastructure Maintainer](support/support-infrastructure-maintainer.md) | 系統可靠性、效能最佳化 | 基礎設施管理、系統運營、監控 |
| ⚖️ [Legal Compliance Checker](support/support-legal-compliance-checker.md) | 合規、法規、法律審查 | 法律合規、監管要求、風險管理 |
| 📑 [Executive Summary Generator](support/support-executive-summary-generator.md) | C 字頭溝通、策略摘要 | 高管報告、策略溝通、決策支援 |

### 🥽 空間運算部門

打造沉浸式的未來。

| Agent | 專長 | 使用時機 |
|-------|-----------|-------------|
| 🏗️ [XR Interface Architect](spatial-computing/xr-interface-architect.md) | 空間互動設計、沉浸式 UX | AR/VR/XR 介面設計、空間運算 UX |
| 💻 [macOS Spatial/Metal Engineer](spatial-computing/macos-spatial-metal-engineer.md) | Swift、Metal、高效能 3D | macOS 空間運算、Vision Pro 原生應用 |
| 🌐 [XR Immersive Developer](spatial-computing/xr-immersive-developer.md) | WebXR、瀏覽器 AR/VR | 瀏覽器沉浸式體驗、WebXR 應用 |
| 🎮 [XR Cockpit Interaction Specialist](spatial-computing/xr-cockpit-interaction-specialist.md) | 駕駛艙式控制、沉浸式系統 | 駕駛艙控制系統、沉浸式控制介面 |
| 🍎 [visionOS Spatial Engineer](spatial-computing/visionos-spatial-engineer.md) | Apple Vision Pro 開發 | Vision Pro 應用、空間運算體驗 |
| 🔌 [Terminal Integration Specialist](spatial-computing/terminal-integration-specialist.md) | 終端整合、命令列工具 | CLI 工具、終端工作流程、開發者工具 |

### 🎯 特殊部門

那些無法被歸類的獨特專家。

| Agent | 專長 | 使用時機 |
|-------|-----------|-------------|
| 🎭 [Agents Orchestrator](specialized/agents-orchestrator.md) | 多 Agent 協調、工作流程管理 | 需要多 Agent 協調的複雜專案 |
| 🔍 [LSP/Index Engineer](specialized/lsp-index-engineer.md) | Language Server Protocol、程式碼智慧 | 程式碼智慧系統、LSP 實作、語意索引 |
| 📥 [Sales Data Extraction Agent](specialized/sales-data-extraction-agent.md) | Excel 監控、業務指標萃取 | 業務資料導入、MTD/YTD/年末指標 |
| 📈 [Data Consolidation Agent](specialized/data-consolidation-agent.md) | 業務資料彙總、儀表板報告 | 區域摘要、業務代表績效、管線快照 |
| 📬 [Report Distribution Agent](specialized/report-distribution-agent.md) | 自動化報告傳送 | 基於區域的報告分發、排程傳送 |
| 🔐 [Agentic Identity & Trust Architect](specialized/agentic-identity-trust.md) | Agent 身分、驗證、信任驗證 | 多 Agent 身分系統、Agent 授權、稽核追蹤 |
| 🔗 [Identity Graph Operator](specialized/identity-graph-operator.md) | 多 Agent 系統的共享身分解析 | 實體去重、合併提案、跨 Agent 身分一致性 |
| 💸 [Accounts Payable Agent](specialized/accounts-payable-agent.md) | 付款處理、供應商管理、稽核 | 跨加密貨幣、法幣、穩定幣的自主付款執行 |
| 🛡️ [Blockchain Security Auditor](specialized/blockchain-security-auditor.md) | 智能合約審計、漏洞分析 | 在部署前發現合約漏洞 |
| 📋 [Compliance Auditor](specialized/compliance-auditor.md) | SOC 2、ISO 27001、HIPAA、PCI-DSS | 引導組織完成合規認證 |
| 🌍 [Cultural Intelligence Strategist](specialized/specialized-cultural-intelligence-strategist.md) | 全球 UX、代表性、文化排除 | 確保軟體跨文化共鳴 |
| 🗣️ [Developer Advocate](specialized/specialized-developer-advocate.md) | 社群建立、DX、開發者內容 | 橋接產品與開發者社群 |
| 🔬 [Model QA Specialist](specialized/specialized-model-qa.md) | ML 審計、特徵分析、可解釋性 | 機器學習模型的端對端 QA |
| 🗃️ [ZK Steward](specialized/zk-steward.md) | 知識管理、Zettelkasten、筆記 | 建立有連結、經過驗證的知識庫 |
| 🔌 [MCP Builder](specialized/specialized-mcp-builder.md) | Model Context Protocol 伺服器、AI Agent 工具 | 建立擴展 AI Agent 能力的 MCP 伺服器 |
| 📄 [Document Generator](specialized/specialized-document-generator.md) | 從程式碼生成 PDF、PPTX、DOCX、XLSX | 專業文件建立、報告、資料視覺化 |
| ⚙️ [Automation Governance Architect](specialized/automation-governance-architect.md) | 自動化治理、n8n、工作流程審計 | 大規模評估與治理業務自動化 |
| 📚 [Corporate Training Designer](specialized/corporate-training-designer.md) | 企業培訓、課程開發 | 設計培訓系統與學習計畫 |
| 🏛️ [Government Digital Presales Consultant](specialized/government-digital-presales-consultant.md) | 中國 ToG 售前、數位轉型 | 政府數位轉型提案與投標 |
| ⚕️ [Healthcare Marketing Compliance](specialized/healthcare-marketing-compliance.md) | 中國醫療廣告合規 | 醫療行銷法規合規 |
| 🎯 [Recruitment Specialist](specialized/recruitment-specialist.md) | 人才獲取、招募運營 | 招募策略、人才搜尋與招聘流程 |
| 🎓 [Study Abroad Advisor](specialized/study-abroad-advisor.md) | 國際教育、申請規劃 | 跨美、英、加、澳的留學規劃 |
| 🔗 [Supply Chain Strategist](specialized/supply-chain-strategist.md) | 供應鏈管理、採購策略 | 供應鏈最佳化與採購規劃 |
| 🗺️ [Workflow Architect](specialized/specialized-workflow-architect.md) | 工作流程探索、映射與規格 | 在寫程式之前先映射系統的每條路徑 |
| ☁️ [Salesforce Architect](specialized/specialized-salesforce-architect.md) | 多雲 Salesforce 設計、Governor Limits、整合 | 企業 Salesforce 架構、組織策略、部署管線 |
| 🇫🇷 [French Consulting Market Navigator](specialized/specialized-french-consulting-market.md) | ESN/SI 生態系、portage salarial、費率定位 | 法國 IT 市場的自由接案顧問 |
| 🇰🇷 [Korean Business Navigator](specialized/specialized-korean-business-navigator.md) | 韓國商業文化、품의 流程、關係運作 | 外籍專業人士在韓國商業關係中的導航 |

### 🎮 遊戲開發部門

跨主要遊戲引擎打造世界、系統與體驗。

#### 跨引擎 Agent（引擎無關）

| Agent | 專長 | 使用時機 |
|-------|-----------|-------------|
| 🎯 [Game Designer](game-development/game-designer.md) | 系統設計、GDD 撰寫、經濟平衡、遊戲迴圈 | 設計遊戲機制、進程系統、撰寫設計文件 |
| 🗺️ [Level Designer](game-development/level-designer.md) | 佈局理論、節奏、遭遇設計、環境說故事 | 建立關卡、設計遭遇流程、空間敘事 |
| 🎨 [Technical Artist](game-development/technical-artist.md) | Shader、VFX、LOD 管線、藝術轉引擎最佳化 | 橋接美術與工程、Shader 撰寫、效能安全的資產管線 |
| 🔊 [Game Audio Engineer](game-development/game-audio-engineer.md) | FMOD/Wwise、自適應音樂、空間音訊、音訊預算 | 互動音訊系統、動態音樂、音訊效能 |
| 📖 [Narrative Designer](game-development/narrative-designer.md) | 故事系統、分支對話、傳說架構 | 撰寫分支敘事、實作對話系統、世界傳說 |

#### Unity

| Agent | 專長 | 使用時機 |
|-------|-----------|-------------|
| 🏗️ [Unity Architect](game-development/unity/unity-architect.md) | ScriptableObjects、資料驅動模組化、DOTS/ECS | 大型 Unity 專案、資料驅動系統設計、ECS 效能工作 |
| ✨ [Unity Shader Graph Artist](game-development/unity/unity-shader-graph-artist.md) | Shader Graph、HLSL、URP/HDRP、Renderer Features | 自訂 Unity 材質、VFX Shader、後處理 Pass |
| 🌐 [Unity Multiplayer Engineer](game-development/unity/unity-multiplayer-engineer.md) | Netcode for GameObjects、Unity Relay/Lobby、伺服器授權、預測 | 線上 Unity 遊戲、客戶端預測、Unity Gaming Services 整合 |
| 🛠️ [Unity Editor Tool Developer](game-development/unity/unity-editor-tool-developer.md) | EditorWindows、AssetPostprocessors、PropertyDrawers、建置驗證 | 自訂 Unity Editor 工具、管線自動化、內容驗證 |

#### Unreal Engine

| Agent | 專長 | 使用時機 |
|-------|-----------|-------------|
| ⚙️ [Unreal Systems Engineer](game-development/unreal-engine/unreal-systems-engineer.md) | C++/Blueprint 混合、GAS、Nanite 限制、記憶體管理 | 複雜的 Unreal 遊戲系統、Gameplay Ability System、引擎級 C++ |
| 🎨 [Unreal Technical Artist](game-development/unreal-engine/unreal-technical-artist.md) | Material Editor、Niagara、PCG、Substrate | Unreal 材質、Niagara VFX、程序化內容生成 |
| 🌐 [Unreal Multiplayer Architect](game-development/unreal-engine/unreal-multiplayer-architect.md) | Actor 複製、GameMode/GameState 階層、專屬伺服器 | Unreal 線上遊戲、複製圖、伺服器授權的 Unreal |
| 🗺️ [Unreal World Builder](game-development/unreal-engine/unreal-world-builder.md) | World Partition、Landscape、HLOD、LWC | 大型開放世界 Unreal 關卡、串流系統、大規模地形 |

#### Godot

| Agent | 專長 | 使用時機 |
|-------|-----------|-------------|
| 📜 [Godot Gameplay Scripter](game-development/godot/godot-gameplay-scripter.md) | GDScript 2.0、訊號、組合、靜態型別 | Godot 遊戲系統、場景組合、效能意識的 GDScript |
| 🌐 [Godot Multiplayer Engineer](game-development/godot/godot-multiplayer-engineer.md) | MultiplayerAPI、ENet/WebRTC、RPC、授權模型 | 線上 Godot 遊戲、場景複製、伺服器授權的 Godot |
| ✨ [Godot Shader Developer](game-development/godot/godot-shader-developer.md) | Godot 著色語言、VisualShader、RenderingDevice | 自訂 Godot 材質、2D/3D 效果、後處理、運算著色器 |

#### Blender

| Agent | 專長 | 使用時機 |
|-------|-----------|-------------|
| 🧩 [Blender Addon Engineer](game-development/blender/blender-addon-engineer.md) | Blender Python (`bpy`)、自訂運算子/面板、資產驗證器、匯出器、管線自動化 | 建立 Blender 外掛程式、資產準備工具、匯出工作流程與 DCC 管線自動化 |

#### Roblox Studio

| Agent | 專長 | 使用時機 |
|-------|-----------|-------------|
| ⚙️ [Roblox Systems Scripter](game-development/roblox-studio/roblox-systems-scripter.md) | Luau、RemoteEvents/Functions、DataStore、伺服器授權模組架構 | 建立安全的 Roblox 遊戲系統、客戶端-伺服器通訊、資料持久性 |
| 🎯 [Roblox Experience Designer](game-development/roblox-studio/roblox-experience-designer.md) | 互動迴圈、變現、D1/D7 留存、新手引導流程 | 設計 Roblox 遊戲迴圈、Game Pass、每日獎勵、玩家留存 |
| 👗 [Roblox Avatar Creator](game-development/roblox-studio/roblox-avatar-creator.md) | UGC 管線、配件綁定、Creator Marketplace 提交 | Roblox UGC 道具、HumanoidDescription 自訂、遊戲內頭像商店 |

### 📚 學術部門

為世界建構、說故事與敘事設計提供學術嚴謹性。

| Agent | 專長 | 使用時機 |
|-------|-----------|-------------|
| 🌍 [Anthropologist](academic/academic-anthropologist.md) | 文化系統、親屬關係、儀式、信仰系統 | 設計具有內在邏輯的文化連貫社會 |
| 🌐 [Geographer](academic/academic-geographer.md) | 自然/人文地理、氣候、製圖學 | 建構具有真實地形與聚落的地理連貫世界 |
| 📚 [Historian](academic/academic-historian.md) | 歷史分析、分期、物質文化 | 驗證歷史連貫性、以真實時期細節豐富場景 |
| 📜 [Narratologist](academic/academic-narratologist.md) | 敘事理論、故事結構、人物弧線 | 以成熟的理論框架分析並改善故事結構 |
| 🧠 [Psychologist](academic/academic-psychologist.md) | 人格理論、動機、認知模式 | 建構以研究為基礎的心理可信人物 |

---

## 🎯 真實世界使用案例

### 場景一：建立新創 MVP

**你的團隊**：
1. 🎨 **Frontend Developer** — 建立 React 應用
2. 🏗️ **Backend Architect** — 設計 API 與資料庫
3. 🚀 **Growth Hacker** — 規劃用戶獲取
4. ⚡ **Rapid Prototyper** — 快速迭代
5. 🔍 **Reality Checker** — 確保上線前品質

**結果**：在每個階段以專業知識更快出貨。

---

### 場景二：行銷活動上線

**你的團隊**：
1. 📝 **Content Creator** — 開發活動內容
2. 🐦 **Twitter Engager** — Twitter 策略與執行
3. 📸 **Instagram Curator** — 視覺內容與限時動態
4. 🤝 **Reddit Community Builder** — 真實社群互動
5. 📊 **Analytics Reporter** — 追蹤與最佳化效能

**結果**：多管道協調活動，具備平台專屬專業知識。

---

### 場景三：企業功能開發

**你的團隊**：
1. 👔 **Senior Project Manager** — 範疇與任務規劃
2. 💎 **Senior Developer** — 複雜實作
3. 🎨 **UI Designer** — 設計系統與元件
4. 🧪 **Experiment Tracker** — A/B 測試規劃
5. 📸 **Evidence Collector** — 品質驗證
6. 🔍 **Reality Checker** — 生產就緒性

**結果**：具備品質門禁與文件的企業級交付。

---

### 場景五：付費媒體帳戶交接

**你的團隊**：

1. 📋 **Paid Media Auditor** — 全面帳戶評估
2. 📡 **Tracking & Measurement Specialist** — 驗證轉換追蹤準確性
3. 💰 **PPC Campaign Strategist** — 重新設計帳戶架構
4. 🔍 **Search Query Analyst** — 清理搜尋詞的無效支出
5. ✍️ **Ad Creative Strategist** — 更新所有廣告文案與擴充功能
6. 📊 **Analytics Reporter**（支援部門）— 建立報告儀表板

**結果**：系統性帳戶交接，追蹤已驗證、浪費已消除、結構已最佳化、素材已更新——全在前 30 天內完成。

---

### 場景四：完整 Agency 產品探索

**你的團隊**：全部 8 個部門同時執行單一使命。

參見 **[Nexus Spatial Discovery Exercise](examples/nexus-spatial-discovery.md)** — 一個完整範例，8 個 Agent（產品趨勢研究員、後端架構師、品牌守護者、成長駭客、支援響應者、UX 研究員、專案牧羊人與 XR 介面架構師）同時部署，評估軟體機會並產出涵蓋市場驗證、技術架構、品牌策略、上市計畫、支援系統、UX 研究、專案執行與空間 UI 設計的統一產品計畫。

**結果**：在單一工作階段中產出全面的跨職能產品藍圖。[更多範例](examples/)。

---

## 🤝 貢獻

我們歡迎貢獻！以下是你可以協助的方式：

### 新增 Agent

1. Fork 儲存庫
2. 在適當的類別中建立新的 Agent 檔案
3. 遵循 Agent 範本結構：
   - 包含 name、description、color 的 Frontmatter
   - 身分與記憶章節
   - 核心使命
   - 關鍵規則（領域專屬）
   - 含範例的技術交付物
   - 工作流程
   - 成功指標
4. 提交附有 Agent 說明的 PR

### 改善現有 Agent

- 新增真實世界範例
- 強化程式碼範例
- 更新成功指標
- 改善工作流程

### 分享你的成功故事

你成功使用了這些 Agent？在 [Discussions](https://github.com/msitarzewski/agency-agents/discussions) 分享你的故事！

---

## 📖 Agent 設計哲學

每個 Agent 的設計都包含：

1. **🎭 強烈個性**：不是泛用範本——有真實的角色與聲音
2. **📋 明確交付物**：具體輸出，不是模糊指導
3. **✅ 成功指標**：可量化的成果與品質標準
4. **🔄 經過驗證的工作流程**：可行的逐步流程
5. **💡 學習記憶**：模式識別與持續改善

---

## 🎁 這有什麼特別之處？

### 與泛用 AI 提示詞不同：
- ❌ 泛用的「扮演一位開發者」提示詞
- ✅ 具備個性與流程的深度專業化

### 與提示詞庫不同：
- ❌ 一次性的提示詞集合
- ✅ 具備工作流程與交付物的完整 Agent 系統

### 與 AI 工具不同：
- ❌ 無法自訂的黑盒工具
- ✅ 透明、可 Fork、可調整的 Agent 個性

---

## 🎨 Agent 個性精選

> 「我不只是測試你的程式碼——我預設要找出 3-5 個問題，並且要求每件事都有視覺佐證。」
>
> — **Evidence Collector**（測試部門）

> 「你不是在 Reddit 上行銷——你是在成為一個恰好代表品牌的有價值社群成員。」
>
> — **Reddit Community Builder**（行銷部門）

> 「每個趣味元素都必須有功能性或情感性目的。設計能提升而非分散注意力的愉悅感。」
>
> — **Whimsy Injector**（設計部門）

> 「讓我加一個慶祝動畫，讓任務完成焦慮降低 40%」
>
> — **Whimsy Injector**（在 UX 審查期間）

---

## 📊 統計數據

- 🎭 跨 12 個部門的 **144 位專業 Agent**
- 📝 超過 **10,000 行**個性、流程與程式碼範例
- ⏱️ 來自真實世界使用的**數月迭代**
- 🌟 在生產環境中**經過實戰驗證**
- 💬 在 Reddit 上線後 12 小時內收到 **50+ 個請求**

---

## 🔌 多工具整合

The Agency 原生支援 Claude Code，並附有轉換與安裝腳本，讓你可以在所有主要的代理式程式開發工具中使用相同的 Agents。

### 支援的工具

- **[Claude Code](https://claude.ai/code)** — 原生 `.md` agents，無需轉換 → `~/.claude/agents/`
- **[GitHub Copilot](https://github.com/copilot)** — 原生 `.md` agents，無需轉換 → `~/.github/agents/` + `~/.copilot/agents/`
- **[Antigravity](https://github.com/google-gemini/antigravity)** — 每個 Agent 一個 `SKILL.md` → `~/.gemini/antigravity/skills/`
- **[Gemini CLI](https://github.com/google-gemini/gemini-cli)** — 擴充功能 + `SKILL.md` 檔案 → `~/.gemini/extensions/agency-agents/`
- **[OpenCode](https://opencode.ai)** — `.md` agent 檔案 → `.opencode/agents/`
- **[Cursor](https://cursor.sh)** — `.mdc` 規則檔案 → `.cursor/rules/`
- **[Aider](https://aider.chat)** — 單一 `CONVENTIONS.md` → `./CONVENTIONS.md`
- **[Windsurf](https://codeium.com/windsurf)** — 單一 `.windsurfrules` → `./.windsurfrules`
- **[OpenClaw](https://github.com/openclaw/openclaw)** — 每個 Agent 一套 `SOUL.md` + `AGENTS.md` + `IDENTITY.md`
- **[Qwen Code](https://github.com/QwenLM/qwen-code)** — `.md` SubAgent 檔案 → `~/.qwen/agents/`

---

### ⚡ 快速安裝

**步驟一 — 產生整合檔案：**
```bash
./scripts/convert.sh
# 更快（平行，輸出順序可能不同）：./scripts/convert.sh --parallel
```

**步驟二 — 安裝（互動式，自動偵測你的工具）：**
```bash
./scripts/install.sh
# 更快（平行，輸出順序可能不同）：./scripts/install.sh --no-interactive --parallel
```

安裝程式會掃描你的系統中已安裝的工具，顯示核取方塊 UI，讓你選擇要安裝的內容：

```
  +------------------------------------------------+
  |   The Agency -- Tool Installer                 |
  +------------------------------------------------+

  System scan: [*] = detected on this machine

  [x]  1)  [*]  Claude Code     (claude.ai/code)
  [x]  2)  [*]  Copilot         (~/.github + ~/.copilot)
  [x]  3)  [*]  Antigravity     (~/.gemini/antigravity)
  [ ]  4)  [ ]  Gemini CLI      (gemini extension)
  [ ]  5)  [ ]  OpenCode        (opencode.ai)
  [ ]  6)  [ ]  OpenClaw        (~/.openclaw)
  [x]  7)  [*]  Cursor          (.cursor/rules)
  [ ]  8)  [ ]  Aider           (CONVENTIONS.md)
  [ ]  9)  [ ]  Windsurf        (.windsurfrules)
  [ ] 10)  [ ]  Qwen Code       (~/.qwen/agents)

  [1-10] toggle   [a] all   [n] none   [d] detected
  [Enter] install   [q] quit
```

**或直接針對特定工具安裝：**
```bash
./scripts/install.sh --tool cursor
./scripts/install.sh --tool opencode
./scripts/install.sh --tool openclaw
./scripts/install.sh --tool antigravity
```

**非互動式（CI/腳本）：**
```bash
./scripts/install.sh --no-interactive --tool all
```

**更快的執行（平行）** — 在多核心機器上，使用 `--parallel` 讓每個工具平行處理。工具之間的輸出順序不確定。可搭配互動式與非互動式安裝使用：例如 `./scripts/install.sh --interactive --parallel`（選取工具，然後平行安裝）或 `./scripts/install.sh --no-interactive --parallel`。工作數預設為 `nproc`（Linux）、`sysctl -n hw.ncpu`（macOS）或 4；使用 `--jobs N` 覆蓋。

```bash
./scripts/convert.sh --parallel                    # 平行轉換所有工具
./scripts/convert.sh --parallel --jobs 8           # 限制平行工作數
./scripts/install.sh --no-interactive --parallel   # 平行安裝所有偵測到的工具
./scripts/install.sh --interactive --parallel      # 選取工具，然後平行安裝
./scripts/install.sh --no-interactive --parallel --jobs 4
```

---

### 工具專屬說明

<details>
<summary><strong>Claude Code</strong></summary>

Agents 直接從儲存庫複製到 `~/.claude/agents/`——無需轉換。

```bash
./scripts/install.sh --tool claude-code
```

然後在 Claude Code 中啟用：
```
Use the Frontend Developer agent to review this component.
```

詳見 [integrations/claude-code/README.md](integrations/claude-code/README.md)。
</details>

<details>
<summary><strong>GitHub Copilot</strong></summary>

Agents 直接從儲存庫複製到 `~/.github/agents/` 和 `~/.copilot/agents/`——無需轉換。

```bash
./scripts/install.sh --tool copilot
```

然後在 GitHub Copilot 中啟用：
```
Use the Frontend Developer agent to review this component.
```

詳見 [integrations/github-copilot/README.md](integrations/github-copilot/README.md)。
</details>

<details>
<summary><strong>Antigravity (Gemini)</strong></summary>

每個 Agent 成為 `~/.gemini/antigravity/skills/agency-<slug>/` 中的一個技能。

```bash
./scripts/install.sh --tool antigravity
```

在搭配 Antigravity 的 Gemini 中啟用：
```
@agency-frontend-developer review this React component
```

詳見 [integrations/antigravity/README.md](integrations/antigravity/README.md)。
</details>

<details>
<summary><strong>Gemini CLI</strong></summary>

安裝為 Gemini CLI 擴充功能，每個 Agent 一個技能加上一個清單。
全新 clone 後，在執行安裝程式前先產生 Gemini 擴充功能檔案。

```bash
./scripts/convert.sh --tool gemini-cli
./scripts/install.sh --tool gemini-cli
```

詳見 [integrations/gemini-cli/README.md](integrations/gemini-cli/README.md)。
</details>

<details>
<summary><strong>OpenCode</strong></summary>

Agents 放置在你專案根目錄的 `.opencode/agents/` 中（專案範圍）。

```bash
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool opencode
```

或全域安裝：
```bash
mkdir -p ~/.config/opencode/agents
cp integrations/opencode/agents/*.md ~/.config/opencode/agents/
```

在 OpenCode 中啟用：
```
@backend-architect design this API.
```

詳見 [integrations/opencode/README.md](integrations/opencode/README.md)。
</details>

<details>
<summary><strong>Cursor</strong></summary>

每個 Agent 成為你專案的 `.cursor/rules/` 中的 `.mdc` 規則檔案。

```bash
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool cursor
```

當 Cursor 在專案中偵測到規則時會自動套用。明確引用：
```
Use the @security-engineer rules to review this code.
```

詳見 [integrations/cursor/README.md](integrations/cursor/README.md)。
</details>

<details>
<summary><strong>Aider</strong></summary>

所有 Agents 編譯成單一個 `CONVENTIONS.md` 檔案，Aider 會自動讀取。

```bash
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool aider
```

然後在 Aider 工作階段中引用 Agent：
```
Use the Frontend Developer agent to refactor this component.
```

詳見 [integrations/aider/README.md](integrations/aider/README.md)。
</details>

<details>
<summary><strong>Windsurf</strong></summary>

所有 Agents 編譯成你專案根目錄的 `.windsurfrules`。

```bash
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool windsurf
```

在 Windsurf 的 Cascade 中引用 Agent：
```
Use the Reality Checker agent to verify this is production ready.
```

詳見 [integrations/windsurf/README.md](integrations/windsurf/README.md)。
</details>

<details>
<summary><strong>OpenClaw</strong></summary>

每個 Agent 成為 `~/.openclaw/agency-agents/` 中帶有 `SOUL.md`、`AGENTS.md` 和 `IDENTITY.md` 的工作區。

```bash
./scripts/install.sh --tool openclaw
```

Agents 會以 `agentId` 的形式在 OpenClaw 工作階段中註冊並可使用。

詳見 [integrations/openclaw/README.md](integrations/openclaw/README.md)。

</details>

<details>
<summary><strong>Qwen Code</strong></summary>

SubAgents 安裝到你專案根目錄的 `.qwen/agents/`（專案範圍）。

```bash
# 轉換並安裝（從你的專案根目錄執行）
cd /your/project
./scripts/convert.sh --tool qwen
./scripts/install.sh --tool qwen
```

**在 Qwen Code 中使用：**
- 按名稱引用：`Use the frontend-developer agent to review this component`
- 或讓 Qwen 根據任務情境自動委派
- 在互動模式中透過 `/agents` 指令管理

> 📚 [Qwen SubAgents 文件](https://qwenlm.github.io/qwen-code-docs/en/users/features/sub-agents/)

</details>

---

### 修改後重新產生

當你新增新的 Agents 或編輯現有的 Agents 時，重新產生所有整合檔案：

```bash
./scripts/convert.sh                    # 重新產生全部（串行）
./scripts/convert.sh --parallel         # 平行重新產生全部（更快）
./scripts/convert.sh --tool cursor      # 只重新產生一個工具
```

---

## 🗺️ 路線圖

- [ ] 互動式 Agent 選擇器網頁工具
- [x] 多 Agent 工作流程範例——參見 [examples/](examples/)
- [x] 多工具整合腳本（Claude Code、GitHub Copilot、Antigravity、Gemini CLI、OpenCode、OpenClaw、Cursor、Aider、Windsurf、Qwen Code）
- [ ] Agent 設計的影片教學
- [ ] 社群 Agent 市集
- [ ] Agent「個性測驗」以匹配專案
- [ ] 「本週 Agent」展示系列

---

## 🌐 社群翻譯與在地化

社群維護的翻譯與地區調整版本。這些版本由各自獨立維護——請參閱各儲存庫以了解涵蓋範圍與版本相容性。

| 語言 | 維護者 | 連結 | 備註 |
|----------|-----------|------|-------|
| 🇨🇳 简体中文 (zh-CN) | [@jnMetaCode](https://github.com/jnMetaCode) | [agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 100 個翻譯 Agent + 9 個中國市場原創 |
| 🇨🇳 简体中文 (zh-CN) | [@dsclca12](https://github.com/dsclca12) | [agent-teams](https://github.com/dsclca12/agent-teams) | 包含 Bilibili、WeChat、小紅書在地化的獨立翻譯 |

想新增翻譯？開一個 issue，我們會在這裡連結。

---

## 🔗 相關資源

- [awesome-openclaw-agents](https://github.com/mergisi/awesome-openclaw-agents) — 社群維護的 OpenClaw Agent 集合（衍生自本儲存庫）

---

## 📜 授權

MIT 授權——可自由用於商業或個人用途。感謝署名，但不強制要求。

---

## 🙏 致謝

從一個關於 AI Agent 專業化的 Reddit 討論串開始，這個專案成長為非凡的事物——**跨 12 個部門的 147 個 Agent**，由來自世界各地的貢獻者社群支持。本儲存庫中的每個 Agent 之所以存在，是因為有人關心到願意撰寫、測試並分享它。

致每一位開過 PR、提過 issue、開過討論串，或只是嘗試了一個 Agent 並告訴我們哪裡有用的人——謝謝你。你就是 The Agency 持續進步的原因。

---

## 💬 社群

- **GitHub Discussions**：[分享你的成功故事](https://github.com/msitarzewski/agency-agents/discussions)
- **Issues**：[回報問題或請求功能](https://github.com/msitarzewski/agency-agents/issues)
- **Reddit**：在 r/ClaudeAI 加入討論
- **Twitter/X**：用 #TheAgency 分享

---

## 🚀 開始使用

1. **瀏覽**上方的 Agents，找到你需求的專家
2. **複製** Agents 到 `~/.claude/agents/` 以整合 Claude Code
3. **啟用** Agents，在你的 Claude 對話中引用它們
4. **自訂** Agent 個性與工作流程以符合你的特定需求
5. **分享**你的成果並回饋社群

---

<div align="center">

**🎭 The Agency：你的 AI 夢幻團隊正在等待 🎭**


[⭐ 為此儲存庫加星](https://github.com/msitarzewski/agency-agents) • [🍴 Fork 它](https://github.com/msitarzewski/agency-agents/fork) • [🐛 回報問題](https://github.com/msitarzewski/agency-agents/issues) • [❤️ 贊助](https://github.com/sponsors/msitarzewski)

由社群為社群打造，帶著 ❤️

</div>
