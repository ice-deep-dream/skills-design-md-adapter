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

> An AI Skill that ports 74 curated brand `DESIGN.md` specs onto your real front-end project.
> Detects your component library → matches the best-fit brand → generates real skeleton code → writes to project docs.

---

## 👀 A Picture is Worth 1000 Words

<p align="center">
  <img src="./public/select.png" alt="Step 3 visual style comparison · pick a design spec in your browser" width="100%" />
</p>

<p align="center">
  <em>Step 3 · Visual style comparison — the skill auto-generates a comparison HTML so you can pick by look, not by hex codes.<br />
  Example above: <strong>Notion / Linear / Vercel</strong> side by side, each rendering the same business content (an image gallery) but with the brand's own tokens + a compatibility score.</em>
</p>

---

## 🌐 Live Preview

Visual atlas of all 74 brands (hosted on GitHub Pages):

**👉 [https://ice-deep-dream.github.io/skills-design-md-adapter/](https://ice-deep-dream.github.io/skills-design-md-adapter/)**

Same card template, 74 design languages side-by-side.

---

## ✨ What is it

`design-md-adapter` is a **TRAE Skill** (also compatible with other AI coding agents that follow the SKILL convention). It packages the 74 curated brand specs from [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) (Apple / Stripe / Linear / Notion / Ferrari …) into an automated workflow you can invoke directly.

Once invoked, the AI walks through:

| Step | What it does |
|:----:|:-------------|
| 1️⃣ Detect | Read `package.json`, identify Vue / React / component library |
| 2️⃣ Match | Pick 3 best-fit brands from 74 candidates |
| 3️⃣ Compare | Generate `design-style-picker.html` for visual selection in your browser |
| 4️⃣ Skeleton | Generate `design-preview.vue/.tsx/.html` using your actual components |
| 5️⃣ Tweak | Ask if you want to adjust colors / radius / font |
| 6️⃣ Persist | Write `CLAUDE.md` + `theme.css` so future AI sessions inherit the rules |

---

## 🎯 Key Features

| Feature | Description |
|:--------|:------------|
| **74 brands self-contained** | Data source packaged in `./design-md/` — no network required |
| **Component-library-aware** | Element Plus / Ant Design v5 / Arco Vue / No-lib each have their own skeleton |
| **Real component code** | Emits `<el-button>` `<Button from 'antd'>` instead of fake plain HTML |
| **Visual-first** | Step 3 shows a comparison page; pick by look, not by hex codes |
| **Tweakable** | Any color / radius / font can be re-generated at will |
| **Persistent spec** | Writes to CLAUDE.md so all future AI conversations follow the rules |

---

## 🚀 Quick Start

### Option A: TRAE Users

Clone into your TRAE skills directory:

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

Restart TRAE, then in any project say:

> "Pick a design system for this project"

The skill will auto-activate.

### Option B: Other AI Agents (Claude Code / Cursor, etc.)

Clone into `.claude/skills/` or `.cursor/skills/`:

```bash
git clone https://github.com/ice-deep-dream/skills-design-md-adapter.git .claude/skills/design-md-adapter
```

---

## 📁 Directory Structure

```
skills-design-md-adapter/
├── SKILL.md                        # ⭐ Entry point — AI reads this
├── brands-index.md                 # 74-brand quick index
├── component-brand-map.md          # Component library × brand compatibility matrix
├── compare-template.html           # Step 3 visual comparison template
├── skeleton-element-plus.vue       # Step 4 skeleton · Vue3 + Element Plus
├── skeleton-arco-vue.vue           # Step 4 skeleton · Vue3 + Arco
├── skeleton-antd.tsx               # Step 4 skeleton · React + Ant Design v5
├── skeleton-plain.html             # Step 4 skeleton · No component library
├── claude-md-template.md           # Step 6 CLAUDE.md write format
├── preview-template.md             # Preview template design notes
├── examples.md                     # Usage examples
├── design-md/                      # ⭐ Full DESIGN.md specs for 74 brands
│   ├── apple/DESIGN.md
│   ├── stripe/DESIGN.md
│   └── ... (74 total)
└── docs/                           # Static site source (GitHub Pages)
    └── index.html                  # 74-brand atlas
```

---

## 🎨 Supported Component Libraries

| Library | Detection Key | Skeleton Emitted |
|:--------|:--------------|:-----------------|
| **Element Plus** | `element-plus` | `design-preview.vue` |
| **Element UI (v2)** | `element-ui` | `design-preview.vue` |
| **Arco Vue** | `@arco-design/web-vue` | `design-preview.vue` |
| **Ant Design v5** | `antd` | `design-preview.tsx` |
| **Arco React** | `@arco-design/web-react` | `design-preview.tsx` |
| **Semi Design** | `@douyinfe/semi-ui` | `design-preview.tsx` |
| **Naive UI** | `naive-ui` | `design-preview.html` |
| **Vuetify / MUI / Chakra** | respective package | `design-preview.html` |
| **shadcn/ui / Radix** | template files | `design-preview.html` |
| **None** | no match in package.json | `design-preview.html` |

---

## 📊 74 Brands at a Glance

By category (details in `brands-index.md`):

| Category | Count | Representatives |
|:---------|:-----:|:----------------|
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

Interactive atlas → [ice-deep-dream.github.io/skills-design-md-adapter](https://ice-deep-dream.github.io/skills-design-md-adapter/)

---

## 💡 Usage Scenarios

### Scenario 1 · Vue 3 + Element Plus project

```
User: pick a design system for this SaaS project

Skill:
  ✓ Detected: Vue 3.4 + Element Plus 2.5
  ✓ Candidates: Notion (95%) / Cal.com (92%) / Intercom (85%)
  → Generated design-style-picker.html (open in browser)

User: I pick #1 (Notion)

Skill:
  ✓ Generated design-preview.vue (real <el-*> components)
  ? Primary #5645d4, radius 8px, font Charter — tweak anything?

User: change primary to #0066cc

Skill:
  ✓ Regenerated design-preview.vue
  ? Happy? Write CLAUDE.md + theme.css?

User: write

Skill:
  ✓ CLAUDE.md — Design System section appended
  ✓ src/styles/theme.css generated
```

### Scenario 2 · Plain HTML / static site

Skill detects no component library and recommends Route B (plain HTML/CSS), emitting `design-preview.html`.

### Scenario 3 · React + Ant Design v5

Emits a `.tsx` file that wraps real Ant components inside `<ConfigProvider theme={{ token: {...} }}>`.

---

## ⚙️ How It Works

### Iron Rules

1. ❌ **NEVER hand-write HTML/Vue/TSX from scratch**
2. ❌ **NEVER modify skeleton template structure** (only replace `{{XXX}}` placeholders)
3. ❌ **NEVER fake a component library with plain HTML**
4. ✅ **MUST follow the 6-step order strictly**
5. ✅ **MUST emit code that "runs when copied into the project"**

### Dispatch Logic

```
package.json → library detection → skeleton selection → token injection → output
```

Each skeleton is **pre-baked runnable code**; the AI only performs ~12 string replacements:

```
{{BRAND_NAME}}   {{PRIMARY}}       {{CANVAS}}
{{RADIUS}}       {{ON_PRIMARY}}    {{INK}}
{{FONT_DISPLAY}} {{FONT_BODY}}     …
```

This design solves the classic pain of "AI generating HTML from scratch → slow + off-spec structure".

---

## 🙏 Credits

Data source: [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) — a curated collection of 74 brand `DESIGN.md` specs. Huge thanks to the VoltAgent team.

---

## 📝 License

MIT © 2026 ice-deep-dream

Brand spec content follows the license of the original [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) project. All trademarks belong to their respective owners.
