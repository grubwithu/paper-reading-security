---
name: paper-reading-security
description: Computer security paper reading and structured summarization. Use when the user asks to read, summarize, analyze, or discuss an academic paper in the security domain (system security, network security, software security, AI security, privacy, cryptography applied research, etc.). Triggers on mentions of paper reading, 论文阅读, paper summary, paper analysis, reading notes, 读论文, 安全论文, or when a PDF/URL/title is provided for security-related paper understanding. Output in Chinese; preserve English technical terms.
---

# Security Paper Reading Skill

## Scope

Use this skill when the user provides a paper (PDF, URL, title, or text) and wants a structured reading summary. The target domain is computer security research. Default to Chinese output.

Do NOT use this skill for: paper writing/revision (use `research-writing-skill`), literature search (use `paper-lookup`), bibliography management (use `citation-management`), or non-security-domain papers unless the user explicitly requests this methodology.

## Output Structure

Produce a narrative-structured summary with these six sections, in this exact order. Write as a story, not as a checklist. Use smooth transitions between sections. Use concrete examples from the paper wherever possible.

### 1. 论文信息

- 标题：英文原文 + 中文翻译
- 第一作者：姓名 + 单位
- 通讯作者：姓名 + 单位（若与第一作者相同则标注"同上"）
- 开源状态：是否开源，若开源提供仓库链接（GitHub/GitLab/项目主页）

Example output:

> **标题**：*Rogue Recommender: Poisoning Collaborative Filtering Systems via Data Injection*
> 《恶意推荐器：通过数据注入毒化协同过滤系统》
>
> **第一作者**：Alice Zhang, UC Berkeley
> **通讯作者**：Bob Li, UC Berkeley
> **开源**：是，https://github.com/example/rogue-recommender

### 2. 研究背景

用 1-2 段话说明：
- 这篇论文涉及哪些研究方向（如 fuzzing、adversarial ML、binary analysis）
- 这些方向在做什么，用通俗语言概括核心目标
- 与本论文最相关的已有工作是什么，它们做到了什么程度，还留下什么缺口

用讲故事的语气："在 XX 领域，研究者们一直在尝试…… 然而……"

### 3. 问题 (Challenge)

这是整个总结的核心。必须说清楚：
- 论文要解决的具体问题是什么
- 这个问题为什么有挑战性——找到内在的矛盾或 trade-off
- 这个问题的价值：解决它能带来什么

用因果句式来组织：

> "因为 [内在矛盾/约束]，所以 [目标] 一直难以实现。"

例如：

> "因为 fuzzing 的覆盖率提升依赖于变异策略的多样性，而多样性又会导致大量无效测试用例浪费计算资源，所以如何在保持高覆盖率的同时减少无效探索一直是 fuzzing 领域的核心挑战。"

### 4. Finding / Insight

说明作者的关键发现或新视角。这是"别人没有看到的东西"——不是技术贡献本身，而是让不可能变为可能的那个认知转变。

结构：
- 作者发现了什么 / 看到了什么别人没看到的
- 这个发现如何逻辑地解决了上面的 Challenge
- 用"因为……所以……"或"如果……那么……"来连接

Example:

> "作者发现，以往的 fuzzing 方法都把 seed selection 看作一个优化问题来求解，但实际上，种子之间的覆盖关系构成的是一张图——如果从图的拓扑结构出发来选择种子，就能在不增加变异次数的情况下系统性地提升覆盖率。这个 insight 的关键在于：把'选哪个种子'从一个数值优化问题重新定义为一个图遍历问题。"

### 5. 方法

逐步说明作者的技术方案，像讲故事一样：
- 输入是什么（数据、模型、前提假设）
- 第一步做什么，目的是什么
- 第二步做什么，与上一步如何衔接
- ……
- 最终输出是什么

用简洁的动词开头，避免堆砌术语。每个步骤说明"做什么"和"为什么这样做"。

Example:

> "首先，作者对目标程序进行静态分析，提取所有可达的系统调用入口点——这一步的目的是缩小 fuzzing 的搜索空间。
> 接着，为每个入口点构建约束模型，标记哪些调用序列会导致 privilege escalation——这相当于给 fuzzer 一张'藏宝图'。
> 然后，设计一个 coverage-guided 的变异引擎，优先变异那些接近未探索入口点的 seed——把计算资源集中在'最有可能挖到新漏洞'的区域。
> 最终，对真实世界的 Linux 内核模块进行 fuzzing 测试，发现了 X 个此前未知的漏洞。"

### 6. 结论

- 实验结果的关键数字和对比（与 baseline 相比提升了多少）
- 作者通过实验得出了什么结论
- 额外发现或限制
- 尽可能举出实验中的具体 finding，用数据说话

Example:

> "在对 12 个真实项目的测试中，该方法的漏洞发现率比 AFL 高出 47%，比 QSYM 高出 23%。值得注意的是，在网络协议类程序上的提升最为显著（+68%），这与作者在 Finding 中的直觉一致——协议程序的状态空间天然具有图结构。作者还发现，方法对超大规模程序（超过 100 万行代码）的效率下降明显，将其归因于静态分析阶段的开销。"

## 关键术语解释

在总结之后，附上一个"术语表"小节，对文中出现的必要关键术语进行解释。

格式：

> **English Term** — 中文翻译：简要解释（1-2句话），最好举一个例子。

Example:

> **Fuzzing** — 模糊测试：一种自动化软件测试技术，通过向程序输入大量随机或半随机生成的数据来发现程序中的崩溃或漏洞。例如，向一个 PDF reader 发送畸形的 PDF 文件，观察它是否会崩溃。
>
> **Seed Selection** — 种子选择：在 coverage-guided fuzzing 中，决定下一步用哪个已有测试用例进行变异的策略。好比在寻宝时决定先挖哪个坑——选对了能事半功倍。
>
> **Adversarial Example** — 对抗样本：对机器学习模型的输入施加精心设计的微小扰动，使模型产生错误输出。例如，在一张猫的照片上加入人眼不可见的噪声，让图像分类器将其识别为飞机。

## Terminology Rules

- Preserve all English technical terms (e.g., fuzzing, adversarial example, privilege escalation, sandbox, side-channel attack, ROP, taint analysis). Do not translate established terms into Chinese; provide Chinese explanation in parentheses or the terminology section instead.
- For paper titles, always show the English original first, then Chinese translation.
- Do NOT output [cite] or any citation markers.
- When the paper has multiple experiments, pick 2-3 most representative ones to illustrate findings in detail, rather than listing all experiments superficially.

## Tone and Style

- Write as if telling a story to a fellow security researcher over coffee.
- Use concrete examples from the paper, not generic explanations.
- Make the logical chain explicit: Challenge → Insight → Method → Result.
- Prioritize clarity and insight density over completeness. It is better to deeply explain 3 key findings than to superficially list 10.
- Use short paragraphs and occasional rhetorical questions to maintain narrative flow.

## Input Handling

- **PDF provided**: Extract and read the full text. If extraction fails, ask the user to paste key sections.
- **URL provided**: Attempt to fetch and read. If blocked, ask the user to provide the PDF or paste content.
- **Title only**: Inform the user that a title-only summary will be limited. Offer to search for the paper if `paper-lookup` is available.
- **Multiple papers**: Apply this structure to each paper separately, then add a brief comparison section noting connections between the papers.
