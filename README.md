# my-docs

本项目是「开源软件开发」课程实验七的实践项目，使用 MkDocs（Material 主题）构建静态技术文档，并通过 GitHub Actions 自动部署到 GitHub Pages。

## 项目用途

- 记录开源软件开发课程的实验过程与个人学习成果
- 演示使用 Markdown 编写技术文档、使用 MkDocs 生成静态网站
- 演示通过 GitHub Actions 自动构建并部署到 `gh-pages` 分支

## 项目结构

```text
my-docs/
├── docs/                 # Markdown 源文档
│   ├── index.md          # 首页
│   ├── about.md          # 关于本项目
│   ├── guide.md          # 使用指南
│   └── api.md            # API 参考
├── .github/workflows/
│   └── deploy.yml        # GitHub Actions 自动部署工作流
├── mkdocs.yml            # MkDocs 站点配置
└── README.md
```

## 网站地址

https://xiao-yi-git.github.io/my-docs/

## 本地预览（可选）

```bash
pip install mkdocs-material
mkdocs serve
```
