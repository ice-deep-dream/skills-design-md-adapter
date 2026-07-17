# skills-design-md-adapter

<p align="center">
  <img src="https://img.shields.io/badge/TRAE-Skill-6f4bff?style=flat-square" />
  <img src="https://img.shields.io/badge/Brands-74-8a3324?style=flat-square" />
  <img src="https://img.shields.io/badge/Frameworks-Vue%20%7C%20React%20%7C%20Plain-4FC08D?style=flat-square" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" />
</p>

<p align="center">
  <a href="./README.md">简体中文</a> · <a href="./README.en.md">English</a>
</p>

> 一款把 74 个知名品牌的 `DESIGN.md` 落地到真实前端项目的 AI Skill。
> 检测你项目里的组件库 → 匹配最合适的品牌 → 生成真实骨架代码 → 写入项目文档。

---

## 👀 一图胜千言

<p align="center">
  <img src="./public/select.png" alt="Step 3 视觉气质对比 · 用户在浏览器里挑选设计规范" width="100%" />
</p>

<p align="center">
  <em>Step 3 · 视觉气质对比页 —— skill 自动生成的对比 HTML，让你先看效果、再决定用哪个品牌。<br />
  上图示例：<strong>Notion / Linear / Vercel</strong> 三方案并排，每张卡片都是同一段业务内容（图库管理），只把 tokens 换成各品牌的原值 + 兼容度评分。</em>
</p>

---

## 🌐 在线预览

74 个品牌的可视化总览页（GitHub Pages 托管）：

**👉 [https://ice-deep-dream.github.io/skills-design-md-adapter/](https://ice-deep-dream.github.io/skills-design-md-adapter/)**

同一张卡片模板，74 种设计语言并排对比。

---

## ✨ 是什么

`design-md-adapter` 是一款 **TRAE Skill**（也兼容其他支持 SKILL 规范的 AI 编码 Agent）。它把 [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) 收录的 74 个知名品牌规范（Apple / Stripe / Linear / Notion / Ferrari …）打包成一个可以直接调用的自动化工作流。

调用后 AI 会自动完成：

| 步骤 | 做什么 |
|:----:|:-------|
| 1️⃣ 探测 | 读取 `package.json`，识别 Vue / React / 组件库 |
| 2️⃣ 匹配 | 从 74 品牌里挑 3 个与你的组件库最兼容的候选 |
| 3️⃣ 视觉对比 | 生成 `design-style-picker.html`，让你在浏览器里点选气质 |
| 4️⃣ 骨架预览 | 用你实际的组件库生成 `design-preview.vue/.tsx/.html` |
| 5️⃣ 微调 | 主动询问是否调整颜色 / 圆角 / 字体 |
| 6️⃣ 落文档 | 写入 `CLAUDE.md` + `theme.css`，形成永久规范 |

---

## 🎯 核心特性

| 特性 | 说明 |
|:-----|:-----|
| **74 品牌自包含** | 数据源打包在 `./design-md/` 子目录，无需网络 |
| **组件库智能分派** | Element Plus / Ant Design v5 / Arco Vue / 无框架各有专属骨架 |
| **真实组件代码** | 生成 `<el-button>` `<Button from 'antd'>` 而不是原生 HTML 假装 |
| **视觉气质先行** | Step 3 生成对比页，看效果再决策，而不是先看色号 |
| **可微调重生成** | 主色 / 圆角 / 字体不满意随时改，模板级替换不重写 |
| **永久规范** | 写入 CLAUDE.md，未来所有 AI 会话都遵守 |

---

## 🚀 快速开始

### 方式 A：TRAE 用户

克隆本仓库到 TRAE skills 目录：

```powershell
# Windows
git clone https://github.com/ice-deep-dream/skills-design-md-adapter.git `
  "$env:USERPROFILE\.trae-cn\skills\design-md-adapter"
```

```bash
# macOS / Linux
git clone https://github.com/ice-deep-dream/skills-design-md-adapter.git \
  "$HOME/.trae-cn/skills/design-md-adapter"
```

重启 TRAE，然后在任意项目对话里说：

> "帮我给项目挑一个设计规范"

Skill 会自动激活。

### 方式 B：其他 AI Agent（Claude Code / Cursor 等）

克隆到项目 `.claude/skills/` 或 `.cursor/skills/`：

```bash
git clone https://github.com/ice-deep-dream/skills-design-md-adapter.git .claude/skills/design-md-adapter
```

---

## 📁 目录结构

```
skills-design-md-adapter/
├── SKILL.md                        # ⭐ 主入口 - AI 读它了解怎么工作
├── brands-index.md                 # 74 品牌快速索引
├── component-brand-map.md          # 组件库 × 品牌兼容矩阵
├── compare-template.html           # Step 3 视觉对比模板
├── skeleton-element-plus.vue       # Step 4 骨架 · Vue3 + Element Plus
├── skeleton-arco-vue.vue           # Step 4 骨架 · Vue3 + Arco
├── skeleton-antd.tsx               # Step 4 骨架 · React + Ant Design v5
├── skeleton-plain.html             # Step 4 骨架 · 无组件库
├── claude-md-template.md           # Step 6 CLAUDE.md 写入模板
├── preview-template.md             # 预览模板设计说明
├── examples.md                     # 使用示例
├── design-md/                      # ⭐ 74 品牌完整 DESIGN.md 规范
│   ├── apple/DESIGN.md
│   ├── stripe/DESIGN.md
│   └── ... (74 个)
└── docs/                           # 静态站源码（GitHub Pages）
    └── index.html                  # 74 品牌总览页
```

---

## 🎨 支持的组件库

| 组件库 | 检测关键字 | 生成骨架 |
|:-------|:----------|:---------|
| **Element Plus** | `element-plus` | `design-preview.vue` |
| **Element UI (v2)** | `element-ui` | `design-preview.vue` |
| **Arco Vue** | `@arco-design/web-vue` | `design-preview.vue` |
| **Ant Design v5** | `antd` | `design-preview.tsx` |
| **Arco React** | `@arco-design/web-react` | `design-preview.tsx` |
| **Semi Design** | `@douyinfe/semi-ui` | `design-preview.tsx` |
| **Naive UI** | `naive-ui` | `design-preview.html` |
| **Vuetify / MUI / Chakra** | 相应 package | `design-preview.html` |
| **shadcn/ui / Radix** | 组件模板文件 | `design-preview.html` |
| **无组件库** | package.json 无匹配 | `design-preview.html` |

---

## 📊 74 个品牌一览

按分类划分（详见 `brands-index.md`）：

| 分类 | 数量 | 代表品牌 |
|:-----|:----:|:---------|
| AI & LLM | 12 | Claude · Mistral · xAI · Ollama · Runway |
| DevTools & IDEs | 7 | Cursor · Vercel · Raycast · Warp |
| Backend / DevOps | 8 | Supabase · Sentry · MongoDB · ClickHouse |
| Productivity SaaS | 8 | Notion · Linear · Cal.com · Intercom · Slack |
| Design & Creative | 6 | Figma · Framer · Miro · Airtable |
| Fintech & Crypto | 7 | Stripe · Coinbase · Binance · Wise |
| E-commerce & Retail | 5 | Airbnb · Nike · Shopify · Starbucks |
| Media & Consumer Tech | 12 | Apple · SpaceX · Spotify · NVIDIA · IBM |
| Automotive | 7 | Ferrari · BMW · Bugatti · Lamborghini · Tesla |
| Retro | 2 | Dell 1996 · Nintendo 2001 |

在线可视化对比 → [ice-deep-dream.github.io/skills-design-md-adapter](https://ice-deep-dream.github.io/skills-design-md-adapter/)

---

## 💡 使用场景

### 场景 1 · Vue 3 + Element Plus 项目

```
用户：帮我给这个 SaaS 项目挑一个设计规范

Skill：
  ✓ 探测：Vue 3.4 + Element Plus 2.5
  ✓ 候选：Notion (95%) / Cal.com (92%) / Intercom (85%)
  → 生成 design-style-picker.html（浏览器点选）

用户：我选 1（Notion）

Skill：
  ✓ 生成 design-preview.vue（真实 <el-*> 组件）
  ? 主色 #5645d4、圆角 8px、字体 Charter，要微调吗？

用户：主色改成 #0066cc

Skill：
  ✓ 重生成 design-preview.vue
  ? 满意吗？写入 CLAUDE.md + theme.css？

用户：写入

Skill：
  ✓ CLAUDE.md 追加 Design System 章节
  ✓ src/styles/theme.css 生成
```

### 场景 2 · 纯 HTML/静态站

Skill 探测到无组件库，直接推荐路线 B（纯 HTML/CSS），生成 `design-preview.html`。

### 场景 3 · React + Ant Design v5

生成 `.tsx` 文件，用 `<ConfigProvider theme={{ token: {...} }}>` 包装真实 Ant 组件。

---

## ⚙️ 工作原理

### Skill 铁律

1. ❌ **NEVER 从零手写 HTML/Vue/TSX 代码**
2. ❌ **NEVER 修改骨架模板结构**（只允许替换 `{{XXX}}` 占位符）
3. ❌ **NEVER 用纯 HTML 假装组件库**
4. ✅ **MUST 严格按 6 步顺序**
5. ✅ **MUST 生成的代码"复制进项目就能跑"**

### 分派逻辑

```
package.json → 组件库检测 → 骨架选择 → tokens 注入 → 输出
```

每个骨架都是**预置好的可运行代码**，AI 只做 12 处字符串替换：

```
{{BRAND_NAME}}   {{PRIMARY}}       {{CANVAS}}
{{RADIUS}}       {{ON_PRIMARY}}    {{INK}}
{{FONT_DISPLAY}} {{FONT_BODY}}     …
```

这个设计彻底解决了 "AI 从零生成 HTML 卡顿 + 结构不符预期" 的经典痛点。

---

## 🙏 致谢

数据源来自 [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) —— 74 个知名品牌 `DESIGN.md` 规范的策展合集。感谢 VoltAgent 团队的工作。

---

## 📝 许可证

MIT © 2026 ice-deep-dream

品牌规范内容遵循原始项目 [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) 的许可证。所有商标属于各自的持有者。
