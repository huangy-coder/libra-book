# 利润黑洞：房建公司工地物料管理实战指南

[![Deploy MkDocs](https://github.com/huangy-coder/libra-book/actions/workflows/deploy-pages.yml/badge.svg)](https://github.com/huangy-coder/libra-book/actions/workflows/deploy-pages.yml)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

> **在线阅读**：[https://huangy-coder.github.io/libra-book/](https://huangy-coder.github.io/libra-book/)

本书面向房建公司管理者、项目经理、物资总监、内控审计及智慧工地架构师，以**“猫鼠游戏”**的双重视角，复盘 1998–2021 年中国房地产开发大周期下的工地物料防偷盗技术演进与攻防实战。

## 全书章节规划

- **序言**
- **第一章**：猫鼠游戏（1998–2021 技术演进与猫鼠博弈产物）
- **第二章**：老鼠自述（紧扣时间线，从“老鼠”视角复盘如何一步步攻破工地防盗体系）

## 技术栈

本项目采用与 [`bojieli/ai-agent-book`](https://bojieli.github.io/ai-agent-book/) 相同的文档发布技术栈：

- **静态站点引擎**：[MkDocs](https://www.mkdocs.org/) + [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)
- **图表与公式**：原生支持 Mermaid 流程图与 MathJax 数学公式
- **自动部署**：GitHub Actions（`.github/workflows/deploy-pages.yml`）推送至 `main` 分支后自动构建并发布到 GitHub Pages

## 本地预览

```bash
uv venv .venv
source .venv/bin/activate
uv pip install -r requirements-docs.txt
mkdocs serve
```

启动后在浏览器访问 `http://127.0.0.1:8000/libra-book/` 即可实时预览。

## 开源协议

本项目基于 [Apache-2.0 License](LICENSE) 开源。
