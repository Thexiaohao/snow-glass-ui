# Snow-Glass UI — Components & Layouts（七大组件与页面布局蓝图）

所有布局默认以 `z-index: 2` 置于点阵（`z-index: 1`）与弥散光场（`z-index: 0`）之上；悬浮顶栏置于 `z-index: 80`。

---

## 1. 悬浮胶囊导航栏 + 弹性主题开关

- **外框**：`position: fixed; top: 18px; left: 50%; transform: translateX(-50%); width: min(calc(100% - 32px), 1180px); height: 78px; border-radius: 9999px; z-index: 80`
- **三列网格**：`display: grid; grid-template-columns: 1fr auto 1fr; align-items: center; gap: 24px; padding: 0 clamp(20px, 4vw, 58px)`
- **左侧 Logo**：`font-size: 22px; font-weight: 900; letter-spacing: 0.18em`
- **居中导航胶囊组**：`gap: 16px`，单项 `padding: 12px 19px; border-radius: 13px; font-size: 14px; font-weight: 800; letter-spacing: 0.04em`
- **右侧操作组**：
  - 账户胶囊：`height: 32px; padding: 0 12px; border-radius: 999px; font-size: 13px; font-weight: 850`；主行动（如“注册”）使用极淡冰蓝玻璃：`color-mix(in srgb, #3b82f6 13%, transparent)`。
  - 可选等宽状态微标（如 FPS / 版本）：`padding: 5px 9px; border-radius: 999px; font-family: var(--font-mono); font-size: 11px; font-weight: 800`。
  - 悬浮主题开关：`width: 58px; height: 34px; border-radius: 999px`，内部 `26px × 26px` 圆形滑块使用弹性贝塞尔曲线 `transition: transform 320ms cubic-bezier(0.22, 1.35, 0.3, 1)`，深色模式下 `transform: translateX(24px)`。
- **动态方向投影**：`.logo, .nav-pill, .auth-button` 挂载 `filter: drop-shadow(var(--header-item-shadow-x) var(--header-item-shadow-y) 3px var(--header-item-shadow-color))`。
- **移动端降级（`pointer: coarse` / `<= 720px`）**：变为全宽贴顶栏（`top: 0; width: 100%; border-radius: 0; height: auto`），通过 `grid-template-rows: auto 0fr` 切换为 `auto 1fr` 实现平滑下拉抽屉。

```html
<header class="site-header glass-panel" aria-label="Primary navigation">
  <a class="logo" href="/">SNOW GLASS</a>
  <nav class="nav-pills" aria-label="Sections">
    <a class="nav-pill glass-pill is-active" href="#overview">概览</a>
    <a class="nav-pill glass-pill" href="#changelog">更新日志</a>
    <a class="nav-pill glass-pill" href="#docs">配置指南</a>
  </nav>
  <div class="header-actions">
    <a class="auth-button glass-pill" href="#auth">登录</a>
    <a class="auth-button auth-primary glass-pill" href="#auth">注册</a>
    <button class="theme-toggle glass-pill" type="button" aria-label="切换深浅色模式">
      <span class="theme-switch-thumb" aria-hidden="true"></span>
    </button>
  </div>
</header>
```

---

## 2. 3D 透视 Hero 舞台

- **容器**：`min-height: 100vh; display: grid; place-items: center; padding: 96px 24px 72px; position: relative`
- **环境柔光圈**：`::before`（`top: 22%; left: 7%`）与 `::after`（`right: 10%; bottom: 14%`），`width: 34vw; max-width: 520px; aspect-ratio: 1; border-radius: 50%; background: color-mix(in srgb, var(--fg) 4%, transparent); filter: blur(60px)`。
- **3D 倾斜文本块**：`transform: perspective(900px) rotateX(var(--tilt-x)) rotateY(var(--tilt-y)) translate3d(var(--move-x), var(--move-y), 0); transition: transform 130ms ease-out`。
- **结构**：英文微眉标（`margin-bottom: 22px`） → 双声部 H1（`.title-strong` + `.title-light`） → 副标题（`margin-top: 24px`） → 底部滚动提示（`position: absolute; bottom: 38px; font-size: 13px`）。
- **滚动离场**：页面滚动超过 `18vh`（`html.has-scrolled`）时，Hero 柔和淡出至 `opacity: 0.62`。

---

## 3. 非对称交错产品展示区（Asymmetric Product Showcase）

- **网格骨架**：`width: min(100%, 1320px); margin: 0 auto; display: grid; grid-template-columns: minmax(330px, 0.86fr) minmax(620px, 1.45fr); gap: clamp(22px, 4vw, 54px); align-items: center;`
  - 交错段将列宽反转为 `minmax(620px, 1.45fr) minmax(330px, 0.86fr)`，保持视觉韵律。
- **左侧玻璃叙事卡**：`padding: clamp(28px, 5vw, 56px); border-radius: 38px`，内含：
  1. 大写英文 Kicker（`letter-spacing: 0.28em`）
  2. 紧字距大标 H3（`clamp(38px, 5vw, 82px)`）
  3. 宽松正文（`line-height: 1.8`）
  4. 能力列表（`.stability-list`：`strong` 英文大写能力名 `13px / 0.16em` + 简明中文解释）或流程列表（`.flow-list`：`grid-template-columns: 96px 1fr`）。
- **右侧产品视窗**：`border: 1px solid var(--line); box-shadow: 0 38px 105px color-mix(in srgb, var(--fg) 15%, transparent)`，叠加 `::after` 边缘微弱渐变暗角，不遮挡真实界面细节。
- **三列特性卡（可选扩展）**：`grid-template-columns: repeat(3, minmax(0, 1fr)); border-radius: 32px`，悬停 `transform: translateY(-10px) rotateX(3deg)`。

---

## 4. 粘性侧栏文档 / 配置中心（Sticky-Rail Docs）

- **双栏布局**：`grid-template-columns: minmax(220px, 280px) minmax(0, 1fr); gap: clamp(22px, 3vw, 36px); align-items: start`
- **左侧粘性目录（`top: 122px`）**：`border-radius: 30px; padding: 22px`，条目带 `34px × 34px` 圆形编号徽章（`01`, `02`），悬停向右微移 `translate3d(4px, 0, 0)`。
- **右侧内容流**：
  - **横向胶囊切换条**：外框 `border-radius: 28px; padding: 14px`，内部横滑轨道 `gap: 10px`，标签 `min-height: 38px; padding: 0 16px; border-radius: 999px`。
  - **参数/文档视图卡**：`border-radius: 30px; padding: 22px`，内部 2 列 Bento 子块（`border-radius: 22px; padding: 18px`），行内参数使用带 1px 顶部内高光的圆角等宽 `<code>` 标签。

---

## 5. 编辑风更新日志（Editorial Changelog）

- **页首**：Kicker（`RELEASE NOTES`）+ 超大粗体版本号/主题标题 + 简短摘要。
- **主玻璃面板**：`border-radius: 34px; padding: clamp(24px, 4vw, 42px)`。
- **版本块分隔**：相邻 `.updates-version` 之间使用 `border-top: 1px solid color-mix(in srgb, var(--fg) 10%, transparent); padding-top: 18px`。
- **版本头部**：左右两端对齐，左侧显示日期 Kicker + 版本标题（`clamp(20px, 2.4vw, 28px)`），右侧显示 `max-width: 520px` 右对齐版本综述。
- **条目网格**：2 列网格（`gap: 14px`），每张 `.updates-item` 为 `border-radius: 24px; padding: 20px; grid-template-columns: auto minmax(0, 1fr)`，左侧 `42px` 圆形序号 `01`、`02`。

---

## 6. 授权 / 商品目录网格（Pricing & License Catalog）

- **左右分栏**：`grid-template-columns: minmax(0, 0.9fr) minmax(0, 1.35fr); gap: 34px`。
- **左侧粘性说明卡**：`position: sticky; top: 122px; border-radius: 34px; padding: 28px`。
- **右侧商品面板**：顶部胶囊分类筛选条（`border-radius: 999px; padding: 10px 14px`）+ 2 列卡片网格（`gap: 18px`）。
- **单卡结构**：`min-height: 260px; border-radius: 30px; padding: 20px`，悬停 `translateY(-4px)`。顶部放置胶囊标签（如 `自动交付`），中部 `20px / 950` 标题，底部左右两端对齐大号价格（`30px / 950 / -0.04em`）与库存弱化文字；售罄状态叠加右上角 `rotate(35deg)` 反色角标。

---

## 7. 玻璃认证卡与极简仪表盘（Auth & Dashboard Bento）

- **居中登录/注册卡**：`width: min(100%, 520px); border-radius: 34px; padding: clamp(24px, 4vw, 34px)`。顶部 `68px × 68px` 圆角方块图标（`radius: 18px`），表单项统一 `border-radius: 16px; min-height: 48px`，自定义 `16px` 单色勾选框（选中时填充 `var(--fg)` 并居中显示 `var(--bg)` 色 `✓`），分割线使用两端透明渐变细线。
- **极简仪表盘 Bento**：主容器 `max-width: 1180px`（带 `214px` 粘性侧栏时 `1360px`），上方 `38px` 圆角欢迎横幅（左操作胶囊 + 右个人档案芯片），下方 4 列 `28px` 圆角统计卡片（`34px` 图标方块 + 弱化标签 + `clamp(24px, 3.2vw, 34px)` 粗体数字）。
