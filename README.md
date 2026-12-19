# huijie-liu.github.io

Huijie Liu 的个人主页 —— 一个极简的单页介绍，Hugo 构建，GitHub Actions 自动部署到 GitHub Pages。

## 修改内容

- 简介正文和链接：`content/_index.md`（front matter 里的 `links` 会渲染成页面底部的链接）
- 站点标题、描述：`hugo.yaml`
- 样式和页面结构：`layouts/index.html`

## 本地开发

```bash
hugo server          # 本地预览 http://localhost:1313
hugo --gc --minify   # 构建到 public/
```

## 部署

推送到 `main` 分支即可，GitHub Actions 会自动构建并部署（`.github/workflows/hugo.yaml`）。

## 目录结构

```
├── content/_index.md        # 简介文字与链接
├── layouts/index.html       # 首页模板
├── layouts/404.html         # 404 页
├── static/                  # favicon 等静态资源
├── hugo.yaml                # Hugo 配置
└── .github/workflows/hugo.yaml
```

## 相关链接

- 网站：<https://huijie-liu.github.io/>
- GitHub：<https://github.com/Huijie-Liu>
