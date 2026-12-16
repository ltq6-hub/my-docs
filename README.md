# my-docs 开源软件开发课程文档

本项目基于 MkDocs 构建静态技术文档网站，使用 Material 主题，并通过 GitHub Actions 在推送 main 分支时自动构建文档，将静态文件部署到 GitHub Pages。

## 项目用途

- 记录开源软件开发课程的实验过程与个人学习成果
- 演示 Markdown 文档编写、MkDocs 站点配置与 CI/CD 自动部署流程

## 目录结构

```
my-docs/
├── docs/
│   ├── index.md      # 首页
│   ├── about.md      # 关于本项目
│   ├── guide.md      # 使用指南
│   └── api.md       # API 参考
├── .github/
│   └── workflows/
│       └── deploy.yml # 自动部署工作流
├── mkdocs.yml        # MkDocs 站点配置
└── README.md
```

## 本地预览

```bash
pip install mkdocs-material
mkdocs serve
```

## 网站地址

部署完成后通过 GitHub Pages 访问：https://ltq6-hub.github.io/my-docs/

## 个人信息

- 班级：2024级计算机科学与技术4班
- 姓名：刘天晴
- 学号：202403050414
