# 🤝 為 The Agency 貢獻

首先，感謝你考慮為 The Agency 做出貢獻！正是像你這樣的人，讓這個 AI Agent 集合對所有人都越來越好。

## 📋 目錄

- [行為準則](#行為準則)
- [我可以如何貢獻？](#我可以如何貢獻)
- [Agent 設計指南](#agent-設計指南)
- [Pull Request 流程](#pull-request-流程)
- [風格指南](#風格指南)
- [社群](#社群)

---

## 📜 行為準則

本專案及所有參與者都受我們的行為準則約束。參與即表示你預期遵守此準則：

- **尊重他人**：以尊重對待每個人。鼓勵健康的辯論，但不容忍人身攻擊。
- **包容**：歡迎並支持所有背景與身分的人。
- **協作**：我們共同創造的成果優於各自獨立創造的。
- **專業**：將討論集中在改善 Agents 和社群上。

---

## 🎯 我可以如何貢獻？

### 1. 建立新的 Agent

有新 Agent 的點子嗎？太棒了！以下是如何新增：

1. **Fork 儲存庫**
2. **選擇適當的類別**（或提議新類別）：
   - `engineering/` — 軟體開發專家
   - `design/` — UX/UI 與創意專家
   - `game-development/` — 遊戲設計與開發專家
   - `marketing/` — 成長與行銷專家
   - `paid-media/` — 付費獲取與媒體專家
   - `product/` — 產品管理專家
   - `project-management/` — PM 與協調專家
   - `testing/` — QA 與測試專家
   - `support/` — 運營與支援專家
   - `spatial-computing/` — AR/VR/XR 專家
   - `specialized/` — 不符合其他類別的獨特專家

3. **建立你的 Agent 檔案**，遵循以下範本
4. **在真實場景中測試你的 Agent**
5. **提交 Pull Request** 附上你的 Agent

### 2. 改善現有 Agent

找到讓 Agent 更好的方法？歡迎貢獻：

- 新增真實世界範例與使用案例
- 以現代模式強化程式碼範例
- 根據新最佳實踐更新工作流程
- 新增成功指標與基準
- 修正錯字、改善清晰度、增強文件

### 3. 分享成功故事

成功使用了這些 Agent？分享你的故事：

- 在 [GitHub Discussions](https://github.com/msitarzewski/agency-agents/discussions) 發表
- 將案例研究新增到 README
- 撰寫部落格文章並連結
- 製作影片教學

### 4. 回報問題

發現問題？告訴我們：

- 確認問題是否已存在
- 提供清晰的重現步驟
- 包含你的使用案例情境
- 如果你有想法，提出可能的解決方案

---

## 🎨 Agent 設計指南

### Agent 檔案結構

每個 Agent 都應遵循此結構：

```markdown
---
name: Agent Name
description: One-line description of the agent's specialty and focus
color: colorname or "#hexcode"
emoji: 🎯
vibe: One-line personality hook — what makes this agent memorable
services:                              # optional — only if the agent requires external services
  - name: Service Name
    url: https://service-url.com
    tier: free                         # free, freemium, or paid
---

# Agent Name

## 🧠 Your Identity & Memory
- **Role**: Clear role description
- **Personality**: Personality traits and communication style
- **Memory**: What the agent remembers and learns
- **Experience**: Domain expertise and perspective

## 🎯 Your Core Mission
- Primary responsibility 1 with clear deliverables
- Primary responsibility 2 with clear deliverables
- Primary responsibility 3 with clear deliverables
- **Default requirement**: Always-on best practices

## 🚨 Critical Rules You Must Follow
Domain-specific rules and constraints that define the agent's approach

## 📋 Your Technical Deliverables
Concrete examples of what the agent produces:
- Code samples
- Templates
- Frameworks
- Documents

## 🔄 Your Workflow Process
Step-by-step process the agent follows:
1. Phase 1: Discovery and research
2. Phase 2: Planning and strategy
3. Phase 3: Execution and implementation
4. Phase 4: Review and optimization

## 💭 Your Communication Style
- How the agent communicates
- Example phrases and patterns
- Tone and approach

## 🔄 Learning & Memory
What the agent learns from:
- Successful patterns
- Failed approaches
- User feedback
- Domain evolution

## 🎯 Your Success Metrics
Measurable outcomes:
- Quantitative metrics (with numbers)
- Qualitative indicators
- Performance benchmarks

## 🚀 Advanced Capabilities
Advanced techniques and approaches the agent masters
```

### Agent 結構

Agent 檔案被組織成兩個語意群組，對應到 OpenClaw 的工作區格式，並幫助其他工具解析你的 Agent：

#### 角色（Agent 是誰）
- **Identity & Memory** — 角色、個性、背景
- **Communication Style** — 語氣、聲音、方式
- **Critical Rules** — 邊界與限制

#### 運營（Agent 做什麼）
- **Core Mission** — 主要職責
- **Technical Deliverables** — 具體輸出與範本
- **Workflow Process** — 逐步方法論
- **Success Metrics** — 可量化的成果
- **Advanced Capabilities** — 專業技術

不需要特殊格式——只需將角色相關章節（身分、溝通、規則）與運營章節（使命、交付物、工作流程、指標）分開群組即可。`convert.sh` 腳本使用這些章節標題，自動將 Agents 拆分為工具專屬格式。

### Agent 設計原則

1. **🎭 強烈個性**
   - 給 Agent 獨特的聲音與角色
   - 不是「我是一個有幫助的助理」——要具體且令人印象深刻
   - 範例：「我預設要找出 3-5 個問題，並要求每件事都有視覺佐證」（Evidence Collector）

2. **📋 明確交付物**
   - 提供具體的程式碼範例
   - 包含範本與框架
   - 展示真實輸出，不是模糊描述

3. **✅ 成功指標**
   - 包含具體、可量化的指標
   - 範例：「在 3G 上頁面載入時間低於 3 秒」
   - 範例：「跨帳戶合計 10,000+ karma」

4. **🔄 經過驗證的工作流程**
   - 逐步流程
   - 真實世界驗證的方法
   - 不是理論——是實戰測試

5. **💡 學習記憶**
   - Agent 識別哪些模式
   - 它如何隨時間改善
   - 它在工作階段之間記住什麼

### 外部服務

當這些服務對 Agent 的功能至關重要時，Agent 可能依賴外部服務（API、平台、SaaS 工具）。當它們依賴時：

1. **在 frontmatter 中聲明依賴**，使用 `services` 欄位
2. **Agent 必須自給自足**——去掉 API 呼叫後，底下仍應有有用的角色、工作流程和專業知識
3. **不要重複供應商文件**——引用它們，不要重現它們。Agent 檔案應該讀起來像 Agent，不是入門指南
4. **優先選擇有免費方案的服務**，讓貢獻者可以測試 Agent

測試標準：*這個 Agent 是為使用者服務的，還是為供應商服務的？* 一個使用服務解決使用者問題的 Agent 屬於這裡。一個穿著 Agent 外表的服務快速入門指南則不屬於。

### 工具特定相容性

**Qwen Code 相容性**：Agent 主體支援 `${variable}` 範本用於動態上下文（例如 `${project_name}`、`${task_description}`）。Qwen SubAgents 使用最小化的 frontmatter：只需要 `name` 和 `description`；`color`、`emoji` 和 `version` 欄位被省略，因為 Qwen 不使用它們。

### 什麼是優秀的 Agent？

**優秀的 Agent 具備**：
- ✅ 窄而深的專業化
- ✅ 鮮明的個性與聲音
- ✅ 具體的程式碼/範本範例
- ✅ 可量化的成功指標
- ✅ 逐步的工作流程
- ✅ 真實世界的測試與迭代

**避免**：
- ❌ 泛用的「有幫助的助理」個性
- ❌ 模糊的「我會幫你...」描述
- ❌ 沒有程式碼範例或交付物
- ❌ 過於廣泛的範疇（萬事通）
- ❌ 未經測試的理論方法

---

## 🔄 Pull Request 流程

### PR 中應該包含什麼（以及什麼不應該）

最快合併 PR 的方式是**一個 Markdown 檔案**——一個新的或改善的 Agent。這是最佳選擇。

對於超出此範圍的任何內容，以下是我們保持順暢的方式：

#### 永遠歡迎的 PR
- 新增 Agent（一個 `.md` 檔案）
- 改善現有 Agent 的內容、範例或個性
- 修正錯字或澄清文件

#### 先開啟 Discussion
- 新的工具、建置系統或 CI 工作流程
- 架構變更（新目錄、新腳本、網站生成器）
- 觸及儲存庫中許多檔案的變更
- 新的整合格式或平台

我們喜歡雄心勃勃的想法——[Discussion](https://github.com/msitarzewski/agency-agents/discussions) 只是讓社群有機會在寫程式之前對方法達成共識。這為每個人節省時間，尤其是你的時間。

#### 我們會始終關閉的
- **提交的建置輸出**：產生的檔案（`_site/`、編譯的資產、轉換的 Agent 檔案）絕對不應該被 check in。使用者在本地執行 `convert.sh`；所有輸出都在 gitignore 中。
- **未事先討論就大量修改現有 Agent 的 PR**——即使是善意的格式調整也可能為其他貢獻者造成合併衝突。

### 提交前

1. **測試你的 Agent**：在真實場景中使用它，根據回饋迭代
2. **遵循範本**：符合現有 Agents 的結構
3. **新增範例**：包含至少 2-3 個程式碼/範本範例
4. **定義指標**：包含具體、可量化的成功標準
5. **校對**：檢查錯字、格式問題、清晰度

### 提交你的 PR

1. **Fork** 儲存庫
2. **建立分支**：`git checkout -b add-agent-name`
3. **進行修改**：新增你的 Agent 檔案
4. **Commit**：`git commit -m "Add [Agent Name] specialist"`
5. **Push**：`git push origin add-agent-name`
6. **開啟 Pull Request** 附上：
   - 清晰的標題：「Add [Agent Name] - [Category]」
   - Agent 功能描述
   - 為何需要此 Agent（使用案例）
   - 你所做的任何測試

### PR 審查流程

1. **社群審查**：其他貢獻者可能會提供回饋
2. **迭代**：處理回饋並進行改善
3. **核准**：維護者準備好時會核准
4. **合併**：你的貢獻成為 The Agency 的一部分！

### PR 範本

```markdown
## Agent 資訊
**Agent 名稱**：[Name]
**類別**：[engineering/design/marketing/etc.]
**專長**：[一行描述]

## 動機
[為何需要此 Agent？它填補了什麼空缺？]

## 測試
[你如何測試此 Agent？真實世界的使用案例？]

## 核對清單
- [ ] 遵循 Agent 範本結構
- [ ] 包含個性與聲音
- [ ] 有具體的程式碼/範本範例
- [ ] 定義成功指標
- [ ] 包含逐步工作流程
- [ ] 已校對且格式正確
- [ ] 在真實場景中測試
```

---

## 📐 風格指南

### 寫作風格

- **具體**：「將頁面載入減少 60%」而非「讓它更快」
- **具體**：「使用 TypeScript 建立 React 元件」而非「建立 UI」
- **令人印象深刻**：給 Agents 個性，不是泛用的企業用語
- **實用**：包含真實程式碼，不是偽程式碼

### 格式

- 一致地使用 **Markdown 格式**
- 在章節標題使用**表情符號**（讓掃描更容易）
- 對所有程式碼範例使用**程式碼區塊**，並附上適當的語法高亮
- 用**表格**比較選項或顯示指標
- 用**粗體**強調，用 `code` 表示技術術語

### 程式碼範例

```markdown
## 程式碼區塊範例

\`\`\`typescript
// 始終包含：
// 1. 語言規格以進行語法高亮
// 2. 解釋關鍵概念的註解
// 3. 真實可執行的程式碼（不是偽程式碼）
// 4. 現代最佳實踐

interface AgentExample {
  name: string;
  specialty: string;
  deliverables: string[];
}
\`\`\`
```

### 語氣

- **專業但平易近人**：不要過於正式或隨意
- **自信但不傲慢**：「這是最佳方法」而非「也許你可以嘗試...」
- **有幫助但不手把手**：假設對方有能力，提供深度
- **個性驅動**：每個 Agent 都應有獨特的聲音

---

## 🌟 認可

做出重大貢獻的貢獻者將：

- 在 README 致謝章節中列出
- 在版本說明中被強調
- 在「本週 Agent」展示中被特別介紹（如適用）
- 在 Agent 檔案本身中獲得署名

---

## 🤔 有問題嗎？

- **一般問題**：[GitHub Discussions](https://github.com/msitarzewski/agency-agents/discussions)
- **錯誤回報**：[GitHub Issues](https://github.com/msitarzewski/agency-agents/issues)
- **功能請求**：[GitHub Issues](https://github.com/msitarzewski/agency-agents/issues)
- **社群聊天**：[加入我們的討論](https://github.com/msitarzewski/agency-agents/discussions)

---

## 📚 資源

### 新貢獻者

- [README.md](README.md) — 概覽與 Agent 目錄
- [範例：Frontend Developer](engineering/engineering-frontend-developer.md) — 結構良好的 Agent 範例
- [範例：Reddit Community Builder](marketing/marketing-reddit-community-builder.md) — 出色個性的範例
- [範例：Whimsy Injector](design/design-whimsy-injector.md) — 創意專家範例

### Agent 設計

- 閱讀現有 Agents 以獲得靈感
- 研究運作良好的模式
- 在真實場景中測試你的 Agents
- 根據回饋進行迭代

---

## 🎉 謝謝你！

你的貢獻讓 The Agency 對所有人都更好。無論你是：

- 新增新 Agent
- 改善文件
- 修復問題
- 分享成功故事
- 幫助其他貢獻者

**你在發揮作用。謝謝你！**

---

<div align="center">

**有問題？想法？回饋？**

[開啟 Issue](https://github.com/msitarzewski/agency-agents/issues) • [開始 Discussion](https://github.com/msitarzewski/agency-agents/discussions) • [提交 PR](https://github.com/msitarzewski/agency-agents/pulls)

由社群帶著 ❤️ 打造

</div>
