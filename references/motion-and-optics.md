# Snow-Glass UI — Motion & Optics（交互动效物理与 WebGL 光学折射蓝图）

---

## 1. 指针驱动 3D 视差、点阵位移与动态投影

通过平滑插值追踪鼠标位置，同时驱动 Hero 3D 倾斜、背景点阵反向视差与导航栏方向性投影；Hero 滚出视口后自动冻结以节省性能。

```js
const root = document.documentElement;
const reducedMotion = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
const finePointer = window.matchMedia("(pointer: fine)").matches;

if (!reducedMotion && finePointer) {
  let targetX = window.innerWidth / 2;
  let targetY = window.innerHeight / 2;
  let curX = targetX;
  let curY = targetY;

  window.addEventListener("pointermove", (e) => {
    targetX = e.clientX;
    targetY = e.clientY;
  }, { passive: true });

  function tickParallax() {
    const dist = Math.hypot(targetX - curX, targetY - curY);
    const ease = Math.min(0.68, Math.max(0.24, dist / 260));
    curX += (targetX - curX) * ease;
    curY += (targetY - curY) * ease;

    const dx = (curX / window.innerWidth - 0.5) * 2;
    const dy = (curY / window.innerHeight - 0.5) * 2;

    if (window.scrollY < window.innerHeight * 0.85) {
      root.style.setProperty("--tilt-x", `${(-dy * 18).toFixed(2)}deg`);
      root.style.setProperty("--tilt-y", `${(dx * 24).toFixed(2)}deg`);
      root.style.setProperty("--move-x", `${(dx * 30).toFixed(2)}px`);
      root.style.setProperty("--move-y", `${(dy * 22).toFixed(2)}px`);
      root.style.setProperty("--grid-x", `${(dx * -24).toFixed(2)}px`);
      root.style.setProperty("--grid-y", `${(dy * -24).toFixed(2)}px`);
    }

    root.style.setProperty("--header-item-shadow-x", `${(-dx * 5).toFixed(2)}px`);
    root.style.setProperty("--header-item-shadow-y", `${(25 - dy * 4).toFixed(2)}px`);
    requestAnimationFrame(tickParallax);
  }
  requestAnimationFrame(tickParallax);
}
```

---

## 2. 滚动焦距揭幕（Blur-Lift Reveal）

元素进入视口 `84%` 高度线时，从下沉 `54px`、微缩 `0.98`、高斯模糊 `10px` 状态平滑聚焦归位；支持 `--delay` 错峰。

```css
.reveal-on-scroll {
  opacity: 0;
  transform: translateY(54px) scale(0.98);
  filter: blur(10px);
  transition:
    opacity 760ms ease,
    transform 760ms cubic-bezier(0.16, 1, 0.3, 1),
    filter 760ms ease;
  transition-delay: var(--delay, 0ms);
}

.reveal-on-scroll.is-visible {
  opacity: 1;
  transform: translateY(0) scale(1);
  filter: blur(0);
}
```

推荐使用 `IntersectionObserver`（`rootMargin: "0px 0px -16% 0px"`）触发 `.is-visible`。

---

## 3. 弹性方向性路由 / 标签页切换

用于顶部胶囊导航跨页或切换视图时，提供带轻微过冲回弹的物理入场感：

- **离场（`430ms cubic-bezier(0.7, 0, 0.84, 0)`）**：向目标反方向滑出 `±34vw`，`scale(0.965)`，`filter: blur(12px)`，`opacity: 0`。
- **入场（`940ms cubic-bezier(0.22, 1.38, 0.36, 1)`）**：
  - `0%`：自 `±42vw`、`blur(16px)`、`scale(0.965)` 进入；
  - `58%`：轻微过冲至 `∓2.8vw`、`rotate(∓1.2deg)`、`scale(1.012)`，`blur(0)`；
  - `76%`：回弹 `±1.05vw`、`rotate(±0.45deg)`；
  - `90%`：微幅收敛 `∓0.28vw`；
  - `100%`：归零静止。

---

## 4. 可选 Hero 反色探照灯光标（带严格交互护栏）

- **视觉原理**：一个随鼠标缓动跟随的圆形反色层（直径 `clamp(130px, 17vw, 245px)`，边缘 `5px` 径向羽化遮罩），仅在 Hero 舞台内将覆盖到的英文主标反色揭幕为对应中文文案；按下鼠标缩至 `0.86`（`110ms`），松手回弹 `1.035 -> 1.0`。
- **强制护栏**：
  1. 仅限桌面端（`pointer: fine`）且仅限首屏 Hero 区域；滚动超过 `22vh–82vh` 时逐步淡出并模糊，之后恢复 `cursor: auto`。
  2. 鼠标进入 `.site-header` 顶栏时收缩消失并恢复指针光标。
  3. **严禁**在表单、文档、更新日志、仪表盘等实用页面启用，**严禁**全局禁用 `user-select` 或劫持浏览器原生右键菜单。

---

## 5. Tier 2：WebGL SDF 光学折射玻璃架构蓝图

若需在旗舰展示页复现真实的棱镜边缘色散与透镜折射，可按以下 6 步管线构建独立 WebGL 渲染层（默认推荐先使用 Tier 1 纯 CSS 方案）：

1. **离屏背景光栅化**：用 2D `<canvas>` 将当前视口的底色、模糊单色光斑、5 个极光折射球（四分之一分辨率动态纹理 `orbTexture`）、径向点阵与玻璃后方的文本/图片绘制为纹理 `backgroundTexture` 上传至 GPU。
2. **圆角矩形 SDF 与法线**：片元着色器计算 `sdRoundBox(p, halfSize, radius)` 与有限差分法线 `sdfNormal(p)`。
3. **非线性边缘折射曲线**：
   - 归一化边缘距离后计算弯曲系数：`liquidRel = 1.0 - pow(1.0 - pow(1.0 - normalized, 1.25), 2.0)`（`A=1.75, B=1.25, C=2.0`）。
   - 仅在靠近玻璃边缘时沿法线向内弯曲采样 UV，中心区域保持通透清晰。
4. **RGB 三通道色散 + 自适应超采样 + Bayer 抖动**：
   - `disp = 6.25`，分别以 `(1 - ref + dsp)`、`1 - ref`、`(1 - ref - dsp)` 偏移采样 R/G/B 通道，形成玻璃边缘彩虹色散。
   - 边缘区域按 `1..8×` 自适应双线性超采样，并叠加 `8×8` Bayer 矩阵抖动（`GRAD = 255.0`）消除 8-bit 色带。
5. **方向性高光与外缘阴影**：以左上 `lightPos = (0.25w, 0.25h)` 为主光源，沿玻璃外缘法线夹角叠加锐利高光带与极淡折射暗边。
6. **性能护栏**：
   - `dpr` 上限锁定 `1.25`；
   - 基于视口尺寸、滚动位置、主题与视差变量生成帧签名，无变化时跳过重绘；
   - 监听 `webglcontextlost` 失败即回退为 Tier 1 CSS 玻璃；
   - `(max-width: 720px), (pointer: coarse)` 设备直接跳过 WebGL 渲染。
