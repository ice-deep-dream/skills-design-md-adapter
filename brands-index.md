# 74 个品牌快速索引

Skill 匹配 DESIGN.md 时使用的**扁平化索引表**，避免每次都读全部 74 个 YAML。所有品牌的 `DESIGN.md` 完整文件位于同目录的 `./design-md/<slug>/DESIGN.md`。

## 表结构

- **slug**：文件夹名，用于路径拼接 `design-md/<slug>/DESIGN.md`
- **name**：品牌显示名
- **cat**：分类（AI / DevTools / Backend / Productivity / Design / Fintech / Ecommerce / Media / Automotive / Retro）
- **canvas**：主背景色
- **primary**：主强调色
- **radius**：按钮默认圆角
- **darkness**：`light` / `dark` / `both`
- **route**：`A` 强推路线 A / `B` 强推路线 B / `either` 都可
- **tag**：一句话气质描述

## 完整索引

| slug | name | cat | canvas | primary | radius | darkness | route | tag |
|------|------|-----|--------|---------|--------|----------|-------|-----|
| airbnb | Airbnb | Ecommerce | #ffffff | #ff385c | 8px | light | either | 暖珊瑚 · 照片驱动 · 圆润 |
| airtable | Airtable | Design | #ffffff | #181d26 | 6px | light | either | 多彩友好 · 结构化数据 |
| apple | Apple | Media | #ffffff | #0066cc | 9999px | light | **B** | 白空间 · SF Pro · 电影感 |
| binance | Binance | Fintech | #181a20 | #fcd535 | 4px | dark | either | 币安黄 · 交易紧迫 |
| bmw | BMW | Automotive | #ffffff | #1c69d4 | 9999px | light | either | 精准德式 |
| bmw-m | BMW M | Automotive | #000000 | #0066b1 | 0px | dark | **B** | M 色赛车 · 零圆角 |
| bugatti | Bugatti | Automotive | #000000 | #ffffff | 0px | dark | **B** | 影黑苦修 |
| cal | Cal.com | Productivity | #ffffff | #111111 | 8px | light | either | 极简中性 |
| claude | Claude | AI | #faf9f5 | #cc785c | 6px | light | either | 暖赭色 · 编辑排版 |
| clay | Clay | Design | #f5efe6 | #e8562b | 9999px | light | either | 有机柔和 |
| clickhouse | ClickHouse | Backend | #0a0a0a | #faff69 | 0px | dark | either | 荧光黄技术 |
| cohere | Cohere | AI | #ffffff | #17171c | 9999px | light | either | 明亮渐变 |
| coinbase | Coinbase | Fintech | #ffffff | #0052ff | 9999px | light | A | 信任蓝 |
| composio | Composio | Backend | #0f0f0f | #0007cd | 6px | dark | either | 现代暗色集成 |
| cursor | Cursor | DevTools | #f7f7f4 | #f54e00 | 8px | both | either | 橙色顺滑 |
| dell-1996 | Dell (1996) | Retro | #ffffff | #e91d2a | 0px | light | **B** | 目录时代 · 复古 |
| elevenlabs | ElevenLabs | AI | #0c0a09 | #f5f5f5 | 8px | dark | either | 声波暗调 |
| expo | Expo | DevTools | #ffffff | #000000 | 8px | light | either | 代码中心 |
| ferrari | Ferrari | Automotive | #181818 | #da291c | 0px | dark | **B** | Rosso Corsa · 零圆角 |
| figma | Figma | Design | #ffffff | #000000 | 9999px | light | either | 多彩玩趣 |
| framer | Framer | Design | #090909 | #ffffff | 9999px | dark | either | 动效优先 |
| hashicorp | HashiCorp | Backend | #000000 | #2b89ff | 2px | dark | either | 企业黑白 |
| hp | HP | Media | #ffffff | #024ad8 | 0px | light | either | 电蓝几何 |
| ibm | IBM | Media | #ffffff | #0f62fe | 0px | light | A | Carbon 企业 |
| intercom | Intercom | Productivity | #f5f1ec | #111111 | 9999px | light | either | 温暖 cream |
| kraken | Kraken | Fintech | #0a0a1a | #7132f5 | 6px | dark | either | 紫色数据密集 |
| lamborghini | Lamborghini | Automotive | #000000 | #d4a940 | 0px | dark | **B** | 黑金教堂 |
| linear.app | Linear | Productivity | #010102 | #5e6ad2 | 8px | dark | A | 极简精准紫 |
| lovable | Lovable | DevTools | #ffffff | #ff5470 | 12px | light | either | 俏皮渐变 |
| mastercard | Mastercard | Fintech | #f5eee0 | #f37421 | 9999px | light | either | 奶油编辑 |
| meta | Meta | Ecommerce | #ffffff | #0064e0 | 6px | light | A | 企业信任蓝 |
| minimax | MiniMax | AI | #0a0a0a | #00ffb2 | 0px | dark | either | 霓虹暗黑 |
| mintlify | Mintlify | Productivity | #ffffff | #0e9f6e | 8px | light | A | 绿调阅读优化 |
| miro | Miro | Design | #ffffff | #ffd02f | 4px | light | either | 明黄无限画布 |
| mistral.ai | Mistral AI | AI | #faf5f5 | #f04e23 | 0px | light | either | 法式极简 |
| mongodb | MongoDB | Backend | #ffffff | #00ed64 | 6px | light | A | 绿叶开发者 |
| nike | Nike | Ecommerce | #ffffff | #111111 | 9999px | light | **B** | 巨大写 Futura |
| nintendo-2001 | Nintendo (2001) | Retro | #8890b8 | #ffa500 | 6px | light | **B** | Y2K 拉丝金属 |
| notion | Notion | Productivity | #ffffff | #5645d4 | 8px | light | A | 温暖衬线 |
| nvidia | NVIDIA | Media | #000000 | #76b900 | 0px | dark | either | 绿黑能量 |
| ollama | Ollama | AI | #ffffff | #0a0a0a | 6px | light | either | 终端单色 |
| opencode.ai | OpenCode | AI | #0d1117 | #58a6ff | 6px | dark | either | 开发暗色 |
| pinterest | Pinterest | Media | #ffffff | #e60023 | 9999px | light | A | 红瀑布流 |
| playstation | PlayStation | Media | #0f1c2e | #00c1e5 | 4px | dark | either | 青色通道 |
| posthog | PostHog | Backend | #1d0f37 | #f9bd2b | 6px | dark | either | 刺猬俏皮 |
| raycast | Raycast | DevTools | #111111 | #ff6363 | 8px | dark | either | 顺滑渐变 |
| renault | Renault | Automotive | #ffffff | #efdf00 | 0px | light | either | 极光渐变 |
| replicate | Replicate | AI | #ffffff | #111111 | 4px | light | either | 代码前置 |
| resend | Resend | Productivity | #000000 | #ffffff | 6px | dark | either | 极简 mono |
| revolut | Revolut | Fintech | #0a0a0a | #0666eb | 9999px | dark | either | 数字银行 |
| runwayml | Runway | AI | #0a0a0a | #ffffff | 9999px | dark | either | 电影节编辑 |
| sanity | Sanity | Backend | #0a0a0a | #ff4d3a | 4px | dark | either | 珊瑚红 CTA |
| sentry | Sentry | Backend | #181225 | #ff45a8 | 4px | dark | either | 粉紫仪表盘 |
| shopify | Shopify | Ecommerce | #0f1614 | #00ff88 | 9999px | dark | either | 霓虹绿电商 |
| slack | Slack | Productivity | #ffffff | #611f69 | 4px | light | either | 紫色协作 |
| spacex | SpaceX | Media | #000000 | #ffffff | 0px | dark | **B** | 极致黑白照片 |
| spotify | Spotify | Media | #121212 | #1ed760 | 9999px | dark | either | 音乐霓虹绿 |
| starbucks | Starbucks | Ecommerce | #f6f0e6 | #00754a | 9999px | light | either | 大地绿奶油 |
| stripe | Stripe | Fintech | #ffffff | #533afd | 9999px | light | either | 招牌紫渐变 |
| superhuman | Superhuman | DevTools | #1b1938 | #c8b8ff | 6px | dark | either | 紫光高端 |
| supabase | Supabase | Backend | #1c1c1c | #3ecf8e | 6px | dark | A | 翡翠开发者 |
| tesla | Tesla | Automotive | #ffffff | #171a20 | 4px | light | either | 极简全屏 |
| theverge | The Verge | Media | #fafaf5 | #8a4dff | 0px | light | **B** | 酸薄荷紫外线 |
| together.ai | Together AI | AI | #f7f7f2 | #3730a3 | 4px | light | either | 蓝图技术 |
| uber | Uber | Media | #ffffff | #000000 | 0px | light | **B** | 城市黑白 |
| vercel | Vercel | DevTools | #ffffff | #171717 | 9999px | light | A | 黑白极简 Geist |
| vodafone | Vodafone | Media | #ffffff | #e60000 | 0px | light | **B** | 巨型大写 |
| voltagent | VoltAgent | AI | #000000 | #10b981 | 4px | dark | either | 翡翠终端 |
| warp | Warp | DevTools | #0a0912 | #6f4bff | 6px | dark | either | 现代终端块 |
| webflow | Webflow | Design | #080a0f | #4353ff | 6px | dark | either | 蓝色可视化 |
| wired | WIRED | Media | #f5f2ed | #0000ee | 0px | light | **B** | 报纸密度衬线 |
| wise | Wise | Fintech | #163300 | #9fe870 | 9999px | dark | either | 亮绿友好 |
| x.ai | xAI | AI | #000000 | #ffffff | 0px | dark | **B** | 极致单色未来 |
| xai | xAI (alias) | AI | #000000 | #ffffff | 0px | dark | **B** | 同 x.ai |
| zapier | Zapier | Productivity | #faf7f5 | #ff4a00 | 9999px | light | either | 暖橙自动化 |

## "永远走路线 B" 品牌（14 个）

以下品牌无论用户用什么组件库，都强制推荐路线 B（自定义栈），否则视觉品牌感严重打折：

`apple` · `bmw-m` · `bugatti` · `dell-1996` · `ferrari` · `lamborghini` · `nike` · `nintendo-2001` · `spacex` · `theverge` · `uber` · `vodafone` · `wired` · `x.ai`

## 快速用法

Skill 匹配时优先读取本索引（一次 IO），只有确定要用某个品牌时才 `Read design-md/<slug>/DESIGN.md` 获取完整 YAML。这样能避免读 74 份文件的巨大开销。
