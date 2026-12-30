<div align="center">

# The Real Vibe Coding

**OK Aurora · T3 Code 纯 CSS 动态极光主题合集 — 这才是真正的氛围感**

Pure-CSS Animated Dark-Plum Aurora Themes for **[T3 Code](https://t3.codes)**  
零脚本纯 CSS · 实时响应聚焦 / 打字 / 发送 / 工作中 / 停止状态 · 1.5px 8×8 拜耳呼吸云 · 薄绡暗梅轮次光轨

[![T3 Code](https://img.shields.io/badge/T3_Code-The_Real_Vibe_Coding-9977ed?style=flat-square)](#快速安装导入)
[![Pure CSS](https://img.shields.io/badge/Pure_CSS-Zero_JS-54d9ff?style=flat-square)](#工程与性能优化)
[![Recommended](https://img.shields.io/badge/首选主推-星潮_Lite-a479ff?style=flat-square)](./themes/ok-aurora-lite.json)
[![License: MITNC-1.0 (No Claude)](https://img.shields.io/badge/License-MITNC--1.0_(No_Claude)-red?style=flat-square)](./LICENSE)

<br />

<img src="./assets/hero-star-tide-lite.webp" alt="The Real Vibe Coding · 星潮 Lite 空会话页 1.5px 拜耳呼吸云与完整输入状态流光演示" width="760" />

*主推版本 **OK Aurora 星潮 Lite**（空会话页）：工作中五色星潮 → 停止制动 → 静息暗梅 → 聚焦冰青 → 打字疾驰 → 发送点火光爆*

</div>

---

## 为什么叫 The Real Vibe Coding？为什么主推「星潮 Lite」？

写代码不只是盯黑白终端——让输入框的呼吸节奏跟着你敲字、发送、等待模型思考一起律动，同时在真正看代码时又克制到不打扰视线，这才是 **The Real Vibe Coding**。

在反复打磨三套不同光效语言后，最推荐直接上手的是 **[`themes/ok-aurora-lite.json`（OK Aurora 星潮 Lite）](./themes/ok-aurora-lite.json)**：

- **空会话满氛围，对话页零干扰**：新建空会话页完整展示 **1.5px 8×8 拜耳像素呼吸云** 与双涡旋极光；进入正式对话页后，Lite 自动彻底销毁背景伪元素，深沉暗梅底色下文字和代码极致清晰，零背景功耗。
- **输入框光晕随状态实时变色变速**：零 JavaScript，仅靠 CSS `@property` 固定周期叶子时钟与离散状态色板，丝滑串联全流程：
  - **静息**：暗梅紫极弱微光（7.5%），对话页自动暂停时钟 0 功耗
  - **空框聚焦**：冰青与紫罗兰内收聚拢
  - **已有草稿 / 正在打字**：翡翠蓝 → 薄荷青金双拍疾驰
  - **发送与停止键**：纯 GPU 合成外圈双光弧、表面扫光、点火光波绽放与停止键反旋捕获
  - **模型工作中**：五色星潮双层反向宽幅环流
  - **停止制动 / 待继续**：珊瑚红平稳刹停归中 / 暖金琥珀余烬慢呼吸
- **左侧轮次导航「薄绡暗梅」微提示**：随会话轮次加深，左侧时间线刻度由静息暗梅紫（1–20 轮）→ 兰花紫 / 雾玫粉（21–33 轮）→ 暖霞粉（34–37 轮）→ 停止态调柔珊瑚玫微呼吸（38+ 轮）渐进提示，提醒适时新开会话，与对话框同色系不刺眼。

<div align="center">
  <img src="./assets/chat-minimap-lite.webp" alt="星潮 Lite 对话页零背景高可读性与左侧薄绡暗梅 50 轮导航光轨演示" width="760" />
  <br />
  <sub>对话页 Lite 实机演示：零背景干扰 + 星潮双层流光 + 左侧 50 轮薄绡暗梅微提示与悬停鱼眼唤醒</sub>
</div>

---

## 三套光效风格 × 6 个独立主题包

6 套主题均配有独立的主题 `id`，可以**一次性全部导入 T3 Code**，随时一键切换：

<div align="center">
  <img src="./assets/themes-comparison.png" alt="The Real Vibe Coding · 星潮、浮绡、笔潮三大风格工作态与打字态对比" width="880" />
</div>

| 风格 | 推荐版本（Lite · 对话页零背景） | 全量版本（Full · 对话页柔化拜耳云） | 光效特点 | 纯 CSS 源码 |
| :--- | :--- | :--- | :--- | :--- |
| **★ 星潮 Star Tide（主推）** | [`ok-aurora-lite.json`](./themes/ok-aurora-lite.json) | [`ok-aurora-full.json`](./themes/ok-aurora-full.json) | 双层反向周圈环流光晕，聚焦 / 打字 / 工作中速度与色温反差最完整 | [Lite CSS](./css/composer-aurora-glow-lite.css) · [Full CSS](./css/composer-aurora-glow-full.css) |
| **浮绡 Silk** | [`ok-aurora-silk-lite.json`](./themes/ok-aurora-silk-lite.json) | [`ok-aurora-silk-full.json`](./themes/ok-aurora-silk-full.json) | 框外 38 px 独立上下非对称柔光丝，0 px 黑缝零渗色，带悬停唤醒与发送聚光 | [Lite CSS](./css/composer-aurora-silk-lite.css) · [Full CSS](./css/composer-aurora-silk-full.css) |
| **笔潮 Ink** | [`ok-aurora-ink-lite.json`](./themes/ok-aurora-ink-lite.json) | [`ok-aurora-ink-full.json`](./themes/ok-aurora-ink-full.json) | 打字时沿底边向右推开、模型输出时双翼轻缓呼吸，最克制耐看 | [Lite CSS](./css/composer-aurora-ink-lite.css) · [Full CSS](./css/composer-aurora-ink-full.css) |

> **Lite vs Full 怎么选？**
> - **日常主力推荐 Lite**：空会话页保留完整动态拜耳呼吸云，进入对话页后彻底销毁背景伪元素，省资源、更跟手、读长代码最舒服。
> - **全程氛围感选 Full**：对话页保留大幅压暗柔化的拜耳背景云，模型工作中适度回升亮度。

---

## 快速安装导入

全部主题严格基于 **T3 Code** 官方主题 JSON 机制构建，无需修改客户端或注入任何外部脚本：

1. 在上方表格中打开喜欢的主题 JSON（首选推荐 [`themes/ok-aurora-lite.json`](./themes/ok-aurora-lite.json)），点击右上角 **Raw** 或 **Download** 保存到本地。
2. 打开 **T3 Code** → 进入 **Settings（设置）** → **Themes（主题）**。
3. 点击 **Import（导入）** 选择刚下载的 `.json` 文件并启用即可。

> 如需二次调整配色、亮度或轮次提示阈值，可直接查阅与修改 `css/` 目录下对应的纯 CSS 源码，再同步回 JSON 的 `css` 字段重新导入。

---

## 工程与性能优化

- **零祖先重算架构**：所有 60 fps 叶子时钟（`@property` 声明 `inherits: false`）与色板插值仅落在输入框及背景叶子伪元素上，不在 `[data-chat-canvas]` 顶层挂载动画，避免长对话数千消息节点反复样式重算。
- **长对话静息零开销**：无头 Chromium 模拟 2,500+ 消息节点实测，Lite 版静息态与 50 轮末梢柔呼吸连续采样均保持 **RecalcStyle 0 / Layout 0 / Paint 0**。
- **通过 T3 内置 CSS 净化器**：全部 6 份主题经 T3 原版净化器（`zP` / `r4t` / `d4t`）实测 **0 拦截、0 规则丢弃、0 外部网络请求**（8×8 拜耳晶格以极小内联 `data:image/png;base64` 嵌入）。
- **体验细节**：
  - 使用 `[data-chat-column] { overflow: clip !important; }` 避免外发光引发双纵向滚动条；
  - 50% 毛玻璃输入框 + 透明上下文条 + 暗梅消息气泡 1 px 柔内描边 + 左右分屏中线提亮；
  - 完整适配 `prefers-reduced-motion: reduce` 与浅色模式。

---

## English Quick Start

**The Real Vibe Coding** is a collection of 6 pure-CSS animated dark-plum aurora themes crafted for **T3 Code** (zero JavaScript, zero client patching):

- **Flagship Pick**: [`themes/ok-aurora-lite.json`](./themes/ok-aurora-lite.json) (**Star Tide Lite**) — 1.5px 8×8 Bayer-dithered aurora cloud on new-thread screens, distraction-free solid dark-plum canvas in active chats, counter-rotating dual-layer composer halo responding to Idle / Focus / Draft / Typing / Working / Stopping states, GPU-composited send/stop button bursts, and a subtle turn-depth minimap glow on the left rail.
- **More Styles**: **Silk** (`ok-aurora-silk-lite.json`, exterior floating dual light ribbons with hover wake) and **Ink** (`ok-aurora-ink-lite.json`, restrained bottom-edge tide). Every style ships in both **Lite** and **Full** variants.
- **Install**: Download any `.json` from [`themes/`](./themes/) and import it in **T3 Code → Settings → Themes → Import**.

---

## License

[MIT + NO CLAUDE License (MITNC-1.0)](./LICENSE) (`LicenseRef-MITNC-1.0`, upstream text at [the-shop/mitnc](https://github.com/the-shop/mitnc/blob/main/versions/MITNC-1.0/LICENSE)).
