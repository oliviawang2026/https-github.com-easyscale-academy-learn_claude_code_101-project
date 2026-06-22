# AI 原生基于项目的学习系统

用 AI 做项目、边做边学——这可能是效率最高、体验最好、效果也最好的学习方式。

## Overview

恭喜你完成了 currency-converter-app 的 vibe coding 练习！

你刚刚体验了一种全新的学习方式：不是先看视频、再做笔记、最后写代码，而是**直接动手做项目，所有需要的知识边做边学**。

这不是偶然的体验，而是这套专门设计的 **AI Native 教学系统**。这套系统的核心理念是：

- **项目优先**：每个学习单元都是一个真实可运行的 mini project
- **AI 辅助**：6 个 `` /teach-* `` 命令覆盖学习全流程
- **即时反馈**：每完成一个小任务就能看到结果
- **零门槛**：只需要会复制粘贴和点击 UI，就能开始

这篇教程会系统地介绍这套教学系统，让你以后能更高效地使用它。

---

## Learning Objectives

**为什么要学这个？**

你已经体验过这套系统了，但可能还是"凭感觉"在用。系统地理解它的工作方式，能让你：

1. **学得更快**——知道什么时候用哪个命令，不走弯路
2. **学得更深**——知道如何把 AI 对话变成自己的知识库
3. **学得更稳**——知道卡住了怎么办、出错了怎么 debug

以后无论是简单的算法题、学编程语言、学特定主题的项目开发，甚至是超级复杂的企业级项目，你都可以用同一套方式进行。

**学完这篇教程，你将能够：**

1. 理解从 TICKET.md 开始的完整学习流程
2. 熟练使用 6 个 `` /teach-* `` 命令
3. 掌握"3 个 Terminal"的高效工作方式
4. 知道如何把学习过程沉淀成自己的知识资产

---

## Prerequisites

- 完成了 currency-converter-app 的 vibe coding 练习
- 会基本的 GitHub 操作（fork 或 import、branch、clone）
- 会使用 GitHub Codespaces（或本地开发环境）
- 会在 terminal 里输入命令

---

## What You'll Learn

这套教学系统的完整使用流程：

1. **从 TICKET.md 开始** — 找到任务入口
2. **准备工作环境** — Fork/Import、切换 Branch、Codespaces
3. **理解 mini project 结构** — README.md 和 RESULT.md
4. *6 个 /teach- 命令** — 覆盖学、做、问、调试、brainstorm、提交
5. **3 Terminal 工作法** — 学一个、做一个、跑命令一个
6. **知识沉淀** — 把 AI 对话变成你的学习笔记

---

## Key Concepts

### 从 TICKET.md 开始

每个学习任务都起始于一个 **TICKET.md**。这个文件通常对应 GitHub Project 上的一个 ticket（任务卡片）。

打开 TICKET.md，你会看到：

- **Objective** — 这个任务要学什么、做什么
- **Actionable Items** — 具体要完成的步骤
- **Checklist** — 自查清单
- **GitHub 链接** — 指向对应的 branch（每个 branch 就是一个独立的 mini project）

**你要做的第一件事**：找到 GitHub 链接，点进去看看这个 mini project 长什么样。

### 准备工作环境

在开始之前，做好这几件事：

1. **Fork 或 Import repo** — 把导师的 repo fork 到你自己的账号下。如果你之前学过 GitHub 的 Import Repository 功能，也可以用它——同样能保留所有 branch 和 commit 记录，而且跟上游 repo 脱钩。关键是所有 branch 都要保留下来，这样你才能在不同的 mini project 之间切换
2. **切换到项目 branch** — 每个 mini project 都在自己的 branch 上。切换到对应的 branch，repo 根目录就是当前项目的文件
3. **创建个人 branch** — 以项目 branch 为基础，创建一个你自己的 branch（这样怎么搞都不会搞砸原来的代码，大不了切回去）
4. **添加导师为 Collaborator** — 最好给 Editor 权限，这样导师可以方便地查看进度、提供帮助、检查作业
5. **开 GitHub Codespaces** — 在你的 branch 上启动 Codespaces。**重要提示**：不用的时候记得关机！虽然忘记关机会在 30 小时后自动关闭，但这会白白浪费 30 分钟的额度。每月免费额度只有 60 小时，省着点用。如果你用得越来越多，建议买个 $4/月的 GitHub Pro 订阅，或者准备一台 Mac（MacBook Air、MacBook Pro、Mac mini、Mac Studio 都可以）在本地开发

### 项目结构（按 Branch 组织）

每个 branch 就是一个 mini project。在 repo 根目录下，你需要关注的文件只有两个：

- **README.md** — 详细的教程，告诉你要学什么概念、做哪些练习、怎么自查和提交作业
- **RESULT.md** — 你完成任务后用 `` /teach-check `` 生成的作业提交文件

**给中国学生的提示**：有些 branch 会有中文版教程 **README-cn.md**（不保证每个都有）。如果有中文版，你可以自己读，也可以让 AI 帮你解读。

根目录下的其他文件（如 CLAUDE.md、TEACHING.md 等）是给 AI 和导师用的，你不需要主动去读。

### 6 个 /teach-* 命令

这是整套系统的核心。每个命令都有 `` -cn `` 后缀的中文版（比如 `` /teach-code-cn ``），AI 的回复语言会变成中文。

1. **/teach-start — 开始学习**

```
/teach-start
```

任何时候输入这个命令，AI 会一步步引导你学习这个 mini project。它会：

- 带你读 README.md
- 解释核心概念
- 引导你做练习
- 确认你理解了再进入下一步

如果学到一半退出了，用 `` claude -r `` 恢复。或者告诉 AI 你学到哪了：

```
/teach-start 我学到 Exercise 2 了，从这里继续
```

2. **/teach-code — 写代码**

```
/teach-code 帮我写一个函数，把美元转换成人民币
```

这是你的代码助手。它不只是帮你写代码，还会在 `` ./tmp/notes/ `` 目录下生成一个学习笔记，解释：

- AI 写了什么代码
- 为什么这么写
- 你应该学到什么

**最佳实践**：一开始就明确指定要改哪个文件，不要偷懒！

```
/teach-code 在 src/converter.py 写一个函数，把美元转换成人民币
```

如果你能先写个大概就更好了，比如：

```
/teach-code 在 src/converter.py 的 CurrencyConverter class 里，补全 convert() 函数
```

**推荐做法**：先自己写个框架（创建文件、写函数名、写参数、写注释描述你的思路），然后让 AI 来补全。这样 AI 能更好地理解你的意图。

3. **/teach-explain — 提问和解释**

```
/teach-explain 这个 decorator 是什么意思？
```

```
/teach-explain READ app.py 帮我解释这个文件
```

提问专用。AI 不会直接给你答案，而是像好老师一样：

- 先问你几个问题引导你思考
- 然后耐心解释
- 最后确认你理解了

**最佳实践**：一开始就指明你要解释的文件、目录、或者关键词，让 AI 知道去哪找：

```
/teach-explain src/utils/ 这个目录里的代码是做什么的？
/teach-explain 帮我搜一下 "authenticate" 相关的代码，解释一下认证流程

```

4. **/teach-debug — 调试错误**

```
/teach-debug 我运行 python app.py 报错了
```

遇到报错就用这个。AI 会：

- 尝试复现你的错误
- 分析 stack trace
- 帮你定位问题
- 在 `` ./tmp/notes/ `` 写一个 debug 报告，解释错误原因和解决方法

**最佳实践**：把复现错误的命令明确告诉 AI！不要只说"报错了"，要说清楚你敲了什么命令：

```
/teach-debug 我运行 python -m pytest tests/test_converter.py 报错了
/teach-debug 我运行 streamlit run app.py 启动后点击转换按钮就崩溃
```

这是学习读 stack trace 的最好方式——在真实的 bug 中学。

5. **/teach-brainstorm — 头脑风暴**

```
/teach-brainstorm 我想做一个 todo app，但不知道从哪开始
```

当你有想法但不知道怎么开始，或者某个环节卡住了，用这个命令。AI 会和你一起：

- 梳理需求
- 讨论方案
- 做出决策

**最佳实践**：

1. **一次只聊一个点**。不要把 5 个问题混在一起问，聊完一个再聊下一个。
2. **建议单独开一个 Terminal**。brainstorm 的对话可能会很长，单独开一个 session 保持上下文清晰。
3. **聊完一定要有结论**。不要聊着聊着就散了，最后要有明确的决策。
4. **边聊边写示例代码**。比如你要处理 1000 行数据，可以在聊的过程中用 `` /teach-code `` 先写个处理 3 行数据的最简代码，感受一下思路对不对。
5. **做了决定后写成文档**。让 AI 把讨论结果整理成文档保存在 `` ./tmp/notes/ ``，然后拿着这个文档交给 `` /teach-code `` 来执行。这些记录不仅解释了 how，还解释了 why。

6. **/teach-check — 检查和提交作业**

```
/teach-check
```

觉得任务完成了，用这个命令。AI 会：

- 检查文件是否写好
- 运行测试（如果有）
- 可能会问你几个问题确认理解
- 生成 RESULT.md 作业提交文件

你只需要把 RESULT.md 的 GitHub 链接发给导师就行了。

**最佳实践**：建议单独开一个新的 session 来检查作业。如果发现有任务没过，补完之后，**重新开一个 session 再检查一次**。记得清空上下文——不然 AI 带着上一次的记忆检查你的新作业，可能会出问题。

### 3 Terminal 工作法

这是提升效率的核心技巧：**同时开 3 个 terminal**。

**Terminal 1 — 学**

```
cd /path/to/repo
claude
/teach-start
```

![01-ai-native-learning-system.png](./img/14-AI-Native-Learning-System/14-AI-Native-Learning-System-1.png)
这个 session 专门用来"学"。跟着 README.md 一步步走，让 AI 引导你理解概念。

**Terminal 2 — 做**

```
cd /path/to/repo
claude
/teach-code ...
/teach-debug ...
/teach-brainstorm ...

```

![02-ai-native-learning-system.png](./img/14-AI-Native-Learning-System/14-AI-Native-Learning-System-2.png)
这个 session 专门用来"做"。写代码、调试、brainstorm 都在这里。

**为什么要分开？** 还记得 context management 吗？学习的对话和写代码的对话混在一起，context 会变得很乱。分开后，每个 session 都很专注。

**Terminal 3 — 运行**

```
cd /path/to/repo
python app.py
streamlit run app.py
pytest
```

![02-ai-native-learning-system.png](./img/14-AI-Native-Learning-System/14-AI-Native-Learning-System-2.png)
专门用来运行命令。这样你可以一边看代码运行结果，一边和 AI 对话。

**提示**：这就是为什么开发者喜欢宽屏显示器——可以并排放 3 个窗口。

### 关于 Model 选择

为了节省 token，日常学习推荐用 **haiku** model：

```
/model haiku
```

Haiku 速度快、成本低，解决学习中遇到的问题绰绰有余。遇到特别复杂的问题再切回 sonnet 或 opus。

### 知识沉淀

`` ./tmp/notes/ `` 目录下会自动生成很多学习笔记。这些笔记是你的财富：

- **整理成博客** — 记录你的学习过程
- **面试素材** — 展示你解决问题的思路
- **个人知识库** — 以后遇到类似问题可以回顾
- **给导师看** — 让导师理解你的思考方式，给你更好的建议

**为什么要移动到 **`` ./notes/ ``**？**

`` ./tmp/ `` 目录被设定为不会进入 git 历史记录（在 `` .gitignore `` 里）。如果你想把笔记作为资产保存下来，需要把它们移到 `` ./notes/ `` 目录，然后 commit 到 git。

**你自己选择哪些 note 值得进 git**。不是所有笔记都要保存——挑出有价值的、能复用的、值得回顾的，整理一下再移过去。这是你的资产，你做主。

---

## Exercises

### Exercise 1: 熟悉完整流程

**Goal:** 走一遍从 TICKET.md 到提交作业的完整流程。

**What to do:**

1. 切换到新 mini project 的 branch，打开 TICKET.md
2. 按照上面说的步骤准备工作环境（Fork/Import、切换 branch、Codespaces）
3. 开 3 个 terminal，分别用于学、做、运行
4. Terminal 1 输入 `` /teach-start ``，跟着 AI 引导学习
5. Terminal 2 用 `` /teach-code `` 写代码、用 `` /teach-debug `` 解决 bug
6. Terminal 3 运行代码，看结果
7. 完成后用 `` /teach-check `` 生成 RESULT.md

**What you'll notice:**

三个窗口协同工作，效率比单窗口高很多。学习和做分开，思路更清晰。

> **Key insight:** 工具用对了，学习体验完全不一样。

---

### Exercise 2: 沉淀你的知识

**Goal:** 把一次 brainstorm 对话变成学习笔记。

**What to do:**

1. 用 `` /teach-brainstorm `` 讨论一个你感兴趣的技术话题
2. 讨论结束后，让 AI 把内容整理成文档
3. 把文档从 `` ./tmp/notes/ `` 移到 `` ./notes/ `` 目录
4. 读一遍，加上你自己的理解和补充

**What you'll notice:**

你和 AI 的对话变成了一份有价值的学习笔记。这比"听课笔记"更有价值，因为它记录的是你真实的思考过程。

> **Key insight:** AI 对话不是用完就扔的，它可以沉淀成你的知识资产。

---

## Reflection: What Did We Learn?

让我们回顾一下这套系统的核心：

**学习流程**

- TICKET.md → README.md → 练习 → RESULT.md

**6 个命令**

- `` /teach-start `` — 引导学习
- `` /teach-code `` — 写代码 + 生成笔记
- `` /teach-explain `` — 提问和解释
- `` /teach-debug `` — 调试 + 生成报告
- `` /teach-brainstorm `` — 头脑风暴
- `` /teach-check `` — 检查和提交

**工作方式**

- 3 个 Terminal：学、做、运行
- 知识沉淀：`` ./tmp/notes/ `` → `` ./notes/ ``

**核心理念**

- 项目优先，边做边学
- AI 辅助全流程
- 即时反馈，快速迭代

---

## Mentor's Note

**为什么这套系统值得你认真学？**

我见过太多人学技术的方式是：看视频、做笔记、然后... 就没有然后了。知识停留在"我好像懂了"的阶段，真正写代码时还是一脸懵。

这套系统的设计理念完全不同。

1. **学习方式的范式转移**

传统学习是"先学后做"——先看完所有视频，再开始写代码。这套系统是"做中学"——直接动手，遇到问题再学。

这不是偷懒，而是符合大脑学习规律。研究表明，**在遇到真实问题时学习，记忆最深刻、理解最透彻**。你不是在学"可能有用的知识"，而是在学"现在就要用的知识"。

2. **即时反馈的力量**

为什么游戏让人上瘾？因为每个动作都有即时反馈。打怪掉经验，升级有提示，成就感源源不断。

传统教育的问题是反馈周期太长——上完一学期的课，考试才知道学没学会。这套系统把学习拆成一个个小任务，每完成一个就有正反馈。**你每个小时都能感受到"我变强了"**。

3. **学习笔记是你的资产**

`` ./tmp/notes/ `` 里的文档不是副产品，而是你思考过程的沉淀。

这比"听课笔记"更有价值。听课笔记记录的是老师说了什么，而这些笔记记录的是**你遇到了什么问题、怎么思考的、怎么解决的**。这是真实的问题解决过程，是你独一无二的学习轨迹。

把这些笔记整理好，它们可以是你的博客、你的面试素材、你的知识库。

4. **AI 时代的元技能**

这套系统教的不只是某个技术，更是**如何用 AI 学习**。

掌握了这套方法，你可以自学任何技术。Python、Go、Kubernetes、机器学习——流程都是一样的：切换到项目 branch、开 3 个 terminal、学做分离、沉淀笔记。

会用 AI 辅助学习和工作，是未来的基本功。这不是作弊，而是新时代的"读写能力"。

5. **99% 的人不会这样学习**

说实话，哪怕是 10 年经验的工程师，大多数人也没有这种系统化、有记录、有反馈的学习方式。

他们学新技术的方式通常是：Google 一下、看看 Stack Overflow、copy paste 一段代码、能跑就行。学到的东西散落在各处，没有沉淀，下次遇到同样的问题还是要重新搜。

而你，从现在开始就在建立自己的知识体系。每一次学习都有记录，每一个问题都有复盘。**这是一种让你持续变强的学习方式**。

**最后**

如果你有任何建议或反馈，欢迎提 issue 或联系你的导师。

这套系统还在不断改进，你的反馈会帮助我们做得更好。

---

## Quick Reference

**开始学习：**

```
cd /path/to/repo
claude
/teach-start

```

**6 个命令：**

- `` /teach-start `` — 开始引导学习
- `` /teach-code `` — 写代码 + 学习笔记
- `` /teach-explain `` — 提问和解释
- `` /teach-debug `` — 调试 + debug 报告
- `` /teach-brainstorm `` — 头脑风暴
- `` /teach-check `` — 检查和提交作业

**中文版命令：**

- `` /teach-start-cn ``
- `` /teach-code-cn ``
- `` /teach-explain-cn ``
- `` /teach-debug-cn ``
- `` /teach-brainstorm-cn ``
- `` /teach-check-cn ``

**Session 恢复：**

```
claude -c    # 继续上一个 session
claude -r    # 从历史记录中选择 session

```

**切换 model：**

```
/model haiku    # 日常学习用，省 token
/model sonnet   # 复杂问题用

```

**Key files：**

- `` TICKET.md `` — 任务入口，找 GitHub 链接
- `` README.md `` — 详细教程
- `` RESULT.md `` — 作业提交文件（由 /teach-check 生成）
- `` ./tmp/notes/ `` — AI 生成的学习笔记
- `` ./notes/ `` — 你整理后的正式笔记