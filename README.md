# Leon Vasari — Film Archive（映画の記憶）

一个单文件实现的交互式 3D 电影档案陈列网页，以胶片与实体录影带（VHS）书架为视觉灵感，收录虚构导演 **Leon Vasari** 跨越 1958–1989 年的 12 部作品档案。

> An interactive, single-file 3D film archive web experience featuring a tactile VHS-shelf carousel, timeline scrubber, custom cursor, and SVG ink-bleed detail transitions.

---

## ✨ 特性亮点

- **3D 实体胶带书架交互**：基于纯 CSS 3D 透视（`perspective` / `preserve-3d`）与原生 JavaScript 弹簧插值动画构建无限循环的 36 盒（12 部影片循环）陈列架，支持动态景深阴影、侧脊悬停抬升与封面随光标微倾斜效果。
- **水墨晕染详情展开**：点击居中封面后，通过 `clip-path` 展开详情页，并利用 SVG `feTurbulence` + `feDisplacementMap` 滤镜呈现水墨扩散式的海报显现动效。
- **日系编辑排版美学**：米白纸张肌理（SVG 分形噪点叠层）、钴蓝主题色与半色调点阵竖排日文背景字（`映画の記憶`），搭配 `Inter Tight`、`Newsreader` 与 `Noto Sans JP` 字体组合。
- **多方式流畅导航**：
  - 鼠标拖拽 / 触屏滑动 / 滚轮滚动
  - 键盘方向键 `←` / `→` 切换影片，`Enter` 打开详情，`Esc` 关闭详情
  - 底部 `1955–1990` 年份时间轴快速点击跳转
  - 桌面端自适应磁性自定义光标（居中封面显示 `OPEN / 開く` 状态）
- **零依赖单文件 & 无障碍适配**：全部 HTML、CSS 与 JS 浓缩在单个 `leon-vasari-archive.html` 文件中，无需任何构建工具；支持移动端响应式布局及 `prefers-reduced-motion` 减弱动态效果设置。

---

## 🎞️ 收录片单（1958–1989）

| 年份 | 英文片名 | 日文片名 | 类型 | 时长 |
| :--- | :--- | :--- | :--- | :--- |
| 1958 | *The Silent Valley* | 静かな谷 (*Shizukana Tani*) | Drama | 104 min |
| 1962 | *The Blue Hour* | 青の刻 (*Ao no Toki*) | Romance | 97 min |
| 1964 | *River of Salt* | 塩の川 (*Shio no Kawa*) | Drama | 121 min |
| 1966 | *The Last Summer* | 最後の夏 (*Saigo no Natsu*) | Drama | 109 min |
| 1969 | *The Green Road* | 緑の道 (*Midori no Michi*) | Mystery | 101 min |
| 1971 | *Noon in Ashes* | 灰の正午 (*Hai no Shogo*) | Western | 112 min |
| 1973 | *The Observer* | 観察者 (*Kansatsusha*) | Thriller | 96 min |
| 1975 | *The Fallen Birds* | 落ちた鳥 (*Ochita Tori*) | Drama | 118 min |
| 1978 | *Light in the Storm* | 嵐の灯 (*Arashi no Hi*) | Drama | 127 min |
| 1981 | *The Long Tide* | 長い潮 (*Nagai Shio*) | Drama | 99 min |
| 1985 | *A Quiet War* | 静かな戦争 (*Shizukana Senso*) | Comedy | 103 min |
| 1989 | *Red Door* | 赤い扉 (*Akai Tobira*) | Thriller | 114 min |

---

## 🚀 本地预览

本项目为纯静态单文件网页，无需安装依赖：

1. 直接使用现代浏览器双击打开 `leon-vasari-archive.html`；
2. 或在项目目录下启动任意本地静态服务器：

```bash
# Python 3
python -m http.server 8000

# 或使用 Node.js
npx serve .
```

然后在浏览器访问 `http://localhost:8000/leon-vasari-archive.html`。

> **提示**：页面字体（Google Fonts）与封面/侧脊雪碧图素材通过远程 CDN 加载，预览时请保持网络连接正常。

---

## 📁 目录结构

```text
.
├── leon-vasari-archive.html   # 完整单文件源码（HTML + CSS + Vanilla JS）
└── README.md                  # 项目简介文档
```
