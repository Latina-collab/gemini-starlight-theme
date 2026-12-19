# Gemini 星光主题 (Gemini Starlight Theme)

一套为 **Google Antigravity** 打造的 **浅色 + 深色配对 UI 主题插件**，包含定制星光紫蓝配色、配套代码高亮，以及 **Home 首页 + Chat 聊天背景** 双场景壁纸。

A paired **Light & Dark** UI theme plugin for **Google Antigravity**, featuring a cosmic periwinkle-lavender palette, custom Prism syntax highlighting, and paired Home + softly frosted Chat wallpapers.

---

## 预览 / Preview

### 浅色模式（Light）
![Gemini Starlight Light](assets/home-light.jpeg)

### 深色模式（Dark）
![Gemini Starlight Dark](assets/home-dark.jpeg)

---

## 特性 / Features

- **浅色 & 深色自动配对**：两套主题共享预设名 `Gemini Starlight`，切换深浅模式时自动匹配。
- **Home 首页无痕融合**：界面背景色（浅色 `#F3F4FC` / 深色 `#161934`）按原图边缘取色，配合 Antigravity 首页渐变遮罩自然过渡。
- **Chat 聊天区兼顾颜值与可读性**：
  - 全屏底层采用轻柔微模糊版壁纸（1.6px 高斯模糊 + 6% 底色柔化，`opacity: 0.68`）；
  - 阅读列叠加柔边羽化半透明保护蒙版（`chatColumn` SVG），保证长文与代码清晰好读，同时保留右侧角色画面。
- **高对比度 & 配套代码高亮**：正文、按钮、链接、行内代码、状态色与代码注释均通过 **WCAG AA** 对比度校验。

---

## 安装方法 / Installation

将仓库克隆到 Antigravity 的全局插件目录 `~/.gemini/config/plugins/gemini-starlight-theme` 即可：

### Windows (PowerShell)
```powershell
git clone https://github.com/Latina-collab/gemini-starlight-theme.git "$env:USERPROFILE\.gemini\config\plugins\gemini-starlight-theme"
```

### macOS / Linux
```bash
git clone https://github.com/Latina-collab/gemini-starlight-theme.git ~/.gemini/config/plugins/gemini-starlight-theme
```

### 启用方式 / How to Apply
1. 如 Antigravity 正在运行且暂未刷出新插件，刷新界面或重启一次客户端。
2. 打开 **Settings > Appearance > Preset**，在浅色或深色模式下选择 **`Gemini Starlight`**（或在 **Plugins / Customizations > Gemini 星光主题 > Themes** 中点击 **Apply**）。

---

## 自定义微调 / Customization

- **调整聊天背景透明度**：编辑 `themes/gemini-starlight-light.json` 或 `themes/gemini-starlight-dark.json` 中的 `wallpapers.chat.opacity`（范围 `0`–`1`，默认 `0.68`）。
- **调整阅读列蒙版浓淡**：编辑 `assets/chat-veil-light.svg` 或 `assets/chat-veil-dark.svg` 中的 `stop-opacity`（浅色默认 `0.46`，深色默认 `0.44`）。
- 修改后重新切换一次 Preset 即可生效。

---

## 目录结构 / Structure

```text
gemini-starlight-theme/
├── plugin.json
├── README.md
├── LICENSE
├── themes/
│   ├── gemini-starlight-light.json
│   └── gemini-starlight-dark.json
└── assets/
    ├── logo.svg
    ├── home-light.jpeg
    ├── home-dark.jpeg
    ├── chat-light.jpg
    ├── chat-dark.jpg
    ├── chat-veil-light.svg
    └── chat-veil-dark.svg
```

## 署名与版权声明 / Credits & License

- **角色形象与壁纸素材（非商业）**：壁纸中的 Gemini 角色形象衍生自画师 **ZipZipPipe** 的原立绘（**署名 · 非商业**）：
  - Pixiv 原作：https://www.pixiv.net/artworks/148186519
  - 收录项目：https://github.com/shuaizenge/ai-girls/tree/main/characters/gemini
  - 请务必遵守原作者的 **署名 · 非商业（BY-NC）** 要求，**严禁用于任何商业用途**；美术素材不在下方 MIT 协议范围内。
- **主题配置与代码**：`plugin.json`、`themes/*.json` 及自绘 SVG（`assets/*.svg`）采用 [MIT License](LICENSE) 开源。
