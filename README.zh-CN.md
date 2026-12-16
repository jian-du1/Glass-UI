# Liquid Glass UI · 液态玻璃界面

**文档：** https://liquidglass.onemorethink.dev · [Türkçe](https://liquidglass.onemorethink.dev/tr) · **中文：** 本文件 · **给 AI 用：** [llms.txt](https://liquidglass.onemorethink.dev/llms.txt)

面向 React 的玻璃组件，用 WebGL2 绘制，交互行为交给 UI SDK。每个组件只做一件事，名字就是它做的事：**按（press）**、**融（merge）**、**滑（travel）**、**流（flow）**、**拖（drag）**、**托（hold）**。复制一个文件，就能得到和 demo 一模一样的效果。MIT 许可。

## 安装

```sh
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/liquid-glass.json
```

或者把 `src/components/liquid-glass/` 整个文件夹复制到你的项目里，命名为 `components/liquid-glass/`。环境要求：React 19、Tailwind CSS v4、`@/` 路径别名。Vue、Svelte、Solid 和 Angular 版本即将推出。

```tsx
import { GlassButton } from '@/components/liquid-glass'

<GlassButton>开始使用</GlassButton>
<GlassButton material="tinted" className="bg-sky-500 text-white">保存</GlassButton>
<GlassButton asChild><Link href="/docs">阅读文档</Link></GlassButton>
```

## 组件一览

每个组件一个动词，互不重叠，一眼就能挑出来。

| 动词 | 组件 | 作用 |
| --- | --- | --- |
| 按 Press | `GlassButton` | 透明或带色的玻璃按钮，指针按下时会鼓起。`asChild` 可以把效果放到你自己的 `<Link>` 上。需要 `@ui-sdk/core` 和 `@ui-sdk/react`。 |
| 融 Merge | `GlassActionButton` | 异步操作按钮：箭头是一颗独立的水滴，按下后融进主体，并在 Deploying… → Deployed ✓ 的整个过程中保持融合。这是整套组件里唯一的果冻效果。 |
| 滑 Travel | `GlassTabs` | 分段控制器，选中的高亮像镜片一样滑过去。附带 `GlassLens`，可套在你自己的 Radix Tabs 上。需要 `@ui-sdk/core` 和 `@ui-sdk/react`。 |
| 流 Flow | `GlassBadge` | 单词徽章，文字像水一样在玻璃里流动。 |
| 拖 Drag | `GlassSlideToConfirm` | 滑动确认条：把玻璃滑块拖到尽头才执行一次操作（Sending… → Sent ✓），提前松手会弹回去。 |
| 托 Hold | `GlassCard` | 磨砂玻璃卡片，托住你的内容，边缘会折射后面滑过的东西。背景在动时用 `live`。 |
| 共 Share | `GlassButtonGroup` | 相关操作共用一块玻璃，横向或纵向排列，可加分隔线和文字。整块玻璃在指针下会鼓起；作为工具栏时只有一个 Tab 停留点，方向键可在各项间移动。需要 `@ui-sdk/core` 和 `@ui-sdk/react`。 |
| 开 Open | `GlassDropdownMenu` | 动作菜单，从按钮或整个 `GlassButtonGroup` 里鼓出一整块玻璃。需要 `@ui-sdk/core` 和 `@ui-sdk/react`。 |
| 展 Unfold | `GlassPopover` | 小面板，从按钮所在位置展开。需要 `@ui-sdk/core` 和 `@ui-sdk/react`。 |
| 长 Grow | `GlassMenu` | 菜单从按钮向任意方向长出，支持子菜单、复选/单选项、分组和快捷键。需要 `@ui-sdk/core` 和 `@ui-sdk/react`。 |
| 升 Rise | `GlassDialog` | 磨砂玻璃面板，在页面变暗等待时升到最上层。支持表单、`inline` 内嵌、控制器任意处打开、`alert` 必答确认。需要 `@ui-sdk/core` 和 `@ui-sdk/react`。 |
| 分 Part | `GlassAccordion` | 一组玻璃块，打开一块时其他块让位：该块移开、圆角变大、高度弹簧式展开（略微超过再回弹），答案从模糊中浮现。支持单开或多开。需要 `@ui-sdk/core` 和 `@ui-sdk/react`。 |
| 临 Arrive | `GlassToaster` | 磨砂玻璃 Toast。页面会向来临之处倾身，Toast 从中升起并荡开波纹；多条叠在最新一条后面，点击展开成列表（顶部有玻璃按钮可收起或少显示），每条可滑动消除。`toast()` 可从任意处调用，支持类型、Promise 和操作按钮。需要 `@ui-sdk/core` 和 `@ui-sdk/react`。 |
| 转 Spin | `GlassDateReel` | 日期时间滚轮，像鼓一样滑动，拨一下会滑行并停到某项；拖过头会拉伸再弹回。每个滚轮都是 UI SDK 日期输入的片段，键盘、打字和表单行为与原生日期字段一致。需要 `@ui-sdk/core` 和 `@ui-sdk/react`。 |
| 翻 Turn | `sweepPage` | 整页翻转，波浪扫过换页：工作完成后页面先朝波浪离开的方向微微倾斜，色带扫过屏幕，下一页出现在后面。可指定色带来向和四种颜色。是个函数，不是组件，不需要额外包。 |
| 滑 Slide | `RangeSlider` | 范围滑块，按住时玻璃药丸会张开成宽镜片并弯折轨道。需要 `@ui-sdk/core` 和 `@ui-sdk/react`。 |
| 拨 Flip | `Switch` | 开关，拨动时旋钮横穿轨道并鼓成透明玻璃。需要 `@ui-sdk/core` 和 `@ui-sdk/react`。 |
| 勾 Tick | `Checkbox` | 复选框，盖着一层透明玻璃（静止时也有）。需要 `@ui-sdk/core` 和 `@ui-sdk/react`。 |
| 寻 Find | `GlassSearch` | 搜索框，能同时在多层里查找：空着时这些层像水滴一样从末端冒出；输入时向下长成结果列表。需要 `@ui-sdk/core` 和 `@ui-sdk/react`。 |
| 打 Type | `GlassInput` | 磨砂玻璃输入框，有内容时清除按钮像水滴一样掐下来，内容清空又融回去；校验失败会抖动并显示提示。需要 `@ui-sdk/core` 和 `@ui-sdk/react`。 |
| 拉 Stretch | `GlassSelect` | 下拉选择，列表从按钮里鼓出一整块玻璃，通过会拉伸再回弹的颈部连接。附带 `GlassPopup`，可用于你自己的菜单/浮层。需要 `@ui-sdk/core` 和 `@ui-sdk/react`。 |

除了标记「需要 …」的组件，其余组件没有 npm 依赖。每个组件都有独立文档页，含在线示例、完整 demo 源码、适合/不适合的场景、props 和安装命令。

## 给 AI 助手

把助手指向 `llms.txt`，或者安装技能：

```sh
npx skills add bilalgursen/liquid-glass
```

技能（`skills/liquid-glass/`）会告诉 AI 该用哪个组件、怎么安装，并要求直接原样复制组件文件，不要重新实现玻璃效果。示例里的文字、数据和链接都可以替换成你自己的。

## 开发

```sh
pnpm install
pnpm dev     # Vite 开发服务器
pnpm build   # 预渲染所有英文和土耳其文页面，生成 llms.txt、Markdown 和 registry
```

仓库布局和规则见 `AGENTS.md`。部署到 Cloudflare Pages（`.output/public`）。

## 赞助

Liquid Glass 免费且采用 MIT 许可，由一个人开发和维护。赞助用来支持新组件、修复和文档的投入。

**金牌**

<a href="https://thriveondev.com/?utm_source=github.com/bilalgursen/liquid-glass"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/sponsors/thriveondev-dark.svg"><img src=".github/sponsors/thriveondev.svg" alt="ThriveOnDev" width="240" height="72"></picture></a>

**个人赞助者**

<a href="https://github.com/f"><img src="https://github.com/f.png?size=96" alt="@f" width="48" height="48"></a>

[成为赞助者](https://github.com/sponsors/bilalgursen) · [你的 Logo 会出现在这里](https://liquidglass.onemorethink.dev/sponsors)

## 许可

MIT —— 参见 `LICENSE`。
