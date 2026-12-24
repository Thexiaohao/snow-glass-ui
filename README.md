# Snow-Glass UI (`snow-glass-ui`)

> 液态玻璃极简高反差审美 UI 设计系统 Skill · Achromatic Minimalist Liquid-Glass Aesthetic Design System Skill

**Snow-Glass UI** 是一套开箱即用的 AI Coding Agent UI 审美技能（Skill），专注于用**纯黑白无彩色高反差骨架**承载**极光色光学折射**，打造具备物理透镜厚度、克制编辑感与丝滑微动效的现代 Web 界面。

---

## 视觉预览 · Visual Showcase

![Snow-Glass UI Showcase](./assets/snow-glass-poster.png)

<details>
<summary>查看全部 4 张高清分屏视图 · View All 4 Full-Resolution Views</summary>

| 01 · Light Mode Hero | 02 · Dark Mode Hero (3D Tilt) |
| :---: | :---: |
| ![Light Mode Hero](./assets/shot-1-hero-light.png) | ![Dark Mode Hero 3D Tilt](./assets/shot-2-hero-dark.png) |

| 03 · Asymmetric Showcase | 04 · Dark Editorial & Glass Cards |
| :---: | :---: |
| ![Asymmetric Showcase](./assets/shot-3-overview-light.png) | ![Dark Editorial and Glass Cards](./assets/shot-4-editorial-dark.png) |

</details>

---

## 核心视觉支柱 · Core Visual Pillars

- **无彩色高反差骨架（Achromatic High-Contrast）**：主界面严格克制在纯白 `#ffffff` / 纯墨 `#070707`（浅色）与 `#050505` / `#ffffff`（深色）之间，拒绝廉价的大面积高饱和渐变涂抹。
- **五色极光弥散折射光场（5-Orb Atmospheric Refraction）**：底层 5 个超大柔焦光球（青、粉、紫、薄荷、暖琥珀）缓慢漂移，仅在玻璃边缘与半透明层间自然透出氛围光晕。
- **径向衰减技术点阵（Center-Weighted Radial Dot Matrix）**：`38px × 38px` 微粒点阵在视口中心 23% 保持清晰、向边缘 82% 平滑衰减，并随鼠标指针产生反向视差。
- **三阶双对角高光玻璃（3-Tier Specular Bevel Glass）**：用 `backdrop-filter: blur(18px) saturate(1.16)`、双对角 `inset 1px -1px` / `-1px 1px` 内高光斜角与 `135°` 内反射光泽层塑造物理厚度。
- **双声部几何编辑排版（Dual-Voice Editorial Typography）**：超紧负字距（`-0.09em` ~ `-0.045em`）粗重标题搭配大字距全大写英文微眉标（`0.16em–0.28em`）。
- **同步深浅双主题与双档渲染（Dual-Theme & Two-Tier Strategy）**：
  - **Tier 1（纯 CSS 高斯玻璃）**：零 JS 渲染开销，兼容 React / Vue / Next.js / Tailwind / 原生 HTML。
  - **Tier 2（WebGL SDF 光学色散）**：桌面端旗舰级棱镜折射蓝图，触屏/小屏自动优雅降级。

---

## 仓库结构 · Repository Layout

```text
snow-glass-ui/
├── SKILL.md                          # Agent 技能主入口与执行核对清单
├── assets/                           # 展示海报与深浅双主题高清预览图
├── references/
│   ├── tokens-and-surfaces.md        # 双主题 CSS 变量、四层氛围背景与三阶玻璃材质
│   ├── components-and-layouts.md     # 7 大组件与页面布局蓝图
│   └── motion-and-optics.md          # 3D 视差、模糊揭幕、弹性路由与 WebGL SDF 架构
├── examples/
│   ├── glacier-showcase.html         # GLACIER 空间声学工作台完整双主题实战示例
│   └── reference-preview.html        # 零依赖极简启动样板（可直接用浏览器打开）
├── LICENSE
└── README.md
```

---

## 安装与使用 · Installation & Usage

### 方式一：本地克隆到 Agent Skills 目录

```bash
# Antigravity
git clone https://github.com/Thexiaohao/snow-glass-ui.git ~/.gemini/config/skills/snow-glass-ui

# Claude Code
git clone https://github.com/Thexiaohao/snow-glass-ui.git ~/.claude/skills/snow-glass-ui
```

### 方式二：通过 Skills CLI 安装

```bash
npx skills add Thexiaohao/snow-glass-ui
```

### 预览参考样板

直接用任意现代浏览器打开 [`examples/glacier-showcase.html`](./examples/glacier-showcase.html)（完整 **GLACIER** 双主题产品落地页实战演示）或 [`examples/reference-preview.html`](./examples/reference-preview.html)（极简启动样板），即可体验浅色 / 深色主题 `500ms` 同步切换、悬浮胶囊导航、3D 视差 Hero 与滚动模糊揭幕效果。

- `glacier-showcase.html` 支持通过 URL 参数指定主题与章节：`?theme=dark`、`?theme=light`、`?section=overview`（单节聚焦模式）、`?tilt=1`（固定倾角截图模式）。
- 示例为纯静态单文件、无外部依赖与构建步骤；主题偏好保存在 `localStorage`，在禁用存储的沙箱或隐私模式下会自动回退到系统主题。

### 本地验证

本仓库无可执行测试套件或依赖清单（无 `package.json` / `requirements.txt`），可用以下命令校验示例内联脚本语法：

```bash
python3 - <<'PY'
import re, subprocess, pathlib
for f in ["examples/glacier-showcase.html", "examples/reference-preview.html"]:
    js = re.findall(r"<script>(.*?)</script>", pathlib.Path(f).read_text(), re.S)
    for i, code in enumerate(js):
        tmp = f"/tmp/check_{pathlib.Path(f).stem}_{i}.js"
        pathlib.Path(tmp).write_text(code)
        subprocess.run(["node", "--check", tmp], check=True)
        print(f, i, "syntax OK")
PY
```

---

## 许可证 · License

[MIT](./LICENSE) © 2026 [Thexiaohao](https://github.com/Thexiaohao)
