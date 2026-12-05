# Big Model vs Big Harness：网上在争什么

> 记录时间：2026-12-05。AI 搜索整理，未经人工审阅。
> 可信度分两级：标【读过原文】的是抓到了全文、逐句核对过的；标【仅摘要】的只看到搜索摘要，没读原文。
> 英文原话是从原文翻过来的，关键句后面附英文。

## 一分钟版

- 争的是：Agent = Model + Harness，那功劳算模型的，还是算模型外面那一层的。
- Big Model 一派（Claude Code 的 Boris Cherny、OpenAI 的 Noam Brown）：秘方全在模型里，Claude Code 是最薄的壳；现在搭的脚手架会被更强的模型取代。
- 这一派最硬的证据是 METR 的实测：Claude Code 和 Codex 没有跑赢 METR 自己的基础脚手架。
- Big Harness 一派（LlamaIndex 的 Jerry Liu 等）：从 AI 拿到价值的最大障碍是你自己的上下文和工作流工程能力；只改 harness，15 个模型的编码成绩都大幅提升。
- 提出这个说法的 swyx 说得很直白：一边在卖 harness，一边在卖 model。但文章自己也承认风向在变。

---

## 一、争论从哪来

提法出自 Latent Space 的 AINews 2026-03-05 那一期，swyx 写的[《Is Harness Engineering real?》](https://latent.space/p/ainews-is-harness-engineering-real)【读过原文】。

文章用金融行业的老争论开场：一个交易员赚了 300 万，多少靠她的本事，多少靠她坐的那个位置、那家机构、那块招牌？换个差不多合格的人，是不是也能赚这么多？

文章里 harness 的定义：「在所有工程学科里，harness 都是一回事：把组件连接、保护、编排起来的那一层，它自己不干活。」

---

## 二、Big Model 一派：秘方全在模型里

下面几位的原话都是 swyx 那篇文章里的转引，没读各自原文。

**Boris Cherny（Claude Code）**，谈 Claude Code 的源码：

> 「源码里没有什么秘密。全是 JavaScript，反编译就能看。我们一贯的做法是：所有的秘方都在模型里。这是包在模型外面最薄的一层壳，我们真的做不出更精简的东西了。」
>
> "all the secret sauce, it's all in the model. And this is the thinnest possible wrapper over the model. We literally could not build anything more minimal."

> 「它越写越简单，不是越写越复杂。我们大概每三四周就从零重写一遍……就像忒修斯之船，每个零件一直被换掉。」

Cat Wu 的补充：「它确实就是最简单的东西，是故意的。」

**Noam Brown（OpenAI）**：

> 「推理模型出来之前，大家花了很多功夫做 agent 系统工程，大量调用 GPT-4o 这类非推理模型，硬凑出推理行为。后来发现，直接做出推理模型就行，不需要这些复杂行为，很多时候它反而让效果更差。把同一个问题直接丢给推理模型，不加任何脚手架，它就做出来了。所以现在有人在推理模型上搭脚手架，但我认为这些脚手架同样会被推理模型、被整体更强的模型取代。模型路由器也一样，我们公开说过想走向单一统一模型的世界，到那时就不需要在模型上面再挂一个路由器。」

**METR 的实测**【读过原文】（Nikola Jurkovic，2026-02-13，[Measuring Time Horizon using Claude Code and Codex](https://metr.org/notes/2026-02-13-measuring-time-horizon-using-claude-code-and-codex)）

背景：METR 测"时间跨度"一直用自己的两个脚手架。ReAct 是最简单的循环：做一个动作、看结果、再做下一个。Triframe 复杂一些：每次行动前，顾问子代理出策略，多个子代理并行出候选动作，再由评分子代理挑出最好的一个执行。常有人质疑：为什么不用 Claude Code 和 Codex？

结论：在 Opus 4.5 和 GPT-5 上，Claude Code 和 Codex 都没有跑赢 METR 的默认脚手架。

- Opus 4.5：Claude Code 胜过 ReAct 的 bootstrap 样本比例是 50.7%
- GPT-5：Codex 胜过 Triframe 的比例是 14.5%

两个差异都没有统计显著性。

作者自己列的边界：

- 这是无人值守的任务；Claude Code 和 Codex 主要用在有人在旁边看着的交互场景。
- 可能是 token 给少了。作者把 Opus 4.5 的预算提高 4 倍到 3200 万重测，结果几乎没变。
- 用的可能不是最会用 Codex 的模型（GPT-5-Codex），但作者估计换了也不会差出 2 倍以上。
- METR 对这两个工具的包装还比较糙。

文章开头另有声明：这是未经打磨的研究笔记，不代表 METR 整体观点。

顺带的两个观察：GPT-5 配 Codex 常对着不存在的用户说话，任务结束时写报告问"要不要我顺手提交到 git"；Opus 4.5 配 Claude Code 会死守计划，4 步计划到第 4 步发现方案不好，还是交了次优解。

**Scale AI 的 SWE-Atlas**（swyx 转引）：Opus 4.6 在 Claude Code 里比在通用 SWE-Agent 里高 2.5 分，GPT 5.2 则反过来。swyx 的评语：选哪个 harness 基本是误差范围内的噪音。

OpenAI 自己也发过讲 harness engineering 的文章（Codex 团队的 Ryan Lopopolo），swyx 把它也归在这一派，理由是那篇强调起步有多简单。

---

## 三、Big Harness 一派：模型只是循环里的一个零件

以下三条是 swyx 文章里的引述，原文没读。

**《The Harness is the Product》**：

> 「每个生产级 agent 都收敛到同一个核心循环：只要模型还在返回工具调用，就执行工具、收集结果、追加进上下文、再调模型。就这些。Claude Code、Cursor 的 agent、Manus 的全部架构都在这个循环里。」

**Jerry Liu（LlamaIndex）**：

> 「模型 harness 就是一切。从 AI 拿到价值的最大障碍，是你自己给模型做上下文工程和工作流工程的能力。工具越通用，越是如此。」

**Pi 的实验**《Improving 15 LLMs at Coding in One Afternoon. Only the Harness Changed》：只改 harness，15 个模型的编码表现全部大幅提升。

---

## 四、swyx 的立场

> 「显然，Big Harness 一派在卖他们的 harness，Big Model 一派在卖他们的 model。ML/AI 行业一直有这种温吞的"组合式 AI"争论，告诉你两边都有价值。但时代可能在变。」

> 「在 Latent Space 我们一直非常尊重 Bitter Lesson，但随着论断逐步应验（Cursor 现在估值 500 亿美元），我们承认 Harness Engineering 有真实价值。」

文章还提到：一位没点名的 AI 框架创始人，在 OpenAI 的活动上私下对 swyx 说「我都不确定这些人想不想让我存在」。

---

## 五、没站队的两篇

### Birgitta Böckeler《Harness engineering for coding agent users》【读过原文】

[martinfowler.com](https://martinfowler.com/articles/harness-engineering.html)，页面最后修改 2026-04-02。这篇没评 Big Model vs Big Harness，给的是一套怎么搭 harness 的模型。

- Agent = Model + Harness。harness 分三层：模型是被驾驭的核心；外面是 agent 厂商内置的 harness（系统提示、检索机制等）；再外面是用户为自己的系统搭的外层 harness。
- 外层 harness 做两件事：提高第一次就做对的概率；给出能让 agent 自己纠正的反馈。
- 两类控制：引导（行动前纠偏）和传感器（行动后报错）。两类又各分两种：计算型（测试、linter、类型检查，确定、快、便宜）和推断型（AI 审查、LLM 当裁判，贵、慢、不确定）。只有反馈没有引导，agent 会反复犯同一个错；只有引导没有反馈，写了一堆规则不知道管不管用。
- 人负责"转向"：同一个问题出现多次，就去改引导或传感器。
- harness 能管三类东西：可维护性（最容易，现成工具多）、架构适应度、行为（最难，作者叫它"屋里的大象"）。

文章承认有几类问题两种传感器都抓不住：误诊问题、过度设计和多余功能、误解指令。

> 「如果人一开始没说清楚自己要什么，正确性不在任何传感器的管辖范围内。」

> 「好的 harness 不必以完全消灭人的输入为目标，而是把人的输入导向最要紧的地方。」

### 王云鹤《Harness：复杂优化问题，AGI 灵魂争夺之战》【读过原文】

[知乎发文](https://zhuanlan.zhihu.com/p/2038669387150927679)，[机器之心 2026-05-18 授权转载](https://www.163.com/dy/article/KT7TMBNS0511AQHO.html)。作者认为两边不互斥。

- Agent 的定义：基模加上 harness 层面的任何优化，「哪怕是多加一点点 prompt 优化，多加了一点工具调用，而不是 Base Model as Agent」。
- 「Base model 很重要，但是怎么把它使用的更好，可能，更重要。」
- harness 会不会被模型吃掉：RAG 没有消失，是升级成了 skills；harness 里很多元素会一直在。
- 文章的主张：Agent = Models + Harness，多个模型配合。三条理由：
  1. 各家模型各有特长、价格不一（"七国八制"）。
  2. 有些任务没法用一个模型同时学好，比如快慢思考合一，「后来几乎所有人都放弃了」。
  3. 多模态、具身这类复杂任务本来就需要多模型。
- 时间窗：「如果说基模的愿景是一个最强的模型吞噬掉所有的 Harness，那这个事情相较于上面两条，给 Harness 这一层的时间窗更大，甚至要 3-5 年以上了。」
- 文章把 harness 看成「一个非常非常非常复杂的，优化和系统工程问题」：上一阶段是给定数据集优化模型参数，现在是给定模型优化 harness 参数，下一代可能是两者联合优化。
- 标题里的"灵魂之争"：如果 harness 能控制甚至选择模型，AI 的大脑到底在基模还是在 harness？

---

## 六、只看到摘要的（没读原文，没核对）

搜索结果里直接显示出来的两句（第一句后半被截断）：

- Mitch Hashimoto（X）："An agent's harness matters almost as much as its model. If you have a bad…"
- Y Combinator（LinkedIn）："The best agent applications don't win on the model, they win on the harness."

文章和讨论：

| 文章 | 来源 | 摘要里说的 |
|---|---|---|
| [The Great AI Engineering Debate: Big Model vs Big Harness?](https://ai-engineering-trend.medium.com/the-great-ai-engineering-debate-big-model-vs-big-harness-23056804633e) | Medium | 把争论写成两派的正面交锋 |
| [The Model vs. the Harness: Which Actually Matters More?](https://adambouthillier.substack.com/p/the-model-vs-the-harness-which-actually-matters-more-59dd3116bb31) | Substack | 认为"在 METR 的研究里 harness 几乎看不出影响" |
| [Does the Harness Move the Result or Only the Cost?](https://pub.towardsai.net/does-the-harness-move-the-result-or-only-the-cost-an-ablation-on-a-local-model-in-net-67addcc2bc38) | Towards AI | 在本地模型上做消融，接着 METR 的问题问；标题的倾向是 harness 改变的是成本不是能力 |
| [Why Software Factories Fail (or: harness engineering is not enough)](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/wsff.md)（[HN 讨论](https://news.ycombinator.com/item?id=49023019)） | Dex Horthy（HumanLayer） | harness 搭得再好，也省不掉人的转向 |
| [The Harness Problem Is Real — And the Edit Tool Is Where It Starts](https://dev.to/alexchen31337/the-harness-problem-is-real-and-the-edit-tool-is-where-it-starts-nff) | dev.to | 认为 Big Model vs Big Harness 是错误框架，该问的是"哪一层负责什么" |
| [What Is Harness Engineering?](https://hyperdev.matsuoka.com/p/what-is-harness-engineering) | Robert Matsuoka | 回应 Latent Space："不想过度兜售一个五个月大的流行词" |
| [Harness Engineering 101](https://aidailybrief.beehiiv.com/p/harness-engineering-101) | AI Daily Brief | 认为争论正在被"消解"：Anthropic 在建让 harness engineering 更容易的基础设施 |
| [The Agent Harness: Why the LLM Is the Smallest Part of Your Agent System](https://www.mongodb.com/company/blog/technical/agent-harness-why-llm-is-smallest-part-of-your-agent-system) | MongoDB | 明确站 Big Harness |
| [Harness Vs 大模型派辯論](https://www.youtube.com/watch?v=5jMeEzR6_Cw) | YouTube | 视频梳理 |
| [Harness 大战开打，模型公司抢的其实是「决定权」](https://devpress.csdn.net/shenzhen/6b0e2f6a40858c2d881f0d5b.html) | CSDN DevPress | 模型公司争的是决定权 |
| [模型智能与工程脚手架之争：薄Harness与厚Harness的博弈与选型指南](https://cloud.baidu.com/article/9457553) | 百度云 | 讨论模型变强后外层框架的价值是否下降 |
| [Harness工程十月爆火：同一个模型换个壳，跑分差一倍？先别急着自研，这三个坑更值得看](https://post.m.smzdm.com/p/a70ppx9o) | 什么值得买 | 标题即主张：同一个模型换个壳，跑分差一倍 |
| [过程比结果更危险：从模型到Harness，AI Agent的下半场该如何评测安全？](https://www.51cto.com/article/845545.html) | 51CTO | 安全评测要从模型转向 harness |

---

## 七、和本目录其他文件的关系

- `用AI学习体验.md` 第十节第 10 条是作者自己的看法（"现阶段 big harness 比 big model 现实"）加一份延伸阅读。本篇补的是网上两边具体怎么说。
- 那边引的 METR 结论，和这次读到的原文一致。
- `agent-harness-对话记录.md` 讲的是 harness 是什么、公司怎么做专用 harness。
