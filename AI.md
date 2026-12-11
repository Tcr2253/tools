# AI.md — 工具交付规范（写给 AI 的说明书）

> 本仓库（Tcr2253/tools）是一个纯前端静态工具站的内容仓库。当用户要求你（AI）为本仓库制作一个新工具时，**必须逐条遵守本文件的全部要求**。若无法满足任何一条，必须明确告知用户"无法按规范交付"，**严禁降低标准、伪造声明或交付不完整代码**。

## 1. 仓库结构

每个工具 = 仓库根目录下一个独立文件夹（文件夹名即工具 ID，小写英文/数字/连字符，如 `qrcode-generator`）：

```
Tcr2253/tools/
├── AI.md                  ← 本文件
└── qrcode-generator/      ← 一个工具
    ├── tool.json          ← 元数据（必需，见 §2）
    ├── index.html         ← 入口（必需）
    └── assets/…           ← 本地依赖（可选，全部为纯文本源码）
```

## 2. tool.json 规范（强制，逐字段校验，不符即整站不展示该工具）

```json
{
  "schemaVersion": 1,
  "title": "二维码生成器",
  "description": "完全离线生成二维码，支持自定义尺寸、容错等级与颜色，所有处理均在浏览器本地完成。",
  "version": "1.0.0",
  "author": "Tcr2253",
  "entry": "index.html",
  "tags": ["二维码", "图片工具"],
  "offline": true,
  "compliance": {
    "declared": true,
    "statement": "本工具及其全部文件、代码与内容均符合中国大陆现行法律法规及监管要求，不侵犯任何第三方合法权益。"
  },
  "files": ["index.html", "assets/qrcode.js", "assets/style.css"]
}
```

字段要求：

- `schemaVersion`：必须为 `1`
- `title`：2–40 字；`description`：10–300 字（如实介绍功能）
- `version`：建议 semver，≤16 字符；`author`：可选，≤32 字符
- `entry`：默认 `index.html`；如自定义只能是工具文件夹内的相对 `.html` 路径
- `tags`：1–4 个，**只能取自 §6 标签表**
- `offline`：必须为 `true`（工具必须完全离线运行）
- `compliance.declared`：必须为布尔 `true`；`compliance.statement`：不少于 10 字的显式声明（建议照抄示例文案）
- `files`：建议列出全部交付文件，便于核对

## 3. 文件与安全要求（平台会自动拦截，违规 = 工具无法上架/运行）

1. **仅允许纯文本文件**，扩展名白名单：`html htm js mjs css json map webmanifest svg txt md csv xml`。其余一律禁止（png/jpg/gif/woff/zip/exe 等）；图片用内联 SVG 或 data URI，字体用系统字体栈。
2. **完全离线**：全部文件中不得出现任何绝对 `http(s)://` URL（包括注释与示例文本，W3C 命名空间 `xmlns` 与 DOCTYPE 除外）；不得使用任何 CDN、外链脚本/样式/字体/图片；所有依赖必须以**源码形式**放入本工具文件夹（自托管）。
3. **禁止二进制与风险文件**：不得出现任何可执行文件、压缩包、字体文件、混淆代码；依赖优先使用未压缩源码或带 sourcemap 版本。
4. **禁止标签与行为**：不得包含 `<iframe>`、`<object>`、`<embed>`、`<base>`、`<meta http-equiv="refresh">`；不得使用 `eval`、`new Function`、动态 `import()`。
5. **禁止网络行为**：不得使用 WebSocket、EventSource、sendBeacon、外部 fetch/XHR；不得包含统计、埋点、指纹采集。
6. **大小限制**：单文件 ≤ 2MB，整个工具文件夹建议 ≤ 5MB。
7. **无需构建**：交付物必须是可直接运行的静态文件（允许 ES Module，但不得要求 npm/webpack 等构建步骤）。

## 4. 沙箱运行环境（务必据此设计工具）

工具站（Cloudflare Worker 前端）会在**沙箱 iframe** 中运行你的工具，具有以下特性：

- **不可用**：localStorage、sessionStorage、cookie、IndexedDB、Web Worker、Service Worker、摄像头、麦克风、弹窗（window.open / target=_blank）、嵌套 iframe、表单默认提交、硬件 API。所有状态只能保存在内存中（刷新即失，属正常现象）。
- **可用**：DOM、Canvas、WebAudio、Web Crypto（如哈希/随机）、FileReader（用户手动选择文件）、Blob 下载（导出文件）、alert/confirm/prompt。
- **fetch 限制**：外部请求被 CSP 强制拦截；如需读取本工具文件夹内的数据文件，可用相对路径 `fetch('xxx.json')`（本地双击打开时 fetch 不可用，需用任意静态服务器测试）。
- **交付前请做断网测试**：断网状态下打开 index.html，功能必须完整。

## 5. UI 风格（必须与全站一致：浅蓝白配色）

- 色板（必须使用）：
  - 主色 `#2f80ed`、深主色 `#1c64d2`、浅蓝点缀 `#e8f1fe`
  - 页面背景 `#f4f8fd`、卡片 `#ffffff`、边框 `#e3edf7`
  - 正文 `#1f2937`、次要文字 `#6b7a90`
- 字体：`system-ui,-apple-system,"Segoe UI","PingFang SC","Hiragino Sans GB","Microsoft YaHei",sans-serif`（禁止引入外部字体）
- 圆角 12–16px、白色卡片式布局、轻投影；响应式，适配手机/平板/桌面
- 中文界面（`<html lang="zh-CN">`）；不引入任何外部 UI 框架，样式手写或本地引入

## 6. 标签范围（tool.json 的 tags 只能取自下表，1–4 个）

| 分组 | 可选标签 |
|---|---|
| 文本处理 | 文本处理、编码解码、格式转换、Markdown工具 |
| 开发辅助 | JSON工具、正则表达式、代码美化、API工具、命令行 |
| 加密安全 | 加密解密、哈希校验、密码生成 |
| 图形设计 | 图片工具、SVG工具、颜色工具、二维码 |
| 计算换算 | 单位换算、进制转换、数学计算、日期时间 |
| 生活效率 | 计时器、计数器、随机生成、文件处理、学习记忆 |

## 7. 内容合规（硬性要求）

- 工具的功能、界面文案、示例数据不得包含任何违法违规、色情低俗、赌博、诈骗、暴力恐怖或政治敏感内容。
- 不得侵犯任何第三方知识产权；使用的开源依赖须符合其许可证。
- tool.json 中的 `compliance` 字段必须如实声明（建议照抄 §2 示例文案）。

## 8. 交付方式

- **方式一**：直接在回复中给出每个文件的完整内容，明确标注文件名与路径。
- **方式二**：提供可下载的完整文件包链接。
- 无论哪种方式，**必须**同时给出：① 目录树；② 全部文件的完整源码（或下载链接）；③ 交付前自检结果。
- 禁止只交付片段、示例代码或"伪代码"。

## 9. 交付前自检清单（逐项确认后才能交付）

- [ ] 独立文件夹，名称为小写英文+数字+连字符
- [ ] tool.json 完整且通过格式校验（schemaVersion=1、合规声明、标签来自 §6 表、offline=true）
- [ ] 所有文件均为 §3.1 白名单内的纯文本类型，无任何二进制
- [ ] 全部文件中无任何绝对 http(s) URL（W3C 命名空间除外）、无 `//` 协议相对引用
- [ ] 无 iframe/object/embed/base、无 meta refresh、无 eval/new Function
- [ ] 未使用任何 §4 中标记为"不可用"的 API
- [ ] 断网状态下功能完整（依赖全部自托管）
- [ ] 浅蓝白配色（§5 色板）、响应式、中文界面
- [ ] 已附目录树与全部源码

## 10. 最小模板

```html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>（工具名）</title>
<style>
:root{
  --blue:#2f80ed;--blue-deep:#1c64d2;--blue-soft:#e8f1fe;
  --bg:#f4f8fd;--card:#ffffff;--line:#e3edf7;--text:#1f2937;--muted:#6b7a90;
}
*{box-sizing:border-box}
body{margin:0;font-family:system-ui,-apple-system,"Segoe UI","PingFang SC","Hiragino Sans GB","Microsoft YaHei",sans-serif;background:var(--bg);color:var(--text)}
.wrap{max-width:720px;margin:0 auto;padding:24px 16px}
.card{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:20px}
/* ……按需扩展，保持浅蓝白风格与响应式…… */
</style>
</head>
<body>
<main class="wrap"><section class="card"><!-- 工具内容 --></section></main>
</body>
</html>
```
