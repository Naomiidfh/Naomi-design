# Naomi · Portfolio

静态作品集网站（纯 HTML + CSS + JS，无构建、无依赖）。

## 目录结构

```
naomi-portfolio/
├── index.html      ← 页面主体（44 KB）
├── .nojekyll       ← 跳过 Jekyll 处理（可选，漏传也不影响）
├── README.md
└── assets/         ← 36 张图片
    ├── portrait.jpg         肖像
    └── photo-01.jpg … photo-35.jpg    35 张作品图（编号对应文案文档）
```

所有资源均为相对路径，放在 `用户名.github.io/仓库名/` 这类子目录下同样正常运行。
路由使用 URL hash（`#topic-3`、`#topic-3/12`），不会触发 404。

## 部署到 GitHub Pages

1. 新建 Public 仓库（仓库名建议 `naomi-portfolio`）
2. 把 **index.html、assets/ 文件夹**传到仓库根目录（先解压 zip，不要上传 zip）
3. Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`、目录 `/ (root)` → Save
4. 等 1–2 分钟，访问 `https://<用户名>.github.io/<仓库名>/`

> 私有仓库需要 GitHub Pro 才能开启 Pages，公开仓库免费。
