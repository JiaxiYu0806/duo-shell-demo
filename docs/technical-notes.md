# 技术说明与踩坑记录

**简体中文** | [English](technical-notes.en.md)

这份说明只讨论 Web 壳层本身的实现：首屏判定、安全区、可动态行数的右下角胶囊、按住滑动选择与移动端布局坑。所有数值以 `duo-shell-demo.html` 当前 CSS 为准。

## 1. 先决定“壳层”，再做页面

Duo 的右侧系统控制栏不是普通横屏刘海：它让安全区呈竖条状，且 `safe-area-inset-right` 和 `top` 可能不同时给出。页面应该按安全区独立布局，而不是按屏幕方向写媒体查询。

- 外壳：`body` 固定 `100dvh`、`overflow:hidden`，顶部/左/右用安全区变量做 padding。
- 唯一滚动容器：`.page`，`overflow-y:auto`、`min-height:0`、`overscroll-behavior:contain`。
- 底部导航：普通手机在文档流内横向排列；竖栏模式 `position:fixed` 到右下角。
- `viewport-fit=cover` 必须写在 viewport meta 中，否则 `env(safe-area-inset-*)` 会一直是 0。

## 2. 首帧判定

如果等主脚本加载完再判断，冷启动会先看到一帧普通底栏再跳到右侧。因此检测脚本必须放在 `<head>` 的 CSS 之前，直接给 `<html>` 加类。

当前规则（任一命中即 `safe-rail`）：

```js
var rail = right >= 60 || top >= 70 ||
  (/iPhone|iPod/i.test(navigator.userAgent) && devicePixelRatio >= 2.5 &&
   dimsOk(screen.width, screen.height) || dimsOk(innerWidth, innerHeight));
```

`dimsOk(w, h)` 覆盖：

- `max(w,h) <= 720 && min(w,h) >= 300`（外屏，如 466×678）；
- `min(w,h) >= 600 && max(w,h) <= 900`（内屏，如 669×867）。

不要用 `navigator.standalone` 做唯一判断，它在不同系统/调试环境里不稳定。

窗口 `resize`、`orientationchange`、`pageshow`、`visibilitychange` 时重新检测；桌面演示按钮则临时加 `demo-duo` 类并重跑检测。

## 3. 安全区与布局

```css
html.safe-rail { --safe-right: max(env(safe-area-inset-right, 0px), 72px); }
html.safe-rail body { padding-right: 0; }
html.safe-rail .app-header { padding-right: calc(12px + var(--safe-right)); }
html.safe-rail .page { padding-right: calc(14px + var(--safe-right)); }
```

注意点：

- 不要给 `body` 再套固定宽度或 `transform`，否则内部 `position:fixed` 的坐标会变。
- 不要只改 `.page` 的右内边距而忘了 `.app-header`；头部也会压到右栏。
- 胶囊位置由两个变量驱动：`--rail-pill-right` 与 `--rail-pill-w`。按实际设备量出上方状态胶囊的中心再算 `right = pillRight + (pillWidth - 60) / 2`，不要用早期的旧尺寸直接对齐。
- 内容被压窄后会出现拥挤：模板用 `@container page (max-width: 340px)` 收紧 hero 与卡片字号。用容器查询而不是仅靠视口媒体查询，因为宽度变化来自右侧 padding。

## 4. 多行胶囊的结构（行数由功能键数量决定）

默认示例是 4 行：3 个页面键 + 刷新（`order:5`）。胶囊没有写死的行数——`.bottom-nav` 是竖向 flex 容器，高度随 `.nav-item` 数量自动撑开。

- 布局盒宽约 60px；按钮尺寸约 48×46；`bottom: calc(14px + var(--safe-bottom))`。
- 静止视觉态用 `::before` 的 `transform: scale(.7667, .9136)` 收细，布局盒不缩放。
- 触摸/拖动时 `::before` 回到 `scale(1)`，按钮标签立即出现。
- 刷新是胶囊最末行的独立动作键（`data-noswipe="true"`），点击调用带 `_r=` 时间戳的刷新；**不参与**滑动选择。
- 视觉玻璃只加在 `::before` / `.rail-thumb` 上，**不要**把 `backdrop-filter` 直接加在 `.bottom-nav` 本体：它会建立 fixed 子元素的包含块，导致 fixed 元素定位基准改变。

### 增加任意功能键

不需要改 CSS。在 `<nav class="bottom-nav">` 里加一个按钮、在 `#page` 里加对应的 `<section>`：

```html
<button type="button" class="nav-item" data-page="saved">
  <svg viewBox="0 0 24 24" aria-hidden="true">…</svg>
  <span class="nav-label-full">Saved</span>
  <span class="nav-label-short">Saved</span>
</button>

<section data-page="saved"><!-- page content --></section>
```

- `railItems()` 取所有 `.nav-item:not([data-noswipe])`，所以新按钮自动进入滑动选择；
- `railMetrics()` 每次都用 `getBoundingClientRect()` 读取当前按钮位置，胶囊变高/滑动命中/指示块都会自动重算；
- 动作键（不参与滑动）加 `data-noswipe="true"`；只有这一类需要额外处理 click；
- 模板「我的」页的 **增加功能键 / 移除功能键** 按钮会动态插入/删除带 `data-page` 的按钮与 section，可直接验证 4→7→4 行。当前 nav 高 `453–664`，7 行时 `306–664`。
- 行数没有硬编码上限，但高度受屏幕限制；实际使用建议 ≤8 行，或自行加紧凑/滚动规则。

颜色基线（模板当前最终值）：

```css
background: rgba(255,255,255,.10);        /* 触摸时 .12 */
backdrop-filter: blur(20px) saturate(80%);
border: 1px solid rgba(255,255,255,.62);
```

配中性内高光、底部内阴影、极细中性外圈与黑色/深灰图标。不要混入蓝色/彩色填充或光晕；如果背景是深色，改 `--capsule-ink*`，玻璃本身保持透明。

## 5. 从普通底栏切到竖排胶囊

`html.safe-rail .bottom-nav` 的核心变化：

- `position: fixed; right: ...; bottom: ...; width: 60px; flex-direction: column; gap: 3px;`
- 圆角 `29px`；`touch-action:none`；`user-select:none`；
- 文字：静止只显示图标，触摸/拖动时显示 2 字短标签（`nav-label-short`）；
- 高亮：静止是 42×44 的椭圆，拖动时放大成 70–74 的圆球；
- 标签显示使用 `opacity 0s; transition-delay:0s !important`，不要默认加错峰延迟，否则反馈变慢。

普通底栏模式下模板用同一套 `initRailDock()` 处理横向滑动；Duo 下由 `flexDirection === 'column'` 自动选 Y 轴。

## 6. 滑动手势

1. `pointerdown` 时排除 `.nav-item[data-noswipe]`（如刷新）；对页面键调用 `setPointerCapture()`，记录起点。
2. `pointermove` 中根据**实时** `getBoundingClientRect()` 计算每个键中心，用最近中心确定 hot 项；不要写死像素坐标。
3. 用 `requestAnimationFrame` 做指数平滑跟手 + 速度驱动的 `scale` 形变（约 ±15%），配合边界橡皮筋 `b = (1 - 1/(x*0.55/d + 1)) * d`。
4. `pointerup` 以松手坐标决定目标键；弹簧参数约 `K=360, C=26`（轻过冲后磁吸）。
5. `pointerdown` 里 `preventDefault()`；松手后 450ms 内用捕获阶段 `click` 抑制旧 click，避免“滑到新键但旧键也触发”。
6. 支持 `prefers-reduced-motion`：跳过 rAF 动画，直接落位，但选中逻辑不变。
7. `pointercancel` 只复位，不触发页面切换。

### 调试滑动的常见误判

- 先确认截图不是登录页/空白页；否则所有 rect 都是 0。
- 胶囊变高会改变可滑动区域；每次改布局后重新量目标中心（用 DOM API，别用旧坐标）。
- 只测“点击”不够：要同时断言几何 rect、高亮尺寸/颜色、滑动后 active 页面、刷新是否被排除。
- 浏览器模拟的 `Input.dispatchMouseEvent` 可触发 Pointer Events；滚动或缩放后要重新读取坐标。

## 7. `@property` 与动画

椭圆高亮要同时做 X/Y 双轴缩放：

```css
transform: translate3d(var(--thumb-x), var(--thumb-y), 0)
  scale(calc(var(--thumb-sx,1) * var(--thumb-ex,1)), calc(var(--thumb-sy,1) * var(--thumb-ey,1)));
```

用 `@property --thumb-ex { syntax:'<number>'; inherits:false; initial-value:1 }`（`--thumb-ey` 同理），才能给自定义属性做渐变过渡；否则静止椭圆变圆球会瞬跳。

动画注意：

- 只动 `transform` / `opacity` / CSS 变量，不动 width/height/top/left；
- 胶囊展开约 `.44s`、收回 `.5s`；减少动态效果时全部关闭；
- 不要用太猛的缓动（如 `1.38`），否则 0.13s 就已到位，看起来像没动画。

## 8. 已知坑速查

| 坑 | 处理 |
| --- | --- |
| 只判断 `safe-area-inset-right` | 真机可能只给顶部 82px 或 env=0，需要三条件兜底 + 延迟重检 |
| 底部 `backdrop-filter` 让 fixed 子元素相对它定位 | 玻璃效果放 `::before`，底栏本体不加 `backdrop-filter` |
| 用 `transform: scale()` 缩放整个底栏 | 只缩放 `::before` 视觉层；布局盒和命中坐标不动 |
| 拖动目标用旧坐标 | 每次从 `getBoundingClientRect()` 实时算；布局变化后重跑测试 |
| 滑到新键又触发了旧键点击 | `preventDefault` + 指针捕获 + 450ms click 抑制 |
| 触摸后标签有延迟 | 立即显示：`opacity:0s; transition-delay:0s !important` |
| 页面不能滚动 | 固定视口 `body overflow:hidden` 时，滚动必须交给 `.page` 且 `min-height:0` |
| 误把普通手机也切到竖栏 | 用 iPhone+DPR+尺寸或 `env()` 三条件；390×844 普通 iPhone（top=59）不应命中 |
| 旧测试断言与布局不一致 | 几何、颜色、行为三件套同时断言；按最终形态更新数值 |

## 9. 接入检查清单

- [ ] viewport `viewport-fit=cover`，首屏检测在 CSS 前
- [ ] 安全区四边独立处理；右侧 72px 兜底；头部与内容都避开右栏
- [ ] 普通 390 手机保持底部横栏；iPhone 非 Duo 不误触发
- [ ] 胶囊与上方系统胶囊水平对齐（用实机或准确 mock 量中心，±1px）
- [ ] 静止/拖动尺寸、椭圆/圆球、标签即时显示
- [ ] 刷新是最末行独立动作键，点击带 `_r=`，不参与滑动
- [ ] 动态加/减一个 `data-page` 按钮后，胶囊高度、active 状态和滑动命中仍正确
- [ ] 手指滑到不同键：高亮实时跟手、松手生效、无旧 click
- [ ] `prefers-reduced-motion` 下仍能点击/切换
- [ ] 改完布局后重新跑几何 + 行为检查；真机用调试信息核对 `env()`

## 10. 模拟验证记录

以下为在 Chromium 设备模拟下对模板的检查值（DOM px，非真机）：

| 场景 | 结果 |
| --- | --- |
| 390×844 普通手机 | `safe-rail=false`，底栏横排，nav `0–390 × 777–844` |
| 466×678，env 全 0，iPhone UA/DPR3 | `safe-rail=true`，nav `388–448 × 453–664`，4 行 |
| 同上，点 3 次「增加功能键」 | 7 行，nav `306–664`；移除 3 个示例后回到 4 行 `453–664` |
| 同尺寸从首页滑到「我的」 | `profile` 页面可见、`#navProfile` active、thumb 目标位置 105px |
| 390×844 桌面点「模拟 Duo」 | `safe-rail=true`，胶囊竖排，`.demo-pill` 显示 |

真机请打开「调试信息」确认 `env()` 数值后再按需调整 `--rail-pill-right` / `--rail-pill-w`。
