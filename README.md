# mybib4tpami

> Format references from `.bib`, `.docx`, `.pdf`, or `.tex` files, or format a single reference, in **IEEE (TPAMI) style**. This installable Agent Skill works out of the box in Claude Code and Codex and can be shared within a lab.

> 把 `.bib` / `.docx` / `.pdf` / `.tex` / 单条参考文献，整理成 **IEEE（TPAMI）标准引用格式**。
> 一个可装的 Agent Skill：Claude Code、Codex 通用，装上就能用，实验室内部可以直接共享。

![license](https://img.shields.io/badge/license-MIT-blue)
![platform](https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20Windows(WSL)-lightgrey)
![agent](https://img.shields.io/badge/agent-Claude%20Code%20%7C%20Codex-green)

---

## Contents / 目录

- [What It Solves / 它解决什么问题](#what-it-solves--它解决什么问题)
- [Quick Start / 快速开始](#quick-start--快速开始)
- [Usage / 怎么用](#usage--怎么用)
- [How It Works / 它内部做了什么](#how-it-works--它内部做了什么)
- [Repository Layout / 目录结构](#repository-layout--目录结构)
- [Dependencies / 依赖](#dependencies--依赖)
- [FAQ / 常见问题](#faq--常见问题)
- [Customization / 自定义](#customization--自定义)
- [Known Limitations / 已知局限](#known-limitations--已知局限)

---

## What It Solves / 它解决什么问题

When submitting to TPAMI or another IEEE journal, several recurring bibliography formatting issues are time-consuming to fix by hand and easy to miss.

投 TPAMI / IEEE 期刊时，参考文献格式的坑集中在几处，手工改既慢又容易漏：

| Original input<br>你原来的写法 | After formatting (actual `IEEEtran.bst` rendering)<br>整理后（`IEEEtran.bst` 实际渲染） |
|---|---|
| `booktitle = {Proceedings of the Conference on Advances in Neural Information Processing Systems (NeurIPS)}` | `in Proc. Adv. Neural Inf. Process. Syst., 2019, pp. 11761–11771.` |
| `pages = {1693–1704}` (Unicode en dash)<br>`pages = {1693–1704}`（Unicode 连字符） | The style treats this as a single page, `p. 1693–1704`. Use ASCII `--` to render `pp. 1693–1704`.<br>会被 bst 误判成单页 `p. 1693–1704`；改成 ASCII `--` 才输出 `pp. 1693–1704` |
| `title = {MOPO: Model-Based Offline Policy Optimization}` | Without case protection this renders as `"Mopo: Model-based offline policy optimization,"`. Protect the acronym as `{MOPO}`.<br>不加保护会被折成 `"Mopo: Model-based offline policy optimization,"`；用 `{MOPO}` 保护后正确 |
| `journal = {arXiv preprint arXiv:2004.07219}` | `..., 2020, arXiv: 2004.07219.` |
| `pages = {15260-15274}` | `pp. 15260–15274` (en dash)<br>`pp. 15260–15274`（en dash，不是短横） |

The skill bundles the formatting rules, abbreviation tables, validation scripts, and a two-agent A/B review workflow. **Just give it your files.**

这个 skill 把这些规则、缩写表、校验脚本和一套 A/B 双智能体审核流程打包在一起，**你只需要把文件丢给它**。

Design principles

几条设计原则：

- **Never fabricate metadata.** Mark authors, pages, or years that cannot be verified as `[待核实]` (needs verification).

  **绝不臆造**：作者、页码、年份查不到就标 `[待核实]`，不拿"看起来合理"的数字填坑。
- **Ask for the output format first.** Choose BibTeX, Word, Markdown, or direct output before processing starts.

  **先问再用**：动手前一定先问你要哪种交付格式（BibTeX / Word / Markdown / 直接输出）。
- **Make the output verifiable.** Run static checks on the `.bib` output and, when TeX is installed, compile it and inspect the `.bbl`.

  **可验证**：输出 `.bib` 会跑静态校验，本机有 TeX 就真编译一遍核对 `.bbl`。

---

## ⚡ One-Click Install via Agensi / 通过 Agensi 一键安装

[![bib4tpami on Agensi](https://img.shields.io/badge/Agensi-bib4tpami%3A%20Academic%20Reference%20%26%20IEEE%20BibTeX%20Formatter-1f6feb?style=for-the-badge)](https://www.agensi.io/r/DUXIN5718?to=/skills/bib4tpami-academic-reference-ieee-bibtex-formatter&utm_source=github)

Prefer a ready-to-use, maintained package that installs directly into **Claude Code, Cursor, Windsurf, or GitHub Copilot** with zero manual configuration? Get **[bib4tpami on Agensi](https://www.agensi.io/r/DUXIN5718?to=/skills/bib4tpami-academic-reference-ieee-bibtex-formatter&utm_source=github)** ($2 one-time) for instant setup—it automates PDF/Word extraction, DBLP & IEEE Xplore metadata verification, and IEEE TPAMI venue abbreviations out of the box, while directly supporting ongoing maintenance of this open-source project.

希望免去手动配置，直接一键安装到 **Claude Code、Cursor、Windsurf 或 GitHub Copilot** 中开箱即用？欢迎通过 **[Agensi 获取 bib4tpami 完整技能包](https://www.agensi.io/r/DUXIN5718?to=/skills/bib4tpami-academic-reference-ieee-bibtex-formatter&utm_source=github)**（$2 一次性买断），内置 PDF/Word 参考文献提取、DBLP 与 IEEE Xplore 官方元数据核验及 IEEE TPAMI 期刊会议标准缩写规则，您的支持也将直接用于本开源项目的持续维护与规则库更新。

---

## Quick Start / 快速开始

Clone the repository first.

先拿到仓库：

```bash
git clone https://github.com/duxin0618/bib4tpami.git
mv bib4tpami mybib4tpami
cd mybib4tpami
```

### 1. Claude Code

```bash
mkdir -p ~/.claude/skills
cp -r . ~/.claude/skills/mybib4tpami
```

On Windows, use PowerShell.

Windows（PowerShell）：

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills\mybib4tpami"
Copy-Item -Recurse * "$env:USERPROFILE\.claude\skills\mybib4tpami"
```

Restart Claude Code or open a new session, then run the following command.

重启 Claude Code（或新开一个会话），然后：

```
/mybib4tpami
```

You can also ask Claude Code to “convert this BibTeX file to IEEE format.” The skill's `description` can trigger it automatically.

也可以不敲命令，直接说「帮我把这个 bib 改成 IEEE 格式」——它会靠 `description` 自动触发。

### 2. Codex

Codex uses the same Agent Skills standard, with `SKILL.md` and optional `scripts/` and `references/` directories. Install this repository as is, **without editing any files**.

Codex 用的是同一套 Agent Skills 标准（`SKILL.md` + 可选 `scripts/`、`references/`），本仓库可以直接放进去，**不需要改任何文件**。

```bash
# User-level installation for all projects / 用户级：所有项目都能用
mkdir -p ~/.agents/skills
cp -r . ~/.agents/skills/mybib4tpami
```

Older Codex versions look in `~/.codex/skills/`. Install a copy in both directories for compatibility.

较早的 Codex 版本读的是 `~/.codex/skills/`，两个都放一份最省事：

```bash
mkdir -p ~/.codex/skills && cp -r . ~/.codex/skills/mybib4tpami
```

Use any of the following ways to invoke the skill.

调用方式（任选其一）：

- Explicitly mention `$mybib4tpami` in the input box.

  在输入框里 `$mybib4tpami` 显式提及；
- Open the skill menu with `/skills` and select the skill.

  `/skills` 打开技能菜单选它；
- Describe what you need and let the skill's `description` match your request.

  直接描述需求，靠 `description` 自动匹配。

> Codex requires only `name` and `description` in the frontmatter. It ignores the additional `version`, `author`, and `tags` fields.
> Codex lacks the `AskUserQuestion` tool, so it presents the initial format choice as a **numbered list in chat** with the same options.

> Codex 只要求 frontmatter 里有 `name` 和 `description`，本仓库多出来的 `version` / `author` / `tags` 会被忽略，不影响使用。
> 另外 Codex 没有 `AskUserQuestion` 工具，第一步的格式选择会退化成**编号选项的文字提问**，效果一样。

### 3. Share with Your Lab (Recommended) / 整个实验室一起用（推荐）

Put the skill in **your paper repository** so everyone in the lab gets it when they clone the repository.

不必每个人都去装一遍：把 skill 放进**论文仓库**里，队友 clone 下来就自带。

```bash
cd your-paper-repo
mkdir -p .claude/skills .agents/skills
cp -r /path/to/mybib4tpami .claude/skills/     # Project-level Claude Code installation / Claude Code 项目级
cp -r /path/to/mybib4tpami .agents/skills/     # Project-level Codex installation / Codex 项目级
git add .claude .agents && git commit -m "add mybib4tpami skill"
```

---

## Usage / 怎么用

### Supported Inputs / 支持的输入

| Input<br>你给它 | How the skill handles it<br>它怎么处理 |
|---|---|
| `.bib` | Parses the file directly and **preserves every citation key and uncited entry**.<br>直接解析，**保留全部 cite key 和未被引用的条目**（不会帮你删条目） |
| `.docx` / `.doc` / `.rtf` / `.odt` | Extracts text with `textutil` or `pandoc`. For a complete paper, keeps only the text between `REFERENCES` and `Appendix`.<br>`textutil` / `pandoc` 抽文本；若是整篇论文，只截取 `REFERENCES` 到 `Appendix` 之间 |
| `.pdf` | Tries `pdftotext`, macOS PDFKit, then `pypdf`. Repairs words split at line endings and removes page headers and numbers.<br>`pdftotext` → macOS PDFKit → `pypdf` 逐级降级；自动处理行尾断词、剔除页眉页码 |
| `.tex` | Extracts `\bibitem` entries from `thebibliography`. For `\bibliography{}`, asks for the `.bib` file.<br>抽取 `thebibliography` 里的 `\bibitem`（用 `\bibliography{}` 的会提示你直接给 `.bib`） |
| Pasted text or a single reference<br>粘贴的一段文本 / 单条文献 | Processes the text directly. For a single reference, returns the result without launching subagents.<br>直接用，单条不启子代理，直接给结果 |

### Invocation Examples / 调用示例

```
/mybib4tpami Normalize refs.bib and export it to Word
```

```
/mybib4tpami 帮我把 refs.bib 规范化，导出 Word
```

```
/mybib4tpami Reformat the references in this PDF in IEEE style
```

```
/mybib4tpami 这篇 PDF 的参考文献要重排成 IEEE 格式
```

```
/mybib4tpami S. Fujimoto, D. Meger, D. Precup, "Off-policy deep reinforcement learning
without exploration," ICML 2019, pp. 2052-2062
```

### Four Output Formats / 四种交付格式

On first invocation, the skill offers four output formats. It skips the question if your message already specifies a format.

第一次调用它会弹出四个选项（如果你在消息里已经说清楚要哪种，它会跳过提问）：

| Option<br>选项 | Output<br>产物 | When to use it<br>适用场景 |
|---|---|---|
| **BibTeX file**<br>**BibTeX 文件** | `<original-name>_ieee.bib`<br>`<原名>_ieee.bib` | Continue compiling with `\bibliography{}`.<br>继续用 `\bibliography{}` 编译 |
| **Word document**<br>**Word 文档** | `<original-name>_references.docx`<br>`<原名>_references.docx` | Share with collaborators who do not use LaTeX. Uses Times New Roman 10 pt, a 0.25-inch hanging indent, and italic journal names.<br>给不写 LaTeX 的合作者；Times New Roman 10 pt、0.25 英寸悬挂缩进、期刊名斜体 |
| **Markdown** | `<original-name>_references.md`<br>`<原名>_references.md` | Paste into a README, Notion page, or GitHub issue.<br>放 README、Notion、GitHub issue |
| **Direct output**<br>**直接输出** | Numbered `[1] [2] …` list in chat<br>聊天里的 `[1] [2] …` 列表 | Copy into an existing reference list.<br>复制粘贴进现成的参考文献表 |

The delivery includes a summary of the metadata verified or corrected, such as page ranges, authors, and years, so you can review the changes.

交付时还会附一段「本次核实/修正了什么」，把动过的页码、作者、年份列出来，方便你复核。

---

## How It Works / 它内部做了什么

```
Step 0  Ask which output format to use (one of four, required).
        问你要哪种格式（四选一，强制）
  ↓
Step 1  Extract input from BibTeX, Word, PDF, TeX, or plain text.
        抽输入：bib / docx / pdf / tex / 纯文本
  ↓
Step 2  Normalize fields and look up missing data (DBLP → PMLR/NeurIPS/OpenReview → ACM DL → IEEE Xplore).
        归一化字段；缺的先联网查（DBLP → PMLR/NeurIPS/OpenReview → ACM DL → IEEE Xplore）
        Mark missing data as [待核实] (needs verification).
        查不到 → 标 [待核实]，不编造
  ↓
Step 3  Apply IEEE rules for author initials, venue abbreviations, en dashes, and arXiv citations.
        套 IEEE 规则（作者缩写、期刊/会议缩写、en dash、arXiv 写法…）
  ↓
Step 4  For ≥3 references or a full .bib file, Agent A rewrites and Agent B reviews in read-only mode, for up to two rounds.
        ≥3 条或整个 .bib → A 智能体改写 + B 智能体只读审核，最多 2 轮
        For one or two references, use the checklist directly.
        1~2 条 → 自己按清单过一遍
  ↓
Step 5  Check BibTeX with validate_bib.sh (optionally compile it) and text with check_style.sh.
        验证：`.bib` 跑 validate_bib.sh（+ 可选真编译）；文本跑 check_style.sh
  ↓
Step 6  Deliver in the selected format.
        按格式交付
```

**Why use two agents?** Many formatting mistakes look fine in the source and render incorrectly. Agent B reviews Agent A's output against the bibliography style rules in read-only mode, catching issues such as missing braces around `{MOPO}` and Unicode dashes in page ranges. This works better than having the same model review its own changes.

**为什么不直接让一个模型改？** 因为格式错误大多是"看着对但渲染错"——B 智能体只读不写，专门拿着 bst 规则去挑 A 的刺（比如 `{MOPO}` 没加花括号、页码用了 Unicode 连字符），比同一个模型自审有效得多。

---

## Repository Layout / 目录结构

```
mybib4tpami/
├── SKILL.md                       # Workflow (Steps 0–6 and A/B prompt templates) / 主流程（Step 0–6 + A/B 提示词模板）
├── README.md                      # This file / 就是你正在看的这个
├── references/
│   ├── ieee-style-rules.md        # Condensed IEEE Reference Guide with basic formats by reference type / IEEE Reference Guide 精炼版：各类文献的 Basic Format
│   ├── bibtex-field-guide.md      # IEEEtran.bst v1.14 field conventions and common pitfalls / IEEEtran.bst v1.14 的字段写法与坑（最容易踩）
│   ├── venue-abbreviations.md     # Conference, journal, and publisher abbreviations / 会议 / 期刊 / 出版社缩写对照表
│   ├── review-checklist.md        # Agent B review checklist / B 智能体的审核清单
│   └── examples.md                # Real before-and-after examples with five metadata corrections / 真实 before/after（含 5 处元数据纠错）
└── scripts/
    ├── extract_text.sh            # Extract BibTeX, Word, PDF, or TeX input / 输入抽取：bib / docx / pdf / tex
    ├── pdftext.swift              # macOS PDF extraction fallback (PDFKit) / macOS PDF 抽取兜底（PDFKit）
    ├── validate_bib.sh            # Static BibTeX validation (exit 1 on errors) / .bib 静态校验，有 error 就 exit 1
    ├── check_style.sh             # Check rendered text formatting (exit 1 on errors) / 渲染后文本的格式断言，有 error 就 exit 1
    └── to_docx.sh                 # Export references to .docx (RTF via textutil, or pandoc) / 参考文献列表 → .docx（RTF → textutil，或 pandoc）
```

You can run the scripts directly, independently of the skill.

脚本都可以单独跑，不依赖 skill：

```bash
./scripts/validate_bib.sh refs.bib       # Passes only with zero errors / 0 error 才 PASS
./scripts/check_style.sh refs.txt        # Each entry starts with [n] / 每条以 [n] 开头
./scripts/extract_text.sh paper.pdf
./scripts/to_docx.sh refs.txt out.docx   # One reference per line, with asterisks for italics / refs.txt 每行一条，*斜体* 用星号标
```

---

## Dependencies / 依赖

| Feature<br>功能 | Dependency<br>依赖 | Fallback<br>缺失时 |
|---|---|---|
| Read `.docx/.doc/.rtf`<br>读 `.docx/.doc/.rtf` | `textutil` (included with macOS) or `pandoc`<br>`textutil`（macOS 自带）或 `pandoc` | Asks you to save as `.txt`.<br>提示先另存为 `.txt` |
| Read `.pdf`<br>读 `.pdf` | Any of `pdftotext`, macOS `swift`, or Python `pypdf`<br>`pdftotext` / macOS `swift` / Python `pypdf`，任一即可 | Asks you to paste the text.<br>提示粘贴文本 |
| Export `.docx`<br>输出 `.docx` | `textutil` 或 `pandoc` | Offers Markdown output.<br>提示改用 Markdown |
| Verify by compiling<br>编译验证 | `pdflatex` + `bibtex` + `IEEEtran.bst` | Runs static checks.<br>退化为静态校验 |

Every feature **degrades gracefully and explains why**. On Linux, install the recommended tools with `apt install poppler-utils pandoc`. On Windows, use WSL or Git Bash.

全部**优雅降级并说明原因**，不会静默失败。Linux 上建议 `apt install poppler-utils pandoc`，Windows 建议在 WSL 或 Git Bash 里跑。

---

## FAQ / 常见问题

**Q: Why hasn't my PDF bibliography changed after editing the `.bib` file?**\
A: The `.bbl` is an intermediate file. Regenerate it by running `bibtex <main> && pdflatex <main> && pdflatex <main>`.

**Q：改完 `.bib` 了，但 PDF 里的参考文献没变？**\
A：`.bbl` 是中间产物，需要重跑：`bibtex <main> && pdflatex <main> && pdflatex <main>`。

**Q: Will it make up authors or page numbers?**\
A: Unverifiable data is marked `[待核实]` (needs verification) and flagged in the delivery notes for your decision.

**Q：它会不会瞎编作者和页码？**\
A：不会。查不到出处就写 `[待核实]` 并在交付说明里点出来，由你决定。

**Q: Can I use it for ICRA instead of TPAMI?**\
A: Yes. The rules come from the IEEE Reference Guide and the abbreviation table covers venues including NeurIPS, ICML, ICLR, AAAI, IJCAI, KDD, CVPR, ICCV, ECCV, ACL, EMNLP, CoRL, RSS, ICRA, and IROS.

**Q：我的目标是 ICRA 而不是 TPAMI，能用吗？**\
A：能用。基础规则就是 IEEE Reference Guide，会议缩写表里已覆盖 NeurIPS / ICML / ICLR / AAAI / IJCAI / KDD / CVPR / ICCV / ECCV / ACL / EMNLP / CoRL / RSS / ICRA / IROS 等。

**Q: Why is there no `(NeurIPS)` after the conference name?**\
A: The default follows published TPAMI references and omits parenthetical acronyms, edition numbers, and locations. See Customization to change this.

**Q：为什么会议名没有 `(NeurIPS)` 括号？**\
A：默认对齐 TPAMI 已发表论文的写法（不带括号、不带届次、不带地点）。要改见下一节。

**Q: What about Chinese-language references?**\
A: The skill currently applies English IEEE formatting. `validate_bib.sh` reports non-ASCII characters as errors. Handle Chinese-language references manually or maintain separate rules on another branch.

**Q：中文参考文献？**\
A：目前按英文 IEEE 格式处理，`validate_bib.sh` 会把非 ASCII 字符当 error 报出来。中文文献建议手工处理或另建分支规则。

---

## Customization / 自定义

| What to change<br>想改什么 | Where to change it<br>改哪里 |
|---|---|
| Include `(NeurIPS)`, edition numbers, or locations in conference names<br>想让会议名带 `(NeurIPS)` / 届次 / 地点 | `references/venue-abbreviations.md` and Step 3 in `SKILL.md`<br>`references/venue-abbreviations.md` + `SKILL.md` Step 3 |
| Add conference or journal abbreviations for your field<br>补充你的领域的会议/期刊缩写 | Add rows to the table in `references/venue-abbreviations.md`.<br>追加到 `references/venue-abbreviations.md` 的表格 |
| Make the review stricter or more lenient<br>审核更严 / 更松 | Add or remove items in `references/review-checklist.md`.<br>`references/review-checklist.md` 增删条目 |
| Change Word fonts, size, or indentation<br>换 Word 字体、字号、缩进 | Edit `\fs20` (10 pt) and `\li360\fi-360` (0.25-inch hanging indent) in `scripts/to_docx.sh`.<br>`scripts/to_docx.sh` 里的 `\fs20`（=10 pt）、`\li360\fi-360`（=0.25 英寸悬挂） |

**The six-author threshold for et al.** IEEE calls for et al. above six authors, while `IEEEtran.bst` defaults to ten. For strict IEEE formatting, add the citation command to your manuscript's `.tex` file and the control entry to its bibliography.

**关于 et al. 的 6 位门槛**：IEEE 规范是超过 6 位作者就用 et al.，但 `IEEEtran.bst` 默认阈值是 10 位。要严格化，在你稿件的 `.tex` 里加：

```latex
\bstctlcite{IEEEexample:BSTcontrol}
```
```bibtex
@IEEEtranBSTCTL{IEEEexample:BSTcontrol,
  CTLuse_forced_etal       = "yes",
  CTLmax_names_forced_etal = "6",
  CTLnames_show_etal       = "1",
}
```

The skill flags this setting and **leaves any manuscript edits to you**.

Skill 会提示这一点，但**不会擅自改你的稿件**。

---

## Known Limitations / 已知局限

- `IEEEtran.bst v1.14` does not render the `doi` field. You can keep it in the `.bib` file, where it has no effect on the PDF.

  `IEEEtran.bst v1.14` 不输出 `doi` 字段，`.bib` 里保留 doi 无害，但不会出现在 PDF 里。
- Word output contains the **reference list** with numbered entries and hanging indents. It does not generate a complete two-column IEEE manuscript.

  Word 输出是**参考文献列表**（编号 + 悬挂缩进），不是整篇 IEEE 双栏模板论文。
- Venue abbreviations follow published TPAMI examples and may differ slightly from the default output of some IEEE journal templates. IEEE permits both forms.

  会议名缩写采用 TPAMI 范文的写法，与某些 IEEE 期刊模板的默认输出略有差异（IEEE 官方其实允许两种）。
- PDF extraction depends on the layout. Two-column PDFs with complex equations can sometimes mix text from different columns. Paste the reference text directly if the extraction is visibly scrambled.

  PDF 抽取依赖排版质量，双栏 + 复杂数学的 PDF 偶尔会串行；遇到明显错乱时直接把文本贴给它更省事。
- Online verification uses the agent's built-in search. Any unverified data is marked `[待核实]` (needs verification). **Review it before finalizing your manuscript.**

  联网核实用的是 agent 自带的搜索能力，查不到时会老实标 `[待核实]`——**最终定稿前请自己再扫一眼**。

---

## License / 许可

MIT. Use and modify the project freely. Pull requests are welcome.

MIT。随便用、随便改，改好了欢迎 PR 回来。
