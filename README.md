# My Notes - 个人知识库

基于 Hexo + Fluid 主题搭建的个人博客/知识库网站。

## 🚀 快速开始

### 环境要求

- Node.js >= 14.0
- npm >= 6.0
- Git

### 安装依赖

```bash
cd blog
npm install
```

### 本地预览

```bash
# 启动本地服务器
npm run server
# 或
hexo server

# 访问 http://localhost:4000
```

### 创建新文章

```bash
# 创建新文章
hexo new "文章标题"

# 创建新页面
hexo new page "页面名称"

# 创建草稿
hexo new draft "草稿标题"
```

### 生成静态文件

```bash
npm run build
# 或
hexo generate
```

### 部署

```bash
npm run deploy
# 或
hexo deploy
```

## 📁 目录结构

```
blog/
├── _config.yml          # Hexo 主配置文件
├── _config.fluid.yml    # Fluid 主题配置文件
├── package.json         # 项目依赖
├── scaffolds/           # 文章模板
│   ├── draft.md
│   ├── page.md
│   └── post.md
├── source/              # 源文件目录
│   ├── _posts/          # 文章目录
│   ├── about/           # 关于页面
│   ├── categories/      # 分类页面
│   ├── tags/            # 标签页面
│   ├── links/           # 友链页面
│   └── img/             # 图片资源
├── themes/              # 主题目录
└── public/              # 生成的静态文件（自动生成）
```

## 📝 文章格式

文章使用 Markdown 格式，头部需要包含 Front-matter：

```markdown
---
title: 文章标题
date: 2026-01-05 10:00:00
tags:
  - 标签1
  - 标签2
categories:
  - 分类名称
index_img: /img/cover.png
excerpt: 文章摘要
---

文章正文内容...
```

## ⚙️ 配置说明

### 站点配置 (_config.yml)

- `title`: 网站标题
- `subtitle`: 副标题
- `description`: 网站描述
- `author`: 作者名称
- `language`: 语言设置（zh-CN）
- `url`: 网站地址

### 主题配置 (_config.fluid.yml)

- `navbar`: 导航栏配置
- `index`: 首页配置
- `post`: 文章页配置
- `about`: 关于页配置
- `dark_mode`: 暗色模式
- `color`: 颜色配置

## 🌐 部署到 GitHub Pages

1. 创建 GitHub 仓库：`username.github.io`

2. 修改 `_config.yml` 中的部署配置：

```yaml
deploy:
  type: git
  repo: https://github.com/username/username.github.io.git
  branch: gh-pages
```

3. 执行部署命令：

```bash
hexo clean && hexo deploy
```

## 📚 常用命令

| 命令 | 说明 |
|------|------|
| `hexo new "title"` | 创建新文章 |
| `hexo new page "name"` | 创建新页面 |
| `hexo generate` / `hexo g` | 生成静态文件 |
| `hexo server` / `hexo s` | 启动本地服务器 |
| `hexo deploy` / `hexo d` | 部署网站 |
| `hexo clean` | 清除缓存和生成的文件 |

## 🔗 相关链接

- [Hexo 官方文档](https://hexo.io/zh-cn/docs/)
- [Fluid 主题文档](https://hexo.fluid-dev.com/docs/)
- [Markdown 语法指南](https://www.markdownguide.org/)

## 📄 License

MIT License

