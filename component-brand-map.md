# 组件库 × DESIGN.md 兼容矩阵

本文件是 `design-md-adapter` skill 的**预置知识库**，用来快速为用户的组件库匹配最合适的 DESIGN.md。

## 快速匹配算法

```
输入：component-lib (探测到的组件库)
输出：Top 3 兼容的 DESIGN.md brand + 兼容度百分比

匹配得分 = 40% × 圆角匹配度
        + 25% × 色调兼容度
        + 20% × 字体兼容度
        + 15% × 装饰系统兼容度
```

## 各组件库的"默认气质"档案

| 组件库 | 默认圆角 | 默认主色 | 字体倾向 | 密度 | 气质 |
|-------|--------|---------|---------|------|------|
| Element Plus | 4px | #409eff (蓝) | 系统字 | 中等 | 中庸、企业友好 |
| Element UI (v2) | 4px | #409eff | 系统字 | 中等 | 老派 |
| Arco Vue/React | 2–4px | #165dff | Roboto/系统字 | 紧凑 | 现代科技 |
| Ant Design v5 | 6px | #1677ff | -apple-system | 中等 | 企业默认 |
| Ant Design v4 | 2px | #1890ff | 系统字 | 中等 | 老 antd |
| Semi Design | 6px | #0064fa | Inter | 中等 | 抖音友好 |
| Naive UI | 3px | #18a058 (绿) | 系统字 | 紧凑 | 现代轻量 |
| Vuetify | 4px | #1976d2 | Roboto | 中等 | Material Design |
| MUI (Material) | 4px | #1976d2 | Roboto | 中等 | Material Design |
| Chakra UI | 6px | #319795 | Inter | 舒适 | 现代活泼 |
| shadcn/ui | 6px (变量) | 用户自定 | Inter (默认) | 中等 | **完全可定制** |
| Radix UI (headless) | 无 | 无 | 无 | 无 | **零默认** |

## 兼容矩阵：组件库 → Top 3 推荐品牌

### Element Plus / Element UI
| Rank | Brand | 兼容度 | 理由 |
|------|-------|-------|------|
| 1 | **Notion** | 95% | 8px 圆角、白底、柔和紫，几乎无需覆盖 |
| 2 | **Cal.com** | 92% | 极简黑白、中性、Inter 类字体 |
| 3 | **Intercom** | 85% | 温暖 cream + pill 按钮，需要少量覆盖 |
| ⚠️ Ferrari / Bugatti / Nike | <30% | 圆角/字重/大写差异过大，不推荐走路线 A |

### Arco Design (Vue/React)
| Rank | Brand | 兼容度 | 理由 |
|------|-------|-------|------|
| 1 | **Linear** | 92% | 深色 + 精致紫 + 8px 圆角，与 Arco 现代气质高度契合 |
| 2 | **Stripe** | 85% | 都偏"现代科技"，Stripe 渐变需要额外处理 |
| 3 | **Cursor** | 88% | 深色开发者工具风，Arco 暗色主题完美承接 |

### Ant Design v5
| Rank | Brand | 兼容度 | 理由 |
|------|-------|-------|------|
| 1 | **Meta** | 90% | 企业蓝白 + 6px 圆角，Ant 5 token API 直接映射 |
| 2 | **Coinbase** | 88% | 都是企业级信任蓝调 |
| 3 | **IBM** | 82% | Carbon 气质与 Ant 都是企业规范派 |

### Semi Design
| Rank | Brand | 兼容度 | 理由 |
|------|-------|-------|------|
| 1 | **Airbnb** | 88% | 圆润友好，Semi 暖珊瑚气质相近 |
| 2 | **Figma** | 85% | 多彩活泼，Semi 支持得很好 |
| 3 | **Airtable** | 80% | 结构化数据 + 多色 |

### Naive UI
| Rank | Brand | 兼容度 | 理由 |
|------|-------|-------|------|
| 1 | **Supabase** | 90% | 暗绿开发者气质 |
| 2 | **Linear** | 88% | 极简深色 |
| 3 | **Vercel** | 82% | 黑白极简 |

### Vuetify / MUI
| Rank | Brand | 兼容度 | 理由 |
|------|-------|-------|------|
| 1 | **Meta** | 85% | Material 风格默认蓝 |
| 2 | **Google 系品牌**（若加入） | —— | Material 原生 |
| 3 | **HP** | 78% | 电蓝 + 中等圆角 |

### Chakra UI
| Rank | Brand | 兼容度 | 理由 |
|------|-------|-------|------|
| 1 | **Airbnb** | 90% | 圆润 + 温暖 |
| 2 | **Zapier** | 88% | 橙色友好活力 |
| 3 | **Wise** | 82% | 亮绿 + 圆润 |

### shadcn/ui + Radix / Reka UI
> ⭐ **shadcn 是万金油**：token 系统 100% 可定制，**所有 73 个品牌都可以适配**。  
> 因此不给"Top 3"，而是给"路线 B 首选栈"提示。

## 无组件库 → 直接走路线 B

如果 `detect` 结果是 `none`，**不做兼容度评估**，直接推荐：

```
Vue 项目 → Reka UI + Tailwind + shadcn-vue
React 项目 → Radix UI + Tailwind + shadcn/ui
纯 HTML → 无需库，直接按 DESIGN.md 写
```

然后让用户从 73 个品牌里**自由选择**（因为路线 B 下没有兼容性约束）。

## "永远走路线 B"的品牌黑名单

以下品牌**无论**用户用什么组件库，都**强制推荐走路线 B**，因为它们的规范与任何主流组件库都严重冲突：

- **Apple** — pill 全圆角 + SF Pro，Element/Ant 覆盖不彻底
- **Nike** — 巨大写 Futura + 全屏摄影
- **SpaceX** — 全屏黑白照片 + 零 UI 装饰
- **Ferrari / Bugatti / Lamborghini** — 零圆角 + 大写字距 + 私有字体
- **Vodafone** — 巨型大写 + 品牌色带
- **Dell1996 / Nintendo2001** — 复古专题，完全反主流
- **The Verge / WIRED** — 编辑级衬线 + 报纸密度

对上述品牌，即便探测到组件库也应给用户一个警告：
> "你选的是 Ferrari。这个品牌的规范与你项目里的 Element Plus 冲突严重。建议走路线 B（shadcn 拷贝模板），否则视觉品牌感会打折扣。仍然坚持走路线 A？"

## 兼容度阈值

| 兼容度 | 建议 |
|-------|------|
| ≥ 85% | ✅ 强推路线 A，几乎零成本 |
| 70–85% | ✅ 路线 A 可行，需要覆盖 5-10 个变量 |
| 50–70% | ⚠️ 可路线 A，但关键组件（Button/Card）建议重写 |
| 30–50% | ❌ 不推荐路线 A，改走路线 B |
| < 30% | ❌ 强制路线 B |
