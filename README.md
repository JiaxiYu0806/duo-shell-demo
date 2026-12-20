# iPhone Duo 右侧胶囊壳层适配

**简体中文** | [English](README.en.md)

一个**零依赖、单文件**的前端壳层示例：在 iPhone Duo 上避开右侧系统控制栏，把底部导航收成右下角的竖向胶囊，并支持按住上下滑动选择。胶囊**不写死行数**：导航里有几个功能键，就有几行。普通手机保持底部横栏。

> 本项目为非 Apple 官方的技术分享，与 Apple 无关联。iPhone、Apple 是 Apple Inc. 的商标。原创声明见 [NOTICE.md](NOTICE.md)。

![iPhone Duo 466×678 预览](screenshots/02-duo-466x678-env0.png)

更多截图：[普通手机 390×844](screenshots/01-normal-390x844.png)、[Duo 触摸展开态](screenshots/03-duo-466x678-touch.png)、[Duo top=82 姿态](screenshots/04-duo-466x678-top82.png)、[动态增加到 7 行](screenshots/05-duo-466x678-seven-rows.png)、[英文界面](screenshots/06-duo-466x678-en.png)。

## 特点

- **首帧判定**：在样式和主脚本之前判断是否为 Duo 竖栏模式，避免先闪一下普通底栏。
- **安全区**：用 `viewport-fit=cover` + `env(safe-area-inset-*)`，单独处理四边安全区，右侧不足时用 72px 兜底。
- **右下角竖向胶囊**：默认示例是三个页面键 + 刷新（4 行），圆角、半透明毛玻璃、细边与高光。
- **任意数量功能键**：胶囊行数由 `.nav-item` 数量自动决定；在「我的」页可点「增加功能键 / 移除功能键」直接验证（4→7→4 行，高度与滑动命中自动更新）。
- **按住滑动选择**：Pointer Events + 指针捕获，跟手、速度形变、磁吸回弹、边界橡皮筋，松手所在键生效。
- **普通手机回退**：非 Duo 设备仍使用横向底栏，不受影响。
- **可调试**：内置桌面“模拟 Duo”按钮与 `env()` 读数，方便在桌面检查布局。
- **无构建、无第三方依赖**：一个 HTML 文件直接打开即可运行。

## 文件

| 文件 | 说明 |
| --- | --- |
| [duo-shell-demo.html](duo-shell-demo.html) | 完整单文件模板（HTML + CSS + JS） |
| [duo-shell-demo.en.html](duo-shell-demo.en.html) | 同一模板的英文 UI 版本 |
| [README.en.md](README.en.md) | English README |
| [docs/technical-notes.md](docs/technical-notes.md) | 检测规则、布局参数、滑动手势、常见坑与接入清单 |
| [docs/technical-notes.en.md](docs/technical-notes.en.md) | Technical notes in English |
| [screenshots/](screenshots/) | 用模板本身截取的干净预览图 |
| [NOTICE.md](NOTICE.md) | 原创声明与商标说明 |
| [LICENSE](LICENSE) | MIT License |

## 快速预览

1. 直接双击打开 `duo-shell-demo.html`（`file://` 即可）；英文界面打开 `duo-shell-demo.en.html`。
2. 普通桌面浏览器会看到普通底部横栏；进入「我的」页，点击 **模拟 Duo（桌面预览）**，会临时加 84px 右安全区并切到右下角胶囊。
3. 打开浏览器开发者工具的设备模拟：
   - **Duo 外屏**：466 × 678，DPR 3，移动 UA，安全区全 0 或 right=84；
   - **Duo 另一种姿态**：safe-area top=82；
   - **普通手机**：390 × 844，应仍为底部横栏。
4. 页面里的「调试信息」实时显示 `safe-area-inset-*`、视口尺寸、DPR、UA 与当前模式。

## 它是怎么判断的

`<head>` 里的 `__duoRailDetect()` 在首帧做三路判断，任一命中即给 `<html>` 加 `safe-rail`：

1. `env(safe-area-inset-right) >= 60px`（右侧竖排控制栏，实测常见 84px）；
2. `env(safe-area-inset-top) >= 70px`（只给顶部安全区的姿态，常见 82px）；
3. iPhone + `devicePixelRatio >= 2.5` + 屏幕/视口尺寸兜底（外屏约 466×678，内屏约 669×867），用于 `env()` 暂时读 0 的情况。

普通 iPhone 390×844、桌面与其他尺寸手机不会命中。检测还会在 `resize`、`orientationchange`、`pageshow` 和 `visibilitychange` 时重跑。

## 接入步骤

1. **viewport**：使用 `viewport-fit=cover`；若要禁整页缩放，模板里有对应的 `maximum-scale=1, user-scalable=no` 与手势拦截，可按业务取舍。
2. **首屏检测**：把 `<head>` 中的检测脚本放在 CSS 与主脚本之前（模板第 1 节）。
3. **壳层 CSS**：复制 `:root` 安全区变量、`body` / `.app` / `.page` 的固定视口布局，以及 `html.safe-rail` 下的安全区与胶囊样式（模板第 2、3 节）。
4. **导航 HTML 与滑动 JS**：保留 `.bottom-nav`、各 `.nav-item`、`.nav-refresh`、`.nav-label-full/short` 结构；复制 `initRailDock()`、`railMetrics()` 等函数（模板第 5 节）。页面键加 `data-page="..."`，动作键加 `data-noswipe="true"`。
5. **可选**：桌面预览与调试信息（模板第 6 节）可以整段删除。

更细的参数含义、覆盖顺序与踩坑请看 [docs/technical-notes.md](docs/technical-notes.md)。

## 模板中的关键参数

最终生效的是 D2 细短静止 + 触摸展开；默认示例为 3 个页面键 + 刷新。以模板当前 CSS 为准：

- 竖栏模式右侧保底 72px；内容与头部用 `calc(... + var(--safe-right))` 避开右栏；
- 胶囊布局盒宽 60px，每个按钮 48×46；默认 4 项时用 `::before` 的 `scale(.7667, .9136)` 收成约 46×190 的视觉胶囊，触摸/拖动时回满；增加/减少按钮时高度随内容自适应；
- 静止高亮约 42×44 椭圆，拖动时放大成约 70–74px 的圆球；
- 胶囊玻璃约 10% 白 + `blur(20px) saturate(80%)` + 中性细边/内高光；高亮/图标/文字都使用中性墨色；
- 刷新是胶囊最末行的独立动作键，`order: 5`、`data-noswipe="true"`；滑动选择作用于所有 `[data-page]` 页面键，跳过带 `data-noswipe` 的动作键；
- 拖动动画用 `requestAnimationFrame`，只写 `transform` 与 CSS 变量，不触发布局重排；
- `prefers-reduced-motion: reduce` 时关闭果冻、光晕、涟漪和弹跳，但保留位置与选中逻辑。

## 已做的模拟验证

用 Chromium 设备模拟（DOM 像素）对模板做过以下检查：

- 390×844 普通手机：`safe-rail=false`，底栏横向，区域 `0–390 × 777–844`；
- 466×678、安全区全 0、iPhone UA + DPR 3：`safe-rail=true`，胶囊 `388–448 × 453–664`，刷新键在胶囊底部 `394–442 × 609–655`；
- 在 Duo 胶囊上从「首页」拖到「我的」：页面切到个人设置、`#navProfile` 为 active、`rail-thumb` 落在目标位置（105px）；
- 桌面 390×844 点击「模拟 Duo」：`safe-rail` 切换为 true，显示示意状态胶囊。
- 动态行数：默认 4 行时 nav `453–664`；点 3 次「增加功能键」后变为 7 行、nav `306–664`，再把 3 个示例全部移除后回到 4 行、nav `453–664`。

### 增加 / 移除一个功能键

不需要改 CSS。页面键只需要一个按钮和对应的 `section`：

```html
<!-- 放在 <nav class="bottom-nav"> 内；带 data-page 就自动进入滑动选择 -->
<button type="button" class="nav-item" data-page="saved">
  <svg ...></svg>
  <span class="nav-label-full">Saved</span>
  <span class="nav-label-short">Saved</span>
</button>

<!-- 放在 <main class="page" id="page"> 内 -->
<section data-page="saved"><!-- 你的页面内容 --></section>
```

胶囊用 flex 竖向排列，高度由子项撑开；`railMetrics()` 每次都用 `getBoundingClientRect()` 读取当前按钮位置，所以增删后滑动命中、指示块、选中态会自动重算。只做动作的键（如刷新）加 `data-noswipe="true"`。

**注意**：以上是 Chromium 模拟结果，不是所有真机/系统版本的保证；真机请打开调试信息核对实际 `env()` 与尺寸。

## 已知限制

- 仅覆盖 `html.safe-rail` 的 Web 壳层方案；未包含原生 App 实现。
- Duo 的安全区在不同姿态/系统版本下会变化，不要写死 84px 或 72px 以外的假值；以真机 `env()` 为准。
- 若页面已有自己的固定底栏、容器 transform 或 `backdrop-filter`，接入时需按技术说明逐项排查。
- 桌面“模拟 Duo”只用于布局预览，真机不需要 `.demo-pill` 示意胶囊。
- 胶囊行数没有硬编码上限，但高度会随数量增长；受手机屏幕高度约束，实际使用建议控制在 8 行内（或自行加滚动/紧凑规则）。

## License

代码与文档采用 [MIT License](LICENSE)。作者：YuJiaxi。转载请注明出处并保留 [NOTICE.md](NOTICE.md)。
