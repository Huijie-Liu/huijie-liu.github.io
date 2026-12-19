# huijie-liu.github.io

Huijie Liu (Jay) 的个人主页 —— 一个手写的极简单页，无框架、无构建、无依赖，纯 HTML / CSS / JS。

- 网站：<https://huijie-liu.github.io/>
- GitHub：<https://github.com/Huijie-Liu>

## 文件结构

```
├── index.html        # 主页（样式与脚本全部内联）
├── 404.html          # 404 页
├── favicon.ico / favicon-*.png / apple-touch-icon.png / android-chrome-*.png
├── site.webmanifest  # PWA 图标配置
├── about.txt         # favicon 来源署名（Twemoji, CC-BY 4.0）
└── .gitignore
```

## 修改内容

- 名字、简介、链接：直接改 `index.html` 里的 `<section class="hero">`
- 配色与样式：`index.html` 顶部的 `:root` 变量（含 `[data-theme="dark"]` 深色配色）
- 时区显示：脚本里的 `timeZone: 'Asia/Shanghai'`，页脚文字里的 `Beijing`

## 本地预览

直接双击打开 `index.html` 即可，或在仓库根目录起一个静态服务：

```bash
python3 -m http.server 8000
```

## 部署

GitHub Pages 直接发布 `main` 分支根目录，推送到 `main` 后自动生效，无需任何构建步骤。
