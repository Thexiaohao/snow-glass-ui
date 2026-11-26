# Snow-Glass UI — Tokens & Surfaces（设计令牌、四层氛围背景与三阶玻璃材质）

本文档提供可直接复用的 CSS 令牌、四层氛围背景、三阶高光玻璃材质及字体阶梯规范。

---

## 1. 双主题 CSS 变量系统（Light / Dark）

```css
:root {
  color-scheme: light;

  /* 无彩色高反差骨架 */
  --bg: #ffffff;
  --fg: #070707;
  --muted: rgba(7, 7, 7, 0.58);
  --line: rgba(7, 7, 7, 0.08);
  --dot: rgba(7, 7, 7, 0.34);

  /* 氛围光场与点阵状态（由 JS 或路由状态驱动） */
  --grid-x: 0px;
  --grid-y: 0px;
  --grid-opacity: 1;
  --diagonal-opacity: 0;
  --refraction-opacity: 0.54; /* 展示页 0.54，功能子页可升至 0.72 */

  /* 五色极光弥散光球 */
  --refraction-cyan: rgba(71, 169, 255, 0.20);
  --refraction-violet: rgba(153, 111, 255, 0.18);
  --refraction-pink: rgba(255, 108, 174, 0.17);
  --refraction-mint: rgba(83, 221, 184, 0.15);
  --refraction-warm: rgba(255, 192, 98, 0.14);

  /* 玻璃材质斜角与内高光 */
  --glass-highlight: rgba(255, 255, 255, 0.80);
  --glass-shadow: rgba(0, 0, 0, 0.16);
  --glass-inner: rgba(255, 255, 255, 0.08);
  --glass-edge-shade: rgba(0, 0, 0, 0.18);

  /* 交互控件玻璃 */
  --control-glass-bg: rgba(255, 255, 255, 0.08);
  --control-glass-highlight: rgba(255, 255, 255, 0.78);
  --control-glass-shade: rgba(0, 0, 0, 0.16);
  --control-glass-shadow: rgba(0, 0, 0, 0.055);

  /* 导航动态投影（随鼠标位移微调） */
  --header-item-shadow-x: 0px;
  --header-item-shadow-y: 25px;
  --header-item-shadow-color: rgba(0, 0, 0, 0.08);

  /* 3D 视差倾斜变量 */
  --tilt-x: 0deg;
  --tilt-y: 0deg;
  --move-x: 0px;
  --move-y: 0px;

  /* 字体栈 */
  --font-main: "HarmonyOS Sans SC", "MiSans", "PingFang SC", "Plus Jakarta Sans", "Inter", ui-sans-serif, system-ui, -apple-system, sans-serif;
  --font-display: "HarmonyOS Sans SC", "MiSans", "Outfit", "Plus Jakarta Sans", "Inter", ui-sans-serif, system-ui, sans-serif;
  --font-mono: "JetBrains Mono", "SFMono-Regular", Menlo, Consolas, monospace;
}

html[data-theme="dark"] {
  color-scheme: dark;

  --bg: #050505;
  --fg: #ffffff;
  --muted: rgba(255, 255, 255, 0.62);
  --line: rgba(255, 255, 255, 0.12);
  --dot: rgba(255, 255, 255, 0.34);

  --refraction-opacity: 0.46; /* 子页可升至 0.56 */
  --refraction-cyan: rgba(72, 178, 255, 0.22);
  --refraction-violet: rgba(158, 120, 255, 0.21);
  --refraction-pink: rgba(255, 116, 184, 0.19);
  --refraction-mint: rgba(80, 224, 190, 0.17);
  --refraction-warm: rgba(255, 194, 105, 0.16);

  --glass-highlight: rgba(255, 255, 255, 0.80);
  --glass-shadow: rgba(255, 255, 255, 0.14);
  --glass-inner: rgba(255, 255, 255, 0.07);
  --glass-edge-shade: rgba(0, 0, 0, 0.42);

  --control-glass-bg: rgba(255, 255, 255, 0.06);
  --control-glass-highlight: rgba(255, 255, 255, 0.72);
  --control-glass-shade: rgba(0, 0, 0, 0.42);
  --control-glass-shadow: rgba(255, 255, 255, 0.045);

  /* 深色模式下导航文字/胶囊投影反转为微弱白雾光晕 */
  --header-item-shadow-color: rgba(255, 255, 255, 0.22);
}

/* 深浅主题切换时的 500ms 同步过渡（切换时由 JS 临时挂载，520ms 后移除） */
html.theme-changing *,
html.theme-changing *::before,
html.theme-changing *::after {
  transition:
    background-color 500ms ease,
    background 500ms ease,
    border-color 500ms ease,
    color 500ms ease,
    box-shadow 500ms ease,
    fill 500ms ease,
    opacity 500ms ease,
    filter 500ms ease,
    text-shadow 500ms ease,
    backdrop-filter 500ms ease;
}
```

---

## 2. 四层氛围背景系统（Atmospheric Canvas）

### Layer 0：五色极光弥散光场（`body::after`）

```css
body {
  min-height: 100vh;
  margin: 0;
  overflow-x: hidden;
  background-color: var(--bg);
  color: var(--fg);
  font-family: var(--font-main);
  transition: background-color 500ms ease, color 500ms ease;
}

body::after {
  content: "";
  position: fixed;
  inset: -18vh -14vw;
  z-index: 0;
  pointer-events: none;
  opacity: var(--refraction-opacity);
  background:
    radial-gradient(circle, var(--refraction-cyan) 0 22%, transparent 54%),
    radial-gradient(circle, var(--refraction-pink) 0 20%, transparent 52%),
    radial-gradient(circle, var(--refraction-violet) 0 22%, transparent 56%),
    radial-gradient(circle, var(--refraction-mint) 0 18%, transparent 50%),
    radial-gradient(circle, var(--refraction-warm) 0 20%, transparent 54%);
  background-size: 42vmax 42vmax, 38vmax 38vmax, 46vmax 46vmax, 34vmax 34vmax, 50vmax 50vmax;
  background-position: 8% 14%, 84% 8%, 78% 78%, 18% 82%, 46% 42%;
  background-repeat: no-repeat;
  filter: blur(88px) saturate(118%);
  transform: translate3d(0, 0, 0) scale(1.05);
  animation: refraction-orbs 18s cubic-bezier(0.45, 0, 0.2, 1) infinite alternate;
  will-change: transform, opacity, background-position;
}

html[data-theme="dark"] body::after {
  filter: blur(96px) saturate(128%);
  mix-blend-mode: screen;
}

@keyframes refraction-orbs {
  0%   { background-position: 8% 14%, 84% 8%, 78% 78%, 18% 82%, 46% 42%; transform: translate3d(-1vw, -0.8vh, 0) scale(1.05); }
  24%  { background-position: 18% 28%, 72% 18%, 86% 66%, 10% 72%, 56% 34%; transform: translate3d(0.8vw, 0.4vh, 0) scale(1.08); }
  52%  { background-position: 32% 18%, 90% 34%, 64% 88%, 26% 64%, 42% 58%; transform: translate3d(1.4vw, 1.2vh, 0) scale(1.07); }
  76%  { background-position: 20% 8%, 68% 26%, 72% 70%, 36% 88%, 58% 50%; transform: translate3d(-0.6vw, 1vh, 0) scale(1.1); }
  100% { background-position: 42% 30%, 76% 4%, 58% 76%, 14% 56%, 62% 36%; transform: translate3d(1vw, -0.6vh, 0) scale(1.06); }
}
```

### Layer 1：径向聚光技术点阵（`body::before`）

点阵仅在屏幕中心 23% 区域保持 100% 不透明度，向边缘 82% 处平滑衰减为透明，避免满屏网格带来的视觉压迫：

```css
body::before {
  content: "";
  position: fixed;
  inset: 0;
  z-index: 1;
  pointer-events: none;
  background-image: radial-gradient(circle at center, var(--dot) 0 1.05px, transparent 1.18px);
  background-position: 0 0;
  background-size: 38px 38px;
  -webkit-mask-image: radial-gradient(circle at center, #000 0 23%, rgba(0, 0, 0, 0.76) 47%, transparent 82%);
  mask-image: radial-gradient(circle at center, #000 0 23%, rgba(0, 0, 0, 0.76) 47%, transparent 82%);
  transform: translate3d(var(--grid-x), var(--grid-y), 0);
  opacity: var(--grid-opacity);
  will-change: transform;
}
```

---

## 3. 三阶高光液态玻璃材质（Specular Glass Surfaces）

### Level 1：主玻璃面板（`radius: 34px–38px`）
用于核心展示面板、文档容器、更新日志主卡、登录面板、仪表盘 Hero：

```css
.glass-panel {
  position: relative;
  overflow: hidden;
  isolation: isolate;
  border: 0;
  border-radius: 34px; /* 主展示卡可用 38px */
  background: color-mix(in srgb, var(--bg) 54%, transparent);
  -webkit-backdrop-filter: blur(18px) saturate(1.16);
  backdrop-filter: blur(18px) saturate(1.16);
  box-shadow:
    inset 1px -1px 0.75px -1px color-mix(in srgb, var(--glass-highlight) 42%, transparent),
    inset -1px 1px 0.75px -1px color-mix(in srgb, var(--glass-highlight) 34%, transparent),
    inset 0 0 1px color-mix(in srgb, var(--glass-edge-shade) 18%, transparent),
    0 18px 64px color-mix(in srgb, var(--glass-shadow) 32%, transparent),
    0 24px 80px color-mix(in srgb, var(--glass-shadow) 20%, transparent);
}

.glass-panel::before {
  content: "";
  position: absolute;
  inset: 1px;
  z-index: 1;
  border-radius: inherit;
  background:
    linear-gradient(135deg, var(--glass-inner), transparent 36%, transparent 74%, color-mix(in srgb, var(--glass-edge-shade) 5%, transparent)),
    linear-gradient(315deg, color-mix(in srgb, var(--glass-edge-shade) 4%, transparent), transparent 40%);
  opacity: 0.38;
  pointer-events: none;
}

.glass-panel > * {
  position: relative;
  z-index: 2;
}
```

### Level 2：嵌套子卡片 / Bento 块（`radius: 22px–28px`）
用于面板内部的功能要点块、版本更新条目、参数说明子块、统计小卡：

```css
.glass-subcard {
  position: relative;
  overflow: hidden;
  border-radius: 22px;
  background: color-mix(in srgb, var(--bg) 28%, transparent);
  box-shadow:
    inset 1px -1px 0.75px -1px color-mix(in srgb, var(--glass-highlight) 24%, transparent),
    inset -1px 1px 0.75px -1px color-mix(in srgb, var(--glass-highlight) 18%, transparent),
    inset 0 0 1px color-mix(in srgb, var(--glass-edge-shade) 10%, transparent);
}
```

### Level 3：交互胶囊 / 按钮 / 输入框（`radius: 13px / 16px / 999px`）

```css
/* 玻璃交互按钮与导航胶囊 */
.glass-pill {
  position: relative;
  border: 0;
  border-radius: 13px; /* 胶囊状标签用 999px */
  overflow: hidden;
  isolation: isolate;
  background:
    linear-gradient(145deg, color-mix(in srgb, var(--control-glass-highlight) 12%, transparent), transparent 42%),
    color-mix(in srgb, var(--bg) 2%, transparent);
  color: var(--fg);
  box-shadow:
    inset 1px -1px 0.55px -1px color-mix(in srgb, var(--control-glass-highlight) 42%, transparent),
    inset -1px 1px 0.55px -1px color-mix(in srgb, var(--control-glass-highlight) 34%, transparent),
    inset 0 0 1px color-mix(in srgb, var(--control-glass-shade) 18%, transparent),
    0 7px 18px var(--control-glass-shadow);
  transition: background 180ms ease, box-shadow 180ms ease, transform 180ms ease;
}

.glass-pill:hover,
.glass-pill.is-active {
  background:
    linear-gradient(145deg, color-mix(in srgb, var(--control-glass-highlight) 18%, transparent), transparent 42%),
    color-mix(in srgb, var(--fg) 4%, transparent);
  transform: translateY(-1px);
}

/* 玻璃输入框 */
.glass-input {
  min-height: 48px;
  padding: 0 16px;
  border: 1px solid color-mix(in srgb, var(--fg) 12%, transparent);
  border-radius: 16px;
  background: color-mix(in srgb, var(--bg) 48%, transparent);
  color: var(--fg);
  outline: none;
  box-shadow:
    inset 1px -1px 0.75px -1px color-mix(in srgb, var(--glass-highlight) 18%, transparent),
    inset -1px 1px 0.75px -1px color-mix(in srgb, var(--glass-highlight) 12%, transparent);
  transition: border-color 180ms ease, box-shadow 180ms ease, background 180ms ease;
}

.glass-input:focus {
  border-color: color-mix(in srgb, var(--fg) 22%, transparent);
  background: color-mix(in srgb, var(--bg) 58%, transparent);
  box-shadow:
    0 0 0 0.22rem color-mix(in srgb, var(--fg) 8%, transparent),
    inset 1px -1px 0.75px -1px color-mix(in srgb, var(--glass-highlight) 22%, transparent);
}
```

---

## 4. 字体阶梯规范（Typography Scale）

| 角色 | 大小（`clamp`） | 字重 | 行高 | 字距（`letter-spacing`） | 样式特征 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Hero H1** | `clamp(46px, 6.5vw, 104px)` | `950` / `500` | `0.86` | `-0.09em` | 前半直立极粗（`.title-strong`），后半斜体中等（`.title-light`, `-0.08em`） |
| **展示节大标 H2** | `clamp(38px, 5vw, 82px)` | `950` | `0.90` | `-0.07em` | 极致紧凑块面感 |
| **子页主标 H2** | `clamp(34px, 5vw, 64px)` | `950` | `1.05` | `-0.045em` | 用于授权、更新日志、配置指南页首 |
| **面板标题 H3** | `clamp(26px, 3.5vw, 46px)` | `950` | `1.12` | `-0.04em` | 玻璃卡片内部主标题 |
| **英文微眉标 Kicker** | `12px–13px` | `900` | `1.2` | `0.16em–0.28em` | `text-transform: uppercase; color: var(--muted)` |
| **导语 Lead** | `clamp(16px, 1.6vw, 20px)` | `650` | `1.80` | `-0.01em` | `color: var(--muted)` |
| **正文 Body** | `14px–16px` | `500–650` | `1.78–1.90` | `0` | `color: var(--muted)` |
| **行内代码徽章 `<code>`** | `0.92em` | `700` | `1` | `0` | `min-height: 32px; padding: 0 10px; border-radius: 10px; font-family: var(--font-mono)`，带顶部 1px 内高光 |

---

## 5. 响应式、触屏与降动效规则

```css
@media (max-width: 620px) {
  :root {
    --refraction-opacity: 0.14;
  }
  body::before {
    background-size: 30px 30px;
  }
}

@media (pointer: coarse), (max-width: 720px) {
  .glass-panel,
  .glass-subcard,
  .glass-pill {
    background: color-mix(in srgb, var(--bg) 88%, var(--fg) 4%) !important;
    -webkit-backdrop-filter: none !important;
    backdrop-filter: none !important;
    box-shadow: 0 1px 0 var(--line) !important;
    filter: none !important;
  }
}

@media (prefers-reduced-motion: reduce) {
  html { scroll-behavior: auto; }
  body::after { animation: none; }
  .reveal-on-scroll,
  .hero-copy,
  .glass-pill,
  .theme-switch-thumb { transition: none !important; animation: none !important; }
}
```
