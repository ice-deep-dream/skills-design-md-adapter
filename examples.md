# design-md-adapter · 使用示例

## 场景 1 · Vue 3 + Element Plus 项目

```
User: 帮我给这个项目挑一个设计规范

AI: (调用 design-md-adapter skill)
    (Step 1) 探测：Vue 3.4 + Element Plus 2.5.6 + Tailwind + TS
    (Step 2) 匹配：识别为「中庸企业友好」，Top 3 候选：
             · Notion (95% 兼容)
             · Cal.com (92%)
             · Intercom (85%)
    (Step 3) 用户选 Notion → 走路线 A
    (Step 4) 生成 design-preview-notion.html
    (Step 5) 用户确认 → 写入 CLAUDE.md + src/styles/theme.css
```

## 场景 2 · 纯 HTML/静态站

```
User: 我要做一个 Ferrari 风格的车展 landing

AI: (调用 design-md-adapter skill)
    (Step 1) 探测：无 package.json，纯静态站
    (Step 2) Ferrari 属"永远走路线 B"品牌，直接跳过匹配矩阵
    (Step 3) 路线 B，推荐栈：无框架 / 纯 HTML + CSS
    (Step 4) 生成 design-preview-ferrari.html
             （包含 accent bar / 全大写 / 零圆角 / Rosso Corsa 红）
    (Step 5) 用户确认 → 只写 CLAUDE.md，不生成 theme.css（因为没有组件库要覆盖）
```

## 场景 3 · React + Antd 5 项目

```
User: 我们在做 SaaS 后台，想套一个专业点的设计

AI: (Step 1) 探测：Next.js 14 + antd 5.14 + Tailwind
    (Step 2) Top 3：Meta / Coinbase / IBM
    (Step 3) 用户选 Meta → 路线 A（Ant 5 的 token API 直接映射）
    (Step 4) 生成 preview + <ConfigProvider theme={{...}}> 代码片段
    (Step 5) 写入 CLAUDE.md + 提示用户在 App.tsx 里包一层 ConfigProvider
```

## 场景 4 · 冲突警告

```
User: 我们项目用 Element Plus，我想套 Apple 的规范

AI: ⚠️ 提示：Apple 属"永远走路线 B"品牌名单。
        原因：SF Pro 字体覆盖不彻底 + 电影级 tile 布局与 el-* 组件冲突。
        Element Plus 的默认圆角、密度也和 Apple 冲突。
        建议：
        A) 改用 Notion（92% 类似的极简风）继续走 Element Plus 路线 A
        B) 移除 Element Plus，走路线 B（shadcn/ui + Radix + Tailwind）
        C) 混合方案：Element Plus 只用在后台，前台用路线 B

        请选择：A / B / C，或坚持原方案（不推荐）
```

## 场景 5 · 已有 CLAUDE.md

```
User: 已经用过一次这个 skill 了，现在想换成另一个规范

AI: (Step 1) 读取现有 CLAUDE.md，识别到旧的 Design System 章节：Notion
    (Step 5 提前) 询问：
        "检测到 CLAUDE.md 里已有 Design System (Notion)。
         想要：
         · replace  替换成新的规范（会备份旧文件）
         · migrate  保留 Notion 作为后台主题，新规范用于前台
         · abort   中止"

    用户选 replace → 备份 CLAUDE.md → 走完整流程 → 新规范覆盖
```
