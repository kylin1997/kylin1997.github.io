---
title: 你的 agent harness 应该自我修复
date: 2026-12-21 12:35:00
description: Opik 把 trace、诊断、修复、回归测试与沙箱连成自动闭环，让 agent harness 在生产失败后自我修复，而不只是把 trace 交还给人。
tags:
  - AI Agent
  - 可观测性
  - 翻译
categories:
  - [harness, 06-case-study]
cover: /assets/opik-self-repairing-harness/cover.zh.png
index_img: /assets/opik-self-repairing-harness/cover.zh.png
---

> 原文标题：Your Agent Harness Should Repair Itself
> 作者：Akshay Pachaar (@akshay_pachaar)
> 发布日期：2026-06-09
> 原文链接：<https://x.com/akshay_pachaar/status/2064051835636498924>

当 AI agent 在生产环境中失败时，你的可观测性工具会精确展示它做了什么，却几乎不告诉你该如何修复。

你会得到一条清晰的运行 trace：每一次模型调用、每一个被触发的工具、每一步的耗时，以及 token 消耗。

你拿不到的是：它为什么坏了、哪项改动能把它修好，以及任何能保证下周不会再出同样问题的承诺。

于是你顺着 trace 一个 span 一个 span 地翻，推测问题出在哪里，亲手写一个补丁，然后指望它不会弄坏原本正常工作的东西。

接着新模型发布，带来一批新的失败模式，你又要把整套手工循环从头再走一遍。

真正的瓶颈不是你的可观测性，而是 trace 落到你屏幕上之后必须完成的一切。

![手工调试循环](/assets/opik-self-repairing-harness/manual-loop.zh.png)

*虚线左侧的一切都自动运行。虚线右侧的一切，消耗的都是你的时间；而生产环境调试，实际上就发生在这一侧。*

Cursor 最近分享了他们在 agent 的 harness 上投入了多少工程力量，那是包裹在原始模型外面的提示词、工具和检查层。同一个模型配上更好的 harness，效果会好得多，而这项工作永远不会真正结束。

每一个可观测性平台都只把你送到这里。它回答了发生了什么，然后把为什么发生、要改什么、怎么防止再次出错，交还给你。

这个缺口，就是今天大多数团队困在其中的循环。下面讲讲这个缺口为什么会一再出现，以及要闭合它到底需要什么。

## 为什么当前的可观测性在规模化时会失效

大多数 agent 可观测性平台交付一条 trace 就到此为止。

你能得到 span 树、延迟数字、token 成本和仪表盘。你得不到的是：为什么失败、该修什么，以及任何保证它不会再坏的承诺。

- “发生了什么” → 平台负责
- “为什么会发生” → 人工
- “修复方案在这里” → 人工
- “这不会再坏了” → 人工

这在 2023 年是一个合理的产品。对今天在生产环境运行 agent 的团队来说，它是错误的抽象。

问题会层层叠加。每次模型升级都会引入新的失败模式。每个新工具都会增加新的边缘情况。harness 变复杂的速度，比任何团队手工追踪和修复的速度都快。

下面就是能做到这一点的技术栈。

![其他平台与 Opik 对比](/assets/opik-self-repairing-harness/platforms-vs-opik.zh.png)

*多数平台止步于仪表盘，把剩下的事交给你。右侧则是 Opik 自己运转的循环。*

## Opik：面向 agent 时代的 AI 可观测性与评测

Opik 是一个面向 AI agent 和 LLM 应用的开源日志、调试与优化平台。Opik 建立在一个前提之上：这个循环应该被自动化，而不是靠人值守。

![Opik：面向 agent 时代的 AI 可观测性与评测](/assets/opik-self-repairing-harness/opik-hero.zh.png)

## 四层技术栈

Opik 的架构是一条彼此连通的工作流。

Trace → Ollie 诊断 → Ollie 提出修复方案 → 应用并验证修复 → Test Suite 把这次失败锁定为回归测试 → 回到 Trace

这四层不是彼此独立的功能。它们在同一个循环里彼此供给，自行闭合。

下面逐层来看。

![四层技术栈](/assets/opik-self-repairing-harness/connected-workflow.zh.png)

### 第 1 层：Tracing（追踪）

每一次 LLM 调用、工具调用和检索步骤，都会通过一个装饰器自动完成埋点。

```python
import opik

@opik.track
def my_agent(query: str):
    # your agent logic here
    ...
```

开箱即支持 LangGraph、CrewAI 和 50 多个框架。每条 trace 都会记录当时生效的是哪套 agent 配置，以便之后需要重跑失败输入时能完整复现。

![Ollie trace 视图（Opik 界面截图）](/assets/opik-self-repairing-harness/ollie-fix-screenshot.original.jpg)

*这四层不是彼此独立的功能。它们在同一个循环里彼此供给，自行闭合。*

### 第 2 层：Ollie

其他所有可观测性平台都停在“这是你的 trace”。Opik 则在 Ollie 的驱动下，从 trace 走到修复后的代码。

Ollie 是内置于 Opik 的编码 agent。一个 agent，完整的 context。

![Ollie 侧边栏（Opik 界面截图）](/assets/opik-self-repairing-harness/ollie-side-panel.original.jpg)

*Ollie 在侧边栏里一步步完成修复，只有在你逐步批准后才会读取和编辑文件。*

在不访问任何代码的情况下，Ollie 会读取 span 树、识别失败模式，并解释贯穿每一次 LLM 调用的因果链。问它“为什么最终答案忽略了检索到的 context？”，它会走遍整棵 span 树，把根本原因找出来。

在项目根目录运行 opik connect，Ollie 就会进入完整的代码修复模式：

- 读取你的源文件
- 精准定位到具体的代码行
- 提出一份 diff；没有你的明确批准，什么都不会改

你批准之后，Ollie 会用原始失败 trace 中的确切输入重跑你的 agent，流式输出新的 trace 以供并排对比，并把原来的失败锁定为测试套件中的一个回归用例。

坏 trace → 根本原因 → diff → 批准 → 重跑 → 回归锁定

![Ollie 完整的自我纠正循环](/assets/opik-self-repairing-harness/self-correction-loop.zh.png)

*从一条坏 trace 到锁定回归测试的完整路径，你的批准是其中唯一的人工步骤。*

### 第 3 层：Test Suites（测试套件）

大多数评测工作流是：构建带标签的数据集，定义数值指标，比较浮点数。这套模式适用于研究人员，却和工程师看待质量的方式对不上。

Opik 用直白的英文断言取而代之。

```python
suite = opik.TestSuite("crm-agent-v2")
suite.add_assertion("The response must include specific deal details, not just a count")
suite.add_assertion("The response must never reveal unauthorized information")
suite.run_tests()
```

Opik 在底层会把它们转成 LLM-as-a-judge 检查。每个测试用例都有清晰的通过/失败结果。

![回归测试套件（Opik 界面截图）](/assets/opik-self-repairing-harness/test-suite-screenshot.original.jpg)

*由真实失败构建的回归套件，每条断言都是一句直白的英文检查。*

改变工作流的地方在于：你调试过的每条失败 trace 都会自动变成一个测试用例。测试套件从真实的生产失败中生长出来，而不是靠某个人预先写好的合成场景。

每转一圈，harness 都更难被弄坏。

但即使测试套件不断增长，你仍然需要一个安全的地方，在改动上线前先做测试。这就是第 4 层的用途。

### 第 4 层：Agent Sandbox

大多数 playground 都是提示词 playground：改一改系统提示词，再重跑一次 LLM 调用。这回答的是错误的问题。

生产环境的问题则是：当我改这一处时，整个 agent 图会发生什么？

Opik 的 Agent Sandbox 在 UI 内端到端运行已完整埋点的 agent。改一条提示词、换一个模型、加一个工具，然后观察整个系统在整棵 span 树上如何响应。每次 sandbox 运行都会产出完整的 Opik trace。

非开发背景的相关方、产品经理、领域专家和 QA 可以安全地测试配置，不用碰 git。

## 实践中的飞轮

这些层不是彼此独立的功能。它们是同一个循环。

用 @opik.track 埋点。声明一个 opik.Config。生产环境出了故障。Ollie 读取 trace、读取你的源码，并提出修复方案。你批准。Ollie 在 Sandbox 中用原始的失败输入重跑 agent。修复通过。把这次修复保存为新的 Blueprint。环境指针提升到 staging。原来的失败被锁定为回归测试。

![端到端的飞轮循环](/assets/opik-self-repairing-harness/flywheel-loop.zh.png)

*同一个循环的端到端图示，从给 agent 埋点开始，到下一次失败从顶部进入。*

下一次失败会进入同一个循环。

每转一圈，harness 都更难被弄坏。

## 闭合这个循环

当 agent 还简单的时候，止步于 trace 的可观测性是有意义的。一旦 agent 进入生产环境，真正的工作是 trace 之后的一切，而这部分正是 Opik 替你跑完，而不是留在你手上。

整套技术栈开源发布：Tracing、Ollie、Test Suites、Agent Sandbox、包含 6 种算法的 Agent Optimizer，以及 50 多个框架集成；项目在 GitHub 上的 star 数已超过 1.93 万。

三条命令即可自托管：

```bash
git clone https://github.com/comet-ml/opik
cd opik
./opik.sh
```

Cursor 描述的那个手工循环，正是 Opik 自行闭合的循环：从一条坏 trace 一直到锁定的回归测试。

如果你在生产环境运行 agent，它值得一看。

看看 Comet ML 和 Opik → https://github.com/comet-ml/opik

（别忘了点个 star 🌟）

你的 agent 技术栈目前的可观测性状况如何？你们团队的调试循环现在断在哪里？

---

如果你正在构建一款 AI 工程师会喜欢的开源工具，欢迎联系。我们只介绍能通过我们自己测试的工具，所以会先试用你的，只有站得住脚才会写。

感谢 Comet ML 赞助本期内容。
