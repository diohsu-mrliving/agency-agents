# 多 Agent 工作流程：Landing Page 衝刺

> 使用 4 個 Agent，在一天內交付一個轉換最佳化的 Landing Page。

## 場景

你需要為新產品發布建立一個 Landing Page。它需要看起來很好、轉換訪客，並在當天結束前上線。

## Agent 團隊

| Agent | 在此工作流程中的角色 |
|-------|---------------------|
| Content Creator | 撰寫文案 |
| UI Designer | 設計版面和元件規格 |
| Frontend Developer | 建立它 |
| Growth Hacker | 最佳化轉換 |

## 工作流程

### 早上：文案 + 設計（平行）

**步驟 1a — 啟用 Content Creator**

```
Activate Content Creator.

Write landing page copy for "FlowSync" — an API integration platform
that connects any two SaaS tools in under 5 minutes.

Target audience: developers and technical PMs at mid-size companies.
Tone: confident, concise, slightly playful.

Sections needed:
1. Hero (headline + subheadline + CTA)
2. Problem statement (3 pain points)
3. How it works (3 steps)
4. Social proof (placeholder testimonial format)
5. Pricing (3 tiers: Free, Pro, Enterprise)
6. Final CTA

Keep it scannable. No fluff.
```

**步驟 1b — 啟用 UI Designer（平行）**

```
Activate UI Designer.

Design specs for a SaaS landing page. Product: FlowSync (API integration platform).
Style: clean, modern, dark mode option. Think Linear or Vercel aesthetic.

Deliver:
1. Layout wireframe (section order + spacing)
2. Color palette (primary, secondary, accent, background)
3. Typography (font pairing, heading sizes, body size)
4. Component specs: hero section, feature cards, pricing table, CTA buttons
5. Responsive breakpoints (mobile, tablet, desktop)
```

### 中午：建立

**步驟 2 — 啟用 Frontend Developer**

```
Activate Frontend Developer.

Build a landing page from these specs:

Copy: [paste Content Creator output]
Design: [paste UI Designer output]

Stack: HTML, Tailwind CSS, minimal vanilla JS (no framework needed).
Requirements:
- Responsive (mobile-first)
- Fast (no heavy assets, system fonts OK)
- Accessible (proper headings, alt text, focus states)
- Include a working email signup form (action URL: /api/subscribe)

Deliver a single index.html file ready to deploy.
```

### 下午：最佳化

**步驟 3 — 啟用 Growth Hacker**

```
Activate Growth Hacker.

Review this landing page for conversion optimization:

[paste the HTML or describe the current page]

Evaluate:
1. Is the CTA above the fold?
2. Is the value proposition clear in under 5 seconds?
3. Any friction in the signup flow?
4. What A/B tests would you run first?
5. SEO basics: meta tags, OG tags, structured data

Give me specific changes, not general advice.
```

## 時程

| 時間 | 活動 | Agent |
|------|----------|-------|
| 9:00 | 文案 + 設計同時開始（平行） | Content Creator + UI Designer |
| 11:00 | 開始建立 | Frontend Developer |
| 14:00 | 第一個版本就緒 | — |
| 14:30 | 轉換審查 | Growth Hacker |
| 15:30 | 應用回饋 | Frontend Developer |
| 16:30 | 上線 | 部署到 Vercel/Netlify |

## 關鍵模式

1. **平行啟動**：文案和設計同時進行，因為它們是獨立的
2. **合併點**：Frontend Developer 在開始之前需要兩個輸出
3. **回饋迴圈**：Growth Hacker 審查，然後 Frontend Developer 應用修改
4. **有時間框架**：每個步驟都有清晰的時間框架，以防止範疇蔓延
