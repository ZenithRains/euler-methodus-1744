# Euler · *Methodus inveniendi* (1744)

Leonhard Euler 1744 年变分法奠基作 *Methodus inveniendi lineas curvas maximi minimive proprietate gaudentes sive solutio problematis isoperimetrici latissimo sensu accepti*（Eneström 编号 **E65**）的拉丁文 LaTeX 重排与矢量图重绘工程，由 Ruiyi Zhang 整理。

本仓库目前仅收录拉丁文版本（中文译稿另行维护，尚未完成）。全文在 AI 辅助下对照 1744 年初版扫描件校录并重绘插图，属于**工作稿**，尚未经过独立的逐字学术审校，欢迎对照原书提 Issue 或 PR 勘误。

> **English:** LaTeX retypesetting and TikZ vector figures for Leonhard Euler's *Methodus inveniendi* (1744, E65), transcribed from the first-edition scan with AI assistance. This is a working Latin edition; independent proofreading and errata reports are welcome.

## 下载与原书来源

- **拉丁文 PDF（212 页）**：[GitHub Release (`v0.1.0-latin-draft`)](https://github.com/ZenithRains/euler-methodus-1744/releases/tag/v0.1.0-latin-draft) · [镜像直链](https://zenithrains.github.io/files/euler-e65-latin-working-draft.pdf)
- **重排说明文章**：[Euler E65 重排版介绍](https://zenithrains.github.io/zh/notes/2026/09/euler-e65/)
- **1744 年初版扫描**：[Euler Archive E65](https://scholarlycommons.pacific.edu/euler-works/65/)（正文校录底本，331 页 PDF，SHA-256 见 `sources/source-manifest.json`）
- **同版高清馆藏**：[ETH-Bibliothek Zürich, Rar 4999](https://doi.org/10.3931/e-rara-1490)（扉页铜版图饰来源）

## 内容概览

- **全书范围**：原书六章 + 两篇附录（共 440 节，分节数依次为 66 / 71 / 47 / 42 / 76 / 25 / 97 / 16）、原书目录及拉丁文/法文装订说明。
- **插图**：全部 49 幅编号插图按原书图版用 TikZ 重绘（正文 21 幅、附录 28 幅，保留两套独立编号，统一排在书末）；扉页图饰由 ETH 馆藏扫描矢量化嵌入。
- **版式**：正文采用 EB Garamond，数学公式采用 Garamond-Math，页面底色为轻微暖纸色 `#FAF6ED`，保留原书页码边注与原始节号。

## 目录结构

| 路径 | 说明 |
| --- | --- |
| `tex/e65-complete.tex` | 全书主文件 |
| `tex/chapters/` | 分章校录正文 |
| `tex/figures/` | 49 幅 TikZ 矢量插图（`fig01`–`fig21`、`addfig01`–`addfig28`）及扉页图饰 |
| `editorial/` | 校录笔记、原印疑点（`errata-and-queries.md`）与构建质检记录 |
| `ocr/` | Tesseract 原始拉丁文 OCR 合并文本（`full-raw.txt`）与逐页清单，**未校订**，仅作参考 |
| `sources/` | 底本与字体哈希清单、ETH 扉页原图及元数据 |
| `scripts/` | 编译、结构检查、OCR 及图饰描摹脚本 |

关于底本考据、版权边界与公开仓库范围，详见 [PROVENANCE.md](PROVENANCE.md)、[RIGHTS.md](RIGHTS.md) 和 [PUBLICATION.md](PUBLICATION.md)。

## 本地编译

需要 TeX Live（本机在 TeX Live 2026 / LuaHBTeX 1.24.0 下验证）、LuaLaTeX，以及 EB Garamond、Garamond-Math 字体。编译**不需要**原书扫描 PDF：

```sh
sh scripts/build-complete.sh
```

生成的 PDF 位于 `output/pdf/Methodus inveniendi lineas curvas maximi minimive proprietate gaudentes.pdf`，构建日志在 `tmp/build/`。

如需运行结构和内容检查：

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python3 scripts/check-complete.py
```

若本地已从 Euler Archive 下载原书扫描件并希望一并校验底本哈希，可附加 `--require-source`。

<details>
<summary>可选工具：重跑 OCR 与扉页图饰描摹</summary>

- **OCR**：需 Python 3、Poppler（`pdftoppm`）及 Tesseract 拉丁语数据包（`lat`），运行 `python3 scripts/ocr.py --workers 4 && python3 scripts/assemble_ocr.py`。脚本支持断点续跑，默认跳过已有输出。
- **图饰描摹**：排版直接使用已提交的 `tex/figures/title-ornament.pdf`；如需从 `sources/e-rara/` 重新描摹，另需 Pillow、NumPy 和 Potrace。

</details>

## 参与勘误

欢迎对照原书扫描提交文字、公式、原印疑误或插图修正，具体格式见 [CONTRIBUTING.md](CONTRIBUTING.md)（请尽量附原书页码、节号和扫描依据）。

## 致谢与许可

- **底本与字体**：1744 年拉丁原文属公有领域；扉页图饰取自 ETH-Bibliothek Zürich（Public Domain Mark）；字体 EB Garamond 与 Garamond-Math 遵循 SIL OFL 1.1。
- **版式模板**：改编自 [Foadsf/vintage-latex](https://github.com/Foadsf/vintage-latex)（commit `5590119`），遵循 CC BY-SA 4.0。
- **AI 辅助披露**：校录、公式核对与重排过程由 GPT-6 辅助，部分早期清点与初稿由 GPT-5.6 Luna 辅助。
- **本仓库许可**：现代校录说明、版式与独立图形代码采用 [CC BY-SA 4.0](LICENSE)；`scripts/` 下的独立脚本采用 [MIT](LICENSES/MIT.txt)。详细范围见 [RIGHTS.md](RIGHTS.md)。
