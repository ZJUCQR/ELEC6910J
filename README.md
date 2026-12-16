<div align="center">

# ELEC6910J · Deep Reinforcement Learning

**深度强化学习课程笔记 ｜ 12 章正文 · 公式速查 · 期中模拟卷 · 原课件**

[![在线阅读](https://img.shields.io/badge/在线阅读-zjucqr.github.io-2f6552?style=for-the-badge)](https://zjucqr.github.io/ELEC6910J/)
[![Deploy](https://github.com/ZJUCQR/ELEC6910J/actions/workflows/pages.yml/badge.svg)](https://github.com/ZJUCQR/ELEC6910J/actions/workflows/pages.yml)
[![MkDocs Material](https://img.shields.io/badge/MkDocs-Material-526CFE?logo=materialformkdocs&logoColor=white)](https://squidfunk.github.io/mkdocs-material/)
[![KaTeX](https://img.shields.io/badge/Math-KaTeX-329894)](https://katex.org/)
[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?logo=python&logoColor=white)](https://www.python.org/)

</div>

---

> HKUST ECE · ELEC6910J。笔记按讲次整理，每章先讲清直觉，再给公式、例题与检查题答案；
> 公式一律使用 $R_{t+1}$ 记号，终止态单独说明，手算例题全部给出中间步骤。

## ✨ 里面有什么

| | 内容 | 说明 |
| :--: | --- | --- |
| 📖 | **[12 章笔记](https://zjucqr.github.io/ELEC6910J/)** | Bandits → MDP → Bellman → DP → Monte-Carlo → TD，每章附检查题答案 |
| 🧮 | **[公式速查](https://zjucqr.github.io/ELEC6910J/#formulas)** | 概率、回报、Bellman、DP、MC、TD、SARSA/Q-learning 的统一记号汇总 |
| 📝 | **[期中模拟卷](https://zjucqr.github.io/ELEC6910J/mock-exam/)** | 100 分：16 单选 + 8 填空 + 8 计算，逐题折叠解答 |
| 🗂️ | **[原课件下载](https://zjucqr.github.io/ELEC6910J/#slides)** | 7 份官方 PDF，正文引用的原图直接从 PDF 渲染 |
| ✂️ | **[Cheat Sheet](https://zjucqr.github.io/ELEC6910J/#midterm)** | A4 双面横排，PDF 直接打印，DOCX 可自行增删 |
| 📐 | **[作业解答](homework/)** | Homework 1–2 的题面与解答 PDF |

## 🚀 本地运行

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m mkdocs serve        # http://127.0.0.1:8000
```

发布前自检（CI 用的是同一条命令）：

```sh
python -m mkdocs build --strict
```

`--strict` 会检查内部链接、锚点，并校验课件 PDF 的 SHA-256。推送 `main` 后 GitHub Actions 自动构建并发布到 Pages。

## 🗺️ 目录结构

| 路径 | 用途 |
| --- | --- |
| `docs/index.md` | 分数构成、考试安排、公式速查、课件下载 |
| `docs/mock-exam.md` | 期中模拟卷与逐题解答 |
| `docs/chapters/` | 12 章笔记与答案 |
| `docs/assets/pdf/` | 7 份课件 PDF，每份只保存一次 |
| `docs/assets/exam/` | 期中 cheat sheet（PDF / DOCX） |
| `docs/assets/figures/` | 课件截图与模拟卷 SVG，模拟卷图用 `mock-` 前缀 |
| `docs/assets/theme/` | 页面样式 `site.css` 与交互脚本 `site.js` |
| `docs/assets/math/` | KaTeX 渲染文件、许可证与字体 |
| `homework/` | 作业题面与解答 PDF（代码与 `.tex` 源文件不入库） |
| `course.json` | 课件页数、章节范围与 SHA-256 |
| `hooks.py` | 构建钩子：渲染课件图片、校验 PDF、生成旧链接跳转 |

依赖统一放在 `requirements.txt`；`site/`、`__pycache__/` 是可删除的构建产物。

## 🛠️ 编辑约定

正文引用课件原图，用讲次加页码，构建时自动渲染：

```text
{{ slide lec01-02 16 | 房价回归 }}
```

- 截图按“讲次＋页码”保存在 `docs/assets/figures/`，只保留正文实际引用的图片。
- **更换 PDF 时同步 `course.json` 里的页数和 SHA-256**，否则 `--strict` 构建会直接失败。
- 作业目录只公开 PDF，`.py` 与 `.tex` 已在 `.gitignore` 中忽略。

---

<div align="center">

课件及原图版权见[首页资料说明](https://zjucqr.github.io/ELEC6910J/#sources) ｜ 推荐教材：Sutton &amp; Barto, *Reinforcement Learning: An Introduction*

问题与勘误欢迎提 [Issue](https://github.com/ZJUCQR/ELEC6910J/issues)

</div>
