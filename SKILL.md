---
name: web-ui-workflow
description: Combined frontend workflow for building websites and web tools. Use when building, redesigning or reviewing a website, landing page, tool site, dashboard, product UI, or browser-extension popup. Orchestrates direction (design-taste-frontend or frontend-design), design system (ui-ux-pro-max), implementation, and final review (impeccable) in that order, with explicit task boundaries for what each stage may and may not change. Not for backend-only work or desktop Tk interfaces.
---

# 网站 / 工具界面工作流（组合版）

这是把三个已安装技能按各自擅长拼成的一套固定流程，不是“三个都装上、
每次都全用”。流程分五步，按顺序走，前一步没定下来不进下一步，
后一步不许推翻前一步的结论。

三个子技能的分工（一句话版）：

- **design-taste-frontend**：定方向。负责“这个页面应该长什么样”，
  包括从主题里找点子、选方向、定三个旋钮、避开 AI 味默认值。
- **ui-ux-pro-max**：落系统。负责把方向变成可执行的规范：版式模式、
  风格、配色、字体、组件、交互、响应式、图表、无障碍，并存成 MASTER.md。
- **impeccable**：做检查。负责上线前的评审：critique / audit / polish，
  只修细节，不推翻方向和系统。
- 已有的 **frontend-design** 和 design-taste-frontend 是同类（定方向），
  二选一，不要同时用。落地页、营销页优先用 design-taste-frontend；
  要一个独特品牌身份、且简报里品牌信息很具体的页面，用 frontend-design。

## 第 0 步：先定任务边界（不合边界就停，不要硬套流程）

动手前先判断这是什么活，对号入座：

| 任务类型 | 走不走本流程 | 怎么走 |
|---|---|---|
| 网站落地页、营销页、产品页、单页 | 走全流程 | 方向 → 系统 → 实现 → 检查 |
| 工具站产品界面（多步骤流程、仪表盘、设置、列表筛选） | 走全流程，但方向和落地页分开 | 落地页按 Persuade 跑，产品界面按 Operate 跑，两边共用一套配色字体；产品界面方向用 design-taste-frontend 的 app-screens 流程，不要用落地页流程套 |
| 浏览器插件弹窗、小面板 | 走精简版 | 跳过方向阶段（界面太小，方向收益低），直接 ui-ux-pro-max 查组件和交互规范 → impeccable 快速 audit / polish |
| 文档、文章、帮助页 | 走精简版 | 方向按 Read 模式定（结构易懂优先），系统和检查照常 |
| 后端、API、数据库、部署脚本 | 不走 | 本流程只管界面，不要用它指导后端 |
| 桌面原生界面（如 Tk 桌面应用） | 不走全流程，只借思路 | 网页的 CSS、响应式、浏览器截图检查不能直接套用；只能借三条思路：主题清单、禁区清单、评审思路（层级、对比度、点击区、空状态、报错文案） |

如果任务跨了两类（例如一个工具站既有落地页又有产品界面），
按页面拆开走，不要用一套方向、一个 MASTER.md 混着做。

## 第 1 步：定方向（只能用一个方向技能）

1. 先做“主题清单”：列 8–12 条只属于这个客户的东西（名字含义、
   地址街道样子、简报数字、约束、材料颜色、仪式时间、印刷品），
   点子出自这张清单，不出自品类通用想法。
2. 用 design-taste-frontend 的方向抽取定方向：
   ```
   node <direction-skill>/scripts/draw.mjs --sector <行业> --brief "<产品一句话>" --out .taste-skill/<项目>
   ```
   行业从 `--list sectors` 里选最接近的。选定后用 `--direction <方向id>`
   重印完整方案，方向、配色、字体从此钉死。
3. 定三个旋钮（1–10），和 ui-ux-pro-max 后面用的数值保持一致：
   版式变化度、动效强度、视觉密度，默认 8 / 6 / 4；
   信任优先、公共服务类往下调，agency、Awwwards 风格往上调。
4. 方向定下来后要告诉用户一句话：方向是什么、旋钮是多少、
   避开了哪些默认值。用户没点头之前不要进第 2 步——
   方向错了，后面全白做。

本步禁区：不要同时跑 frontend-design 和 design-taste-frontend；
不要在没有主题清单的情况下直接选“看起来顺眼”的版式；
不要用编造的图片、数字、评价当内容。

## 第 2 步：落系统（ui-ux-pro-max，生成 MASTER.md）

1. 按第 1 步的方向和旋钮，生成设计系统：
   ```
   python3 <ui-ux-pro-max>/scripts/search.py "<产品类型> <行业> <关键词>" --design-system -p "<项目名>" --variance <旋钮> --motion <旋钮> --density <旋钮>
   ```
   先读完返回的版式、风格、配色、字体、动效、反模式、检查清单，
   再写代码，不要只挑颜色就动手。
2. 存成项目里的 `design-system/<项目>/MASTER.md`（--persist），
   以后改这个项目先读 MASTER.md，不要重新生成一套新的。
   某个页面要特殊处理时，用 `--page` 生成该页 override，不要直接改 MASTER.md。
   MASTER.md 已存在时默认不覆盖，覆盖前要问用户。
3. 单项缺规范时再单查：风格、配色、字体、图表、交互、无障碍，
   用 `--domain` / `--stack` 查库，技术栈以项目实际用的为准
   （工具站、落地页常用 html-tailwind 或项目实际栈）。
4. 优先级冲突时按这个顺序判：无障碍（对比度、键盘、可访问名称）
   > 触控（44px 点击区、可见反馈、核心操作不只靠悬停）
   > 性能 > 风格 > 版式响应式 > 字体颜色 > 动效 > 表单反馈 > 导航 > 图表。
   好看不能压过“点得到、看得清、键盘能用”。

本步禁区：不要推翻第 1 步的方向和旋钮；不要把库里的风格名、
配色名当成品牌名用；不要在没有 MASTER.md 的情况下凭印象写组件。

## 第 3 步：实现（按系统写代码，不要现编组件）

1. 按 MASTER.md 的 token、组件、交互写代码，不要现编一套新的颜色字体。
2. 技术栈是 Tailwind 时，优先用现成组件库而不是手写每个组件：
   Preline UI（基于 Tailwind 的开源组件库，640+ 组件、220+ 模板，
   MIT，兼容 React / Vue）是当前备选，组件名、用法以其官网为准，
   不要凭记忆编 Preline 的类名和 API；不是 Tailwind 栈时不要硬套它。
3. 写真实内容：真实文案、真实数据、真实图片；没有图片时按
   design-taste-frontend 第 6 步找公开档案图片并署名，不要用灰色占位条、
   编造的数字、假 Logo、假评价充数。缺真实素材时先标记为“需要用户提供”，
   不要替用户编了当真的发出去。
4. 实现时就要满足底线：三档宽度不断版、小字对比度通过、
   点击区够大、键盘焦点可见、动效尊重 reduced motion。

本步禁区：不要在实现阶段换方向、换配色体系；不要为了赶工把
MASTER.md 里的规范偷偷改了而不留记录。

## 第 4 步：检查（impeccable，只修细节，不推翻方向）

1. 先读项目现有 PRODUCT.md / DESIGN.md（没有就说明没有，不要编造），
   再动手改界面之前读 评审技能的 craft-floor 参考（如有）。
2. 按顺序做两项，缺一不可：
   - critique：按启发式打分，列问题和修复优先级；
   - audit：技术体检（无障碍、性能、响应式、边界情况）。
   最后再做一遍 polish 收尾。
3. 检查方法：三档宽度截图都看过，手机上没有截断卡片、溢出标题；
   一次看完、批量修、再看一次，不要改一处截一次图。
4. 检查出方向本身错了（不是细节错），不要在检查里偷换方向：
   回到第 1 步重新定方向，并告诉用户方向要改、为什么要改。

本步禁区：不要在检查阶段换方向、换系统；不要把假证明
（假 Logo、假评价、假数字）留着当真的；不要为了好看删掉实质内容
却不补东西（克制不等于空）。

## 第 5 步：交付前自查（四项都过才算做完）

- [ ] 方向是第 1 步定的那一个，旋钮和 MASTER.md 一致，没有中途偷换。
- [ ] MASTER.md 已存到项目里（或明确说明这次不需要存的原因）。
- [ ] 三档宽度截图都看过，手机不断版，对比度、点击区、键盘焦点都过。
- [ ] 没有编造的事实、价格、承诺、评价、数字；缺的素材已标记为
      “需要用户提供”，没有当真的发出去。

## 常见错误（出现即停下来修流程，不是修页面）

- 两个方向技能同时用，页面一半一个风格 → 回到第 1 步，只留一个。
- 检查阶段推翻方向 → 回到第 1 步重新定，不要在检查里改。
- 没有 MASTER.md 就写组件 → 回到第 2 步先生成系统。
- 冷却、限流、报错时硬闯 → 按各技能自己的保护逻辑停下来，
  不要为了赶工绕过检查和冷却。
- 桌面原生界面硬套网页流程 → 回到第 0 步，只借思路，不套 CSS 和截图检查。
