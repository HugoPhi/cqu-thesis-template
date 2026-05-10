# 重庆大学本科毕业论文 LaTeX 模板

基于 `ctexart` 与 `cquthesis.sty` 的重庆大学本科毕业论文模板，集成 [aigcpass](https://github.com/HugoPhi/aigcpass) AIGC 降重工具链。

## 前置要求

| 工具 | 用途 | 安装 |
|------|------|------|
| MacTeX / TeX Live | XeLaTeX 编译 | `brew install --cask mactex` |
| Inkscape | SVG 转 PDF/ EPS（`\includesvg` 需要） | `brew install --cask inkscape` |
| Python 3 | aigcpass / cqupp | 系统自带 |
| icdiff | aigcpass 分屏对比（可选） | `brew install icdiff` |

> **Inkscape**：编译时 xelatex 通过 `--shell-escape` 调用 `inkscape` 将 SVG 转为 PDF/ EPS，请确保 `inkscape` 在 PATH 中。macOS 下 `brew install --cask inkscape` 即可，Windows/Linux 可从 [inkscape.org](https://inkscape.org) 下载。

## 快速开始

```bash
# 1. 克隆仓库（注意 --recurse-submodules）
git clone --recurse-submodules <repo-url> mythesis
cd mythesis

# 2. 安装 Python 依赖
pip3 install -r requirements.txt --break-system-packages

# 3. 初始化 aigcpass job
python3 cqupp init -j mythesis

# 4. 关联外部资源（图片等）
python3 cqupp add-link figures /path/to/your/figures

# 5. 编辑论文 — 直接修改 paper/main.tex

# 6. 编译
cd paper && make pdf
```

仓库自带 `figures_for_demo/` 目录供演示，已通过软链接 `paper/figure -> ../figures_for_demo` 关联。

## 设计思路

本仓库的使用方式是 **直接在 `paper/` 中撰写与编译论文**。不需要复制模板——`paper/` 本身就是一份可直接编译的完整论文骨架。

`cqupp` 脚手架负责两件事：
1. 在 aigcpass 中创建 job，将 job 的 `main.tex` 软链接到 `paper/main.tex`，使 aigcpass 可直接操作你的论文
2. 在 `paper/` 中创建外部资源软链接，将图片等大体积目录放在仓库外部

```
.
  cqupp                 # 项目脚手架 CLI
  requirements.txt      # Python 依赖
  paper/                # 论文目录（直接在此撰写与编译）
    main.tex              # 主文件
    Makefile              # 编译脚本
    cquthesis.sty         # 重大学位论文样式
    gbt7714.sty/.bst      # 国标参考文献
    references.bib        # 参考文献库
    logo.png              # 标题页 logo
    Font/                 # 中文字体
    build/                # 编译输出
  figures_for_demo/     # 示例图片目录
  aigcpass/             # AIGC 降重工具（git submodule）
    jobs/<jobid>/         # job 工作目录
      main.tex → 软链接到 paper/main.tex
```

## cqupp 命令

### `cqupp init -j <jobid>`

在 `aigcpass/jobs/` 下创建 job，并将 job 的 `main.tex` 软链接到 `paper/main.tex`。

```bash
python3 cqupp init --jobid mythesis
```

### `cqupp add-link <name> <target>`

在 `paper/` 中创建指向外部资源的软链接：

```bash
python3 cqupp add-link figures ~/Documents/assets/figures
python3 cqupp add-link drawio  ~/Documents/assets/drawio
```

### `cqupp info`

查看当前仓库状态与 paper/ 中的已有软链接。

## 编译

```bash
cd paper
make pdf     # xelatex → bibtex → xelatex → xelatex
make clean   # 清理编译产物
```

编译完成后 `main.pdf` 软链接到 `build/main.pdf`。

## AIGC 降重工作流

### Stage 1 — 提取标记

将 HTML 检测报告放入 `aigcpass/jobs/<jobid>/report/`：

```bash
python3 aigcpass/aigcpass.py stage1 --jobid mythesis
```

自动解析 HTML 紫色标记、在 `paper/main.tex` 中插入 `% AIGC_BEGIN_{N}` / `% AIGC_END_{N}`，输出 `input_fragments.txt`。

### 降重

将 `input_fragments.txt` 送降重工具（推荐 [kuaipaper.com](https://kuaipaper.com)），结果保存为：

```
aigcpass/jobs/mythesis/report/AIGC片段优化.txt
```

### Stage 2 — 适配还原

```bash
python3 aigcpass/aigcpass.py stage2 --jobid mythesis --concurrency 3
```

LLM API 将纯文本映射回 LaTeX，自动验证段落结构、引用完整性、环境配对。

### 审阅 & 应用

```bash
# 分屏对比
python3 aigcpass/aigcpass.py diff \
  --csv aigcpass/jobs/mythesis/result/stage2/疑似AIGC片段_待确认.csv \
  -t 原片段 修改后片段

# 应用到 paper/main.tex
python3 aigcpass/aigcpass.py apply --jobid mythesis
```

详细用法见 [aigcpass/README.md](aigcpass/README.md)。

## 恢复

```bash
# 回到 Stage 1 之前
cp aigcpass/jobs/<jobid>/result/stage1/main.tex.bak paper/main.tex

# 回到 Stage 2 之前
cp aigcpass/jobs/<jobid>/result/stage2/main.tex.bak paper/main.tex
```

## License

aigcpass 遵循其原仓库许可。模板样式文件（`cquthesis.sty`、`gbt7714` 系列）遵循各自原始许可。
