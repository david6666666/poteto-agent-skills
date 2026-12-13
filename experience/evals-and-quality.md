# 验证、质量与 Eval

她把「让 agent 能验证自己的工作」视为走向自主的入门环，并主张用约束 + 经验验证 + 形式化方法分层，而不是只做抽象代码审查。日期均为 Asia/Shanghai（UTC+8）。

## 1. 从验证闭环开始，skill 包反而是加分项

**要点：** 最基本的 agentic loop 是 verification：让 agent 像真实用户一样运行、交互来检验产出。目标是得到比「通读整个 PR」更容易审查的证据，证明：(1) 工作正确；(2) 符合你的意图；(3) 便于人抽查。UI 工作常见的证据是视频和/或截图。也可尝试用 TLA+ 建模、查状态机类问题。

她强调：不是所有领域都容易验证；验证只是近似，仍可能错——这和信任「人类真的跑过自己写的代码」没有本质不同。

**原话：**

> this is the entrypoint into your most basic agentic loop: verification. it means giving your agent the ability to verify its own work, most commonly by actually running and interacting with it like a real user would.

> everything else like skill packs are really bonus and optional, all you need is a way for your agents to verify their own work to start using them more autonomously.

来源：[2026-10-12 08:09](https://x.com/poteto/status/2109436202554372476)

在 Grok Bot 的通知系统上，她说自己用这类模式做端到端流的正确性验证、修 bug。见 [2026-11-09 09:48](https://x.com/poteto/status/2119607908338168214)。她区分：formal skill 用形式化语言建模并检查；普通/经验 skill 教 agent 如何运行和调试你的系统。见 [2026-11-09 04:11](https://x.com/poteto/status/2119523322757325117)。

## 2. 代码库就是 agent 的记忆：把重复错误变成约束

**要点：** Agent 喜欢延实现有模式。你看到的每一种 nit、坏模式、错误，都要变成约束，否则会像病毒一样反复出现。做到一定程度后，即使上下文很少的 agent 也能一次性交出高质量 PR。更好的方向是重构，让某些 anti-pattern **在类型/框架层面不可能发生**。

**原话：**

> the 2 things you should know to cut through all the noise:
> 1. you need to give your agent a way to verify its own work …
> 2. your codebase is memory

> forget rules and skills. you can add those later.

> yes, your codebase is a form of memory to agents! agents love extending what already exists. so every nit and every annoyance you've ever seen, every mistake and bad pattern you observe from agents, needs to turn into a constraint, or the agents will just keep repeating those same mistakes like a virus in your code.

> an even better direction is to refactor/rewrite your code such that agent anti-patterns become categorically impossible.

来源：[2026-10-13 01:37](https://x.com/poteto/status/2109699980248408574)

她后来说，**可以（尽管仍然很难）** 把代码库工程成「agent 默认就能写出好代码」。见 [2026-12-03 00:53](https://x.com/poteto/status/2128170764520260001)。若 agent 写出坏代码，她认为责任在人（环境与约束没设好）。见 [2026-10-11 23:06](https://x.com/poteto/status/2109299685982929063)、[2026-10-12 01:15](https://x.com/poteto/status/2109331984346652941)。

2026-12-06 她公布的 samwise 把同一方向说成定期打理，目标是 make your codebase more deterministic, verifiable, and token efficient for agents。原话与「拔掉的杂草写成规则」见 [tools-and-stack.md](./tools-and-stack.md) 第 7 节。

2026-12-08 她把代码库说成团队的共享记忆。个人可以按自己的方式提示 agent、用自己的工作流或 skill，但确定性检查要保住每一种贡献者的质量，包括写代码的设计师和 PM。对方问的是：团队里大家对回复风格、审查策略、任务拆分偏好不同，尤其有人想把偏好全写进 AGENTS.md 或 skill（[问帖](https://x.com/giorgiopiatti/status/2130060941085573546)，不是她的原文）。

> your codebase is the shared memory for your team, you can prompt your agent in anyway you like and use whatever workflows or skills you want but having deterministic checks ensures a standard quality across every builder - even designers and PMs contributing code

来源：[2026-12-08 08:44](https://x.com/poteto/status/2130101150418346219)。“in anyway” 按原帖保留。

2026-12-13 的 rageprompt 把同一方向写成 “turn every scuffed bug into a permanent property test”。全文见 [prompts.md](./prompts.md) 5.2，不在这里展开。

## 3. 分层：约束 / 经验验证 / 形式化——单独都不完整

**要点：** 她对 formal methods 持谨慎乐观：它不能证明代码没 bug，只能在一定假设下证明符合规格；规格来自人要什么，不是数学。人仍然要判断规格对不对。

她推荐的近中期分层：

1. **约束与护栏：** 类型、lint、API 设计、重构  
2. **经验验证：** 测试、evals、真实使用  
3. **形式化验证：** 用在真正需要的部分（她常用模型检测，如 TLA+ / TLC；并与跑真实代码的经验验证配对，以免规格漂移）

她也比较了定理证明（Lean、Dafny：覆盖规格内所有输入，但工作量大）与有界模型检测（CBMC、Kani：跑真实代码、避免漂移，但只检查有限步数，更擅长找 bug 而非证明没有 bug）。

2026-12-06 她把「护栏要确定性」单独说成省 token 的办法，见下面第 10 节。

`/statechart` 的主要目的，是让隐含状态机对人可读，从而在更高层审查「是否符合意图」。即便将来模型强到「一次打出无 bug 代码」，她仍认为 statechart 有助于确认 agent 理解了意图。

**原话：**

> it cannot guarantee your code is bug free, only that it matches the spec under certain assumptions, and the specs come from what people want, not math.

> so i think in the near-medium term you'll still need to layer your codebase: constraints and guardrails (types, lint rules, api design, refactoring), empirical verification (tests, evals, real usage), and formal verification for the parts that really need it.

来源：[2026-11-06 02:52](https://x.com/poteto/status/2118416074601545968)

## 4. 抽象代码审查 / 对抗式 review 大多浪费 token

**要点：** 她认为把 token 花在「经验验证 + 形式化验证」上，远好过对抗式、纯抽象的代码审查。Agent 容易陷入 nitpick 和 YAGNI。她已减少 pstack 里 `/interrogate` 的使用，并考虑移除。多轮抽象 review 还可能导致 PR 被「煮过头」（overfitting / overcooking）。

**原话：**

> maybe a hot take but i now consider adversarial reviews mostly a waste of tokens. far better to use those tokens on empirical combined with formal verification.

> i have found very little value with code review in the abstract, agents tend to just get lost in the nitpicks and yagnis

来源：[2026-11-03 10:04](https://x.com/poteto/status/2117437607940681849)

> i think you can get into overfitting or "overcooking" a PR by going through multiple rounds of abstract code review

来源：[2026-11-03 10:34](https://x.com/poteto/status/2117445316043825393)

她澄清：自己反对的是「只让 agent 做代码审查、既不 empirically 跑、也不做确定性检查」。见 [2026-11-03 10:16](https://x.com/poteto/status/2117440753551204735)。

## 5. 无用注释会被 agent 复制扩散

**要点：** Agent 爱复制已有内容。解释临时 workaround 的「无害注释」可能变成代码库里的杂草。pstack `/no-comments` 被她称为除草剂：去掉无用注释，保留真正该留的，并尽量从第一性原理解决原问题。

**原话：**

> ban and delete most if not all code comments!
>
> agents love copying what already exists. a seemingly harmless comment explaining some temporary workaround is one of the worst viruses you can have in your codebase.

来源：[2026-10-14 07:24](https://x.com/poteto/status/2110149626133438732)

## 6. 「Good Code」定义之争（她的假设，不是已证实定律）

2026-10-11 她提出一个**明确标为 hypothesis** 的观点：可维护性不如以前重要，因为「让代码易改」的前提是人类改代码成本高，而 agent 让修改变便宜。她同时承认 clean code 往往以性能为代价，并说将来可能要写「agent 友好架构」原则。

这是有争议的公开讨论，本仓库如实记录她的原话与后续补充，不把它写成已验证结论。她后来把团队实践概括为：在「不读完所有代码」的情况下仍能 30 倍交付，且性能不差于上线时，并归因于 agent 友好架构「在驯服 slop」。见 [2026-11-05 00:26](https://x.com/poteto/status/2118017093677494706)。

**原话：**

> my hypothesis is that maintainability is not as important as it used to be. the whole point of “making code easy to change” was because it took a lot of human effort to change code. well, agents make it trivial!

来源：[2026-10-11 23:32](https://x.com/poteto/status/2109306052495946239)

> we will in fact probably discover and come up with new principles: principles of agent friendly architecture (i plan to write more thoughts about this soon)

来源：[2026-10-12 02:54](https://x.com/poteto/status/2109356992032817621)

## 7. Evals 出现在她的工作清单里

在回应「这么高的 PR 量还做什么」时，她列举的工作包括 performance、重构、修 bug、**harness improvements and evals**、后端、打磨、编译器与静态分析等。见 [2026-12-01 16:49](https://x.com/poteto/status/2127686467283714206)。公开帖没有展开具体 eval 指标或数据集，本版不编造细节。

## 8. 面向 agent 的非结构化文本可能是负债，要用 eval 证明它配得上上下文

**要点：** 2026-12-04 她把范围从「代码注释」扩到面向 agent 的非结构化文本。审计 prompt 里她点名 AGENTS.md、skills、cursor rules，以及架构/规格 markdown。

她认为这类文本大多是负债。若要严谨，应该跑 evals——可能会发现它反而伤害模型表现。更好的做法是把意图写进代码，让文本变得不必要。

被问到注释是否算非结构化文本时，她确认，并指向 pstack 的 `/no-comments`。被问到 docstring 和注释在 agent 时代是否还是标准时，她回答「agents don’t need it」。这是对本文件第 5 节 2026-10-14「ban and delete most if not all code comments」的延伸，不是把旧帖再说一遍。

**原话：**

> increasingly feel like most if not all of the unstructured text you have in your codebase is a liability

> if you're being disciplined about it you should run evals. you may be surprised to see that it can hurt model performance

> much better to make it obvious in code so no text is needed

来源：[2026-12-04 04:52](https://x.com/poteto/status/2128593148456898836)

> yes! pstack has a /no-comments skill you can run to get rid of the comments

来源：[2026-12-04 05:05](https://x.com/poteto/status/2128596544651927852)（确认注释算非结构化文本；所回复的问题只作上下文，不是她的原文）

> agents don’t need it

来源：[2026-12-04 05:08](https://x.com/poteto/status/2128597343419396354)（回答 docstring / 注释在 agent 时代是否仍是标准；问句不是她的原文）

同日 05:01 的跟帖是一份可复制的审计与盲目消融 prompt，全文见 [prompts.md](./prompts.md) 第 3.5 节，此处不整段重复。可复用步骤见 [ablate-agent-facing-text.md](../skills/ablate-agent-facing-text.md)。

2026-12-07 她把 ADR 当成这条原则的一个具体例子，没有重讲 12-04 那一串。@andrewingram 写，对 agent 撰写的代码库，ADR 带来的问题远多于它解决的问题（原文 “waaay more problems”；[他的帖](https://x.com/andrewingram/status/2129588477800939900)，不是她的原文）。她先回：

> agree

来源：[2026-12-07 01:47](https://x.com/poteto/status/2129633934023770114)

同一串里她接着说，应该用 eval 看 ADR 是在帮 agent 还是在害 agent，并引用自己 12-04 的那条非结构化文本帖：

> wrote about it here. you should eval whether ADRs help or hurt your agents

来源：[2026-12-07 01:59](https://x.com/poteto/status/2129636897622516071)，引用 [2026-12-04 04:52](https://x.com/poteto/status/2128593148456898836)。12-04 的审计 prompt 不在这里再抄。

同日有人说用了她那份审计 prompt 之后，自己测得 token 少了 43%、同样的任务快了 30%。数字是该用户的自述，不是她给出的指标。对方原话里的实测句是：「用了土豆姐这个提示词之后，实测我的 Token 消耗量节约了 43%！！同样的任务完成速度还变快了 30%！」（[@KinGao476942](https://x.com/KinGao476942/status/2129583426621898869)）。她只回了：

> 感谢实测！

来源：[2026-12-07 03:45](https://x.com/poteto/status/2129663553351069733)

2026-12-08 她又把同一件事说成：可以对仓库里全部非结构化文本（rules、skills、docs）自己做一套 eval，看它是在帮 agent 还是在害 agent。没有附分数：

> i do mention evals, you can create your own suite of evals on all of the unstructured text you have in your repo (rules, skills, docs) to see whether it improves or hurts agent performance

来源：[2026-12-08 07:20](https://x.com/poteto/status/2130080052738203742)

## 9. 这场对谈把 skill eval 讲得更具体

2026-12-04 她转发的 Latent Space《Deep Dive on Grok Bot 1.0》里，把 skill eval、消融、跨模型家族评委和「人好读不等于 agent 更好」讲得更具体。细节与短摘见 [talk-grok-bot-1-0-deep-dive.md](./talk-grok-bot-1-0-deep-dive.md) 第 4 节；可复用步骤见 [opt-in-short-skills.md](../skills/opt-in-short-skills.md)。本场没有给出公开数据集或指标，不编造数字。

## 10. 确定性的约束和护栏，比一堆规则和 skill 更省 token

**要点：** 2026-12-06 她在回复里把讲演中的一点再说了一遍：把约束和护栏做成确定性的，是省 token 的办法，而且远比堆一批规则和 skill 便宜。这和本文件第 2、3 节的分层，以及 [ablate-agent-facing-text.md](../skills/ablate-agent-facing-text.md) 里「能强制的先做成检查」是同一方向。

**原话：**

> i mention this in my talk, but making constraints and guardrails deterministic is a great way to save tokens - far cheaper than a bunch of rules and skills

来源：[2026-12-06 16:48](https://x.com/poteto/status/2129498256610832769)

同一天下午，有人问怎样让输出每次格式都一样。她指向已收录的长文，并说里面的 @bot 模板可以把工作流变成确定性代码。见 [automation-engineering.md](./automation-engineering.md) 第 4 节，不重讲那篇长文。

2026-12-08 的清单把同一方向说成：这些技术大多是把 agent 的判断推进确定性。原话和七个标题在 [pitfalls-and-failures.md](./pitfalls-and-failures.md) 第 6 节，这里不重抄。

## 11. 苦涩教训：僵硬流程大约六个月就会过时

**要点：** 2026-12-07 她在工厂争论里补了一句 bitter lesson：模型大概会自己以类似工厂的方式干活，所以任何僵硬流程大约六个月就会过时。「六个月」是她当时的说法。这场争论的长帖在 [pitfalls-and-failures.md](./pitfalls-and-failures.md) 第 6 节。

**原话：**

> yes! not to mention that the bitter lesson will probably mean that models will just do work in a factory-like way anyway, so any rigid process is going to be obsolete in 6 months

来源：[2026-12-07 03:27](https://x.com/poteto/status/2129659058378453421)

## 12. potetolang：用 eval 看模型会不会写她的语言

**要点：** 2026-12-08 她说自己在做一门新的编程语言，工作标题叫 potetolang，并说还没好。帖子没有写语法、类型或编译器的实现。有人问编程语言是否还重要，并用「愿不愿意从此只用 Fortran」作比方（[问帖](https://x.com/johncrickett/status/2129976982297587723)，比方是他的）。她回：还重要，所以她在做一门新的。又有人问工作标题（[问帖](https://x.com/ALL_Jonah/status/2130042742789087621)），她说 potetolang。再有人问什么时候能用（[问帖](https://x.com/codenameirvin/status/2130067146638061832)，问句不是她的）。

**原话：**

> they do, which is why im making a new one

来源：[2026-12-08 04:35](https://x.com/poteto/status/2130038420743618656)

> potetolang is my working title

来源：[2026-12-08 04:56](https://x.com/poteto/status/2130043797228908683)

> when its ready™ (hopefully soon)

来源：[2026-12-08 08:47](https://x.com/poteto/status/2130101816016953729)。“its” 按原帖，没有撇号。

她还把语言选择说成 agent 的一种 harness。这句没有展开语言本身：

> btw if you think about it, your choice of programming language is a form of a harness for your agent too

来源：[2026-12-08 05:59](https://x.com/poteto/status/2130059661785133223)

@syntaxgeek_ 写，一门全新的语言没有模型训练过的对齐，并问新语料的成本怎么算（[他的帖](https://x.com/syntaxgeek_/status/2130051285671899459)，「zero model-trained alignment」是他的判断，不是她的测量）。她的回复是：前沿模型写她的语言出乎意料地行；她有一套 eval，看模型能把 potetolang 写成什么样，再据此改语言设计和带有帮助信息的编译器诊断。帖子没有给出分数、样例或诊断文案。她另写，模型智能会泛化到分布外，这件事容易被忘掉：

> frontier models are surprisingly capable at writing my language! i have an eval suite where i measure how well they can write potetolang and i make improvements to the language design & compiler diagnostics with helpful messages that way

> model intelligence generalizes out of distribution, something that people tend to forget

来源：[2026-12-08 05:31](https://x.com/poteto/status/2130052681280434425)

同日她还回 @EliottTeiss：自己在做一门新语言来解决这件事。对方担心的是 TLA 证明和代码实现对不上，并提到从代码生成证明、Kani 这些（[他的帖](https://x.com/EliottTeiss/status/2130071136994242857)，不是她的语言设计）。她没有在回复里说明语法或语义：

> yep, i'm making a new programming language to fix this

来源：[2026-12-08 08:45](https://x.com/poteto/status/2130101474701324401)

2026-12-09 03:14 她回复 @southpolesteve。对方说 “we're gonna see a dozen new programming languages by end of jan”（[对方原帖](https://x.com/southpolesteve/status/2130141944017756513)，不是她的原文）。她只回了：

> im doing my part

来源：[2026-12-09 03:14](https://x.com/poteto/status/2130380605074604506)

@AnujFulari 接着问为什么要造新语言（[问帖](https://x.com/AnujFulari/status/2130385369212633312)，不是她的原文）。04:32 她把这门语言说成更好的 pstack：做进语言本身，并且形式化验证。工作标题仍是上面已收录的 potetolang，这里不重复那句。帖子没有写语法。pstack 作为会收缩的临时补丁见 [tools-and-stack.md](./tools-and-stack.md) 第 2 节。弯引号按原帖：

> imagine an even better version of pstack but it’s fully integrated into the language itself and formally verified

来源：[2026-12-09 04:32](https://x.com/poteto/status/2130400086610063457)

05:37 她发了命名投票，正文是 “help me name my new programming language”。选项是 potetolang / vodka / soju / other (suggest pls)。投票已于 2026-12-10 05:37（Asia/Shanghai）截止，potetolang 得票最多。不记票数和百分比。她本人没有发帖宣布结果。来源：[2026-12-09 05:37](https://x.com/poteto/status/2130416612415328414)

05:48 她在投票下用一句玩笑解释 vodka / soju：

> lol the idea there was distilled poteto = vodka/soju

来源：[2026-12-09 05:48](https://x.com/poteto/status/2130419173142712498)

2026-12-10 08:19 她回复 @kudarivinay。对方问这是否取决于语言在训练数据里的占比（[对方原帖](https://x.com/kudarivinay/status/2130818060491919803)，不是她的）。她再次重申模型智能会泛化到分布外，并以自己的语言为例：前沿模型写它完全不吃力，她有 eval 套件可以证明。本节前面 12-08 05:31 的 “generalizes out of distribution” 不在这里重抄。帖子没有给分数，不补。弯引号按原帖：

> model intelligence generalizes out of distribution. for example in my language, frontier models don’t struggle at all to write it well (I have eval suites proving it)

来源：[2026-12-10 08:19](https://x.com/poteto/status/2130819641778012596)

08:23 她回复 @topclanker。对方说，一种不需要被读就能理解的语言是矛盾的（[对方原帖](https://x.com/topclanker/status/2130817646081740875)，不是她的）。她没有展开，只写了一句。分层图和 Roblox 那条长回复在 [team-and-process.md](./team-and-process.md) 第 8 节。

> i have some ideas im toying with

来源：[2026-12-10 08:23](https://x.com/poteto/status/2130820774428860920)
