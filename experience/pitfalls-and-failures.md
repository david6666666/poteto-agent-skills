# 坑、代价与她明确不推荐的做法

以下条目都来自她自己的提醒或反思，而不是对他人的转述。日期均为 Asia/Shanghai（UTC+8）。

## 1. 微管理 agent，却不修正环境

反复口头纠正同一类错误，却不把约束写进架构、类型和检查，是她点名的陷阱。见 [experience/agent-workflows.md](./agent-workflows.md) 与 [2026-10-04 08:31](https://x.com/poteto/status/2106542593656111276)。

## 2. 把 slop 当成「发生在自己身上的天灾」

她批评有人把自己写成对 slop 无能为力的旁观者，并给出两条她认为能切穿噪音的做法：给 agent 自验证能力；把代码库当成记忆，持续把坏模式变成约束。见 [2026-10-13 01:37](https://x.com/poteto/status/2109699980248408574)。

**原话：**

> something that keeps bothering me is how some people see slop as something that is happening to them, like they're some kind of helpless bystander powerless to do anything about it

## 3. 对抗式、纯抽象的代码审查

浪费 token，agent 容易陷入 nit 与 YAGNI；多轮抽象 review 可能把 PR「煮过头」。见 [2026-11-03 10:04](https://x.com/poteto/status/2117437607940681849)、[2026-11-03 10:34](https://x.com/poteto/status/2117445316043825393)。

## 4. 临时注释 / 变通说明变成「病毒」

Agent 会复制已有注释与 workaround，使技术债快速扩散。见 [2026-10-14 07:24](https://x.com/poteto/status/2110149626133438732)。

## 5. Routine 触发过勤

定时 routine 过密会很贵；她建议定时最密到每小时，订阅型要先过滤事件。并建议改成事件驱动，只在需要时唤醒。见 [2026-11-01 01:18](https://x.com/poteto/status/2116580481236115933)、[2026-12-02 02:07](https://x.com/poteto/status/2127826975704088770)。

## 6. 把「再堆一批 agent」当成工厂

自动化（触发/日程 + cloud agents）是有用积木，但「解决方案就是扔进去越来越多 agent」既贵且在移动目标。见 [2026-11-07 11:26](https://x.com/poteto/status/2118907880082690474)。在高风险项目上，她也不认为「丢更多 agent」本身能解决问题。见 [2026-11-07 12:09](https://x.com/poteto/status/2118918782924308716)（该帖是对他人「dunk」的回应，核心句是：if the solution to high stakes projects is throwing more agents at …）。

2026-12-06 她把同一立场收成两句，并引用已收录的 AIE 演讲预告（[2026-11-15 02:36](https://x.com/poteto/status/2121673563489140863)，见 [talk-all-code-is-slop.md](./talk-all-code-is-slop.md)）：

**原话：**

> centralized software factories are planned economies
>
> bet on individual excellence instead

来源：[2026-12-06 09:10](https://x.com/poteto/status/2129382835240710394)

同日 09:55，有人说个人卓越可以贡献进那座集中式工厂（[对方原帖](https://x.com/shreyas1009/status/2129389700171612667)，不是她的原文）。她补了一句：

> the models will not need centralized factories

来源：[2026-12-06 09:55](https://x.com/poteto/status/2129394289289355290)

2026-12-07 这场争论的中心，是她回复 @ZoharEiny 的长帖。对方引用了上面 09:10 那两句并表示不同意，主张把 coding agent 当成集中式工厂里的共享基础设施（[他的帖](https://x.com/ZoharEiny/status/2129603322252304652)，不是她的原文）。她的回复是长帖全文：

**原话：**

> that’s why in my talk i say to invest in your codebase, static analysis, verification to let your code and workflows govern themselves
>
> thinking of engineers as a cost center is precisely the problem. I would rather have a small team of cracked engineers than a large one forced to use some centralized workflow defined by management
>
> engineers don’t want a centralized factory, CTOs do

来源：[2026-12-07 01:10](https://x.com/poteto/status/2129624509712138361)

她随后向 @zachlloydtweets 说明自己说的 centralized 是谁来规定工作方式：

> what I mean is that engineers should define core infra, not management. i mean centralized in that your CTO/VPE decides how work gets done

来源：[2026-12-07 01:21](https://x.com/poteto/status/2129627282386071756)

对方接着问：若是大型、并非全是 cracked 工程师的团队，CTO 会选集中式工厂还是个人卓越（[提问](https://x.com/ZoharEiny/status/2129658987880607871)，不是她的原文）。她先只回了一篇文章链接，见 [team-and-process.md](./team-and-process.md) 第 6 节；后又写：

> fire the CTO for building such a team

来源：[2026-12-07 05:55](https://x.com/poteto/status/2129696153935733057)

2026-12-07 04:47 有人接着说，多数公司并没有清一色的 cracked 工程师，大型组织里很多人在 coast，个人卓越对这种组织不可行（[对方原帖](https://x.com/BrandonTam29/status/2129679026268893569)，判断是对方的）。她的回复是：

> these companies may not exist in 5 years

来源：[2026-12-07 07:18](https://x.com/poteto/status/2129717113413906588)

同一串里她还写，集中式工厂是把 agent 出现之前的官僚作风带进 agent 时代；最好的软件仍然来自最熟练的建造者。地板在升高，天花板也在升高：

> yup. centralized factories are for teams that want to bring their pre-agent bureaucracy into their agentic era
>
> but the best software has and always will be made by the most skilled builders. the floor is rising, but so is the ceiling

来源：[2026-12-07 06:04](https://x.com/poteto/status/2129698467220197418)

她认为这个词本身已经被用滥，希望讨论的是新的积木和原语：

> this is why the term just needs to go, it’s been so diffused as to be meaningless. it is the web 2.0 of the agentic era
>
> it’s just software engineering evolving and i wish we would talk about the new building blocks and primitives rather than sell factories

来源：[2026-12-07 05:51](https://x.com/poteto/status/2129695258489590050)

苦涩教训，以及「任何僵硬流程大约六个月就会过时」，原话在 [evals-and-quality.md](./evals-and-quality.md) 第 11 节。低创造性杂务可以交给 KTLO agent，见 [automation-engineering.md](./automation-engineering.md) 第 7 节。把约束做成确定性的以省 token、以及用 eval 判断 ADR 有没有帮助，见同文件第 10 节和第 8 节。pstack 会收缩到消失，见 [tools-and-stack.md](./tools-and-stack.md) 第 2 节。2026-12-08 的清单在本节末尾，不另开 skill。

同日 03:31 她转发了 @ThePrimeagen 反对 software factories 的帖，没有另加文字（[她的转发](https://x.com/poteto/status/2129659987463168423)，[原帖](https://x.com/ThePrimeagen/status/2128938921732309390)）。06:07 她用 💯 表示同意，并转发了 @kunchenguid 的说法：这个词几乎只被正在建造和售卖 software factory 的人使用。那句话是对方写的（[她的回复](https://x.com/poteto/status/2129699172777603338)，[她的转发](https://x.com/poteto/status/2129699260832882856)，[原帖](https://x.com/kunchenguid/status/2129691000952279073)）。

2026-12-08 05:08 她说这是自己关于 “software factory” 要说的最后一次，并贴出一份从 AIE 演讲里抽出来的清单，让工程师去问自己的 agent、自己学、自己写进代码库。原帖每条标题下还有细项，这里不整段重抄。她给出的七个标题是：

> 1. Codebase shape (the right thing is the easy thing)
> 2. Static analysis (catches problems before anything runs)
> 3. Testing (checks behavior on examples)
> 4. Formal methods (proves behavior on all inputs)
> 5. Runtime (checks what actually happens in production)
> 6. The feedback loop (what makes all of the above usable by agents)
> 7. Agent judgment

**原话：**

> here's the last thing i'll say about "software factory" - a term that has been so semantically diffused to become a meaningless weasel word.

> most of these techniques push agent judgment into determinism, leading to more predictable results, and much more token efficiency as your codebase governs itself.

> there is a tiny sliver of things that require agent judgment in the form of rules or skills. these need to be eval-ed so you can rigorously confirm if they actually improve outcomes or not.

> the best "factories" are the ones you build and design yourself with your own code!

来源：[2026-12-08 05:08](https://x.com/poteto/status/2130046873268334977)。帖子指向的仍是已收录的 AIE 演讲 [YouTube](https://www.youtube.com/watch?v=O_zcc6Xl12g)。

05:32 她补了一句，清单里漏了 statecharts 和 state machines。帖子没有写它们怎么接进上面七类：

> ah forgot to add statecharts and state machines to my list

来源：[2026-12-08 05:32](https://x.com/poteto/status/2130052859177881847)

05:14 她在清单下面跟了一张图，没有另加文字。图上的句子是：wait "software factory" is just good software engineering? 来源：[2026-12-08 05:14](https://x.com/poteto/status/2130048297712636033)

同日她继续说这个词不值得用。回复 @GergelyOrosz 时，拼写按原帖保留 “succumb”：

> a vague marketing term to sell you a product. it was maybe useful in the beginning, but it has succumb to semantic diffusion and lost all meaning.

> rules and skills and unstructured text should be reserved only for things that actually require agent judgment

来源：[2026-12-08 04:55](https://x.com/poteto/status/2130043464859476063)

@zach_bai 认为不该把这场变化又叫回 “just software engineering”，工厂比喻虽不完美，放弃给它起名显得懒（[他的帖](https://x.com/zach_bai/status/2130067387395539335)，不是她的原文）。她的回复是，工程里要精确，没人说得清 factory 指什么；lint、eval、agent harness 算不算工厂都说不清。代码本身没变，agent 只是替人写。用穿孔卡、编译语言，或用 markdown 让 agent 写（她加了引号里的 “probabilistic programming?”），到头来仍是软件工程：

> is a lint rule a factory? is an eval a factory? is  an agent harness a factory?

> whether you wrote code with punchcards, compiled languages, or in markdown with agents ("probabilistic programming?"), it's still software engineering at the end of the day

来源：[2026-12-08 06:48](https://x.com/poteto/status/2130071904333484180)。引语里 “is” 和 “an” 之间的两个空格按原帖保留。

@AdamThyer 说还是需要一个词才能讨论，并问她能不能给一个比 software factory 更广的叫法；米其林厨房是他转述她用过的比喻（[他的帖](https://x.com/AdamThyer/status/2130054214638579987)，不是她的原文）。她只回了两个词：

> software engineering

来源：[2026-12-08 05:57](https://x.com/poteto/status/2130059137123807518)

@0xblacklight 说在某种定义下，vscode 或 cursor 也可以算工厂的一个部件（[他的帖](https://x.com/0xblacklight/status/2130073580734185544)，不是她的原文）。她回，按这个定义任何软件或工具都能算进去，这个词就并不比 software engineering 更有用：

> but under this definition, any software or tool could be called a part of a factory, so i'm not sure why the term is any more useful than software engineering

来源：[2026-12-08 07:07](https://x.com/poteto/status/2130076668438200546)

@GergelyOrosz 猜，软件工厂厂商这么强调 FDE，是因为他们在客户那里补的其实是软件工程基本功（CI/CD、可观测性、feature flag，也许还有形式化方法入门）；没有这些，「软件工厂」转不起来（[他的帖](https://x.com/GergelyOrosz/status/2130094538043641942)，猜测是他的）。她只回了：

> 🎯

来源：[2026-12-08 08:33](https://x.com/poteto/status/2130098368341000695)

同日她还转发了 @musashi_dev 的长帖。对方把 factory 说成 agent-native codebase，并写了自己的分层和流程。那篇是他写的，这里不转载（[原帖](https://x.com/musashi_dev/status/2130035999786852628)）。

## 7. 形式化方法的边界与规格漂移

Formal methods 不能证明规格本身正确；规格不是代码，存在 drift 风险，需要经验验证配对。定理证明与有界模型检测各有代价。见 [2026-11-06 02:52](https://x.com/poteto/status/2118416074601545968)。验证本身也是近似，仍可能错。见 [2026-10-12 08:09](https://x.com/poteto/status/2109436202554372476)。

2026-12-08 她说团队已经开始为一部分代码写更多 TLA+ 和 Lean 规格。规格和代码仍然难保持同步，但帮他们找到并修过分布式系统的 bug，例子是 grok bot 的用户通知。帖子没有给规格条数或通过率：

> yeah, we have been starting to write more TLA+ and Lean specs for some parts of our code. it's still difficult to keep them in sync with the actual code, but it has helped find and fix distributed system bugs like with user notifications in grok bot

来源：[2026-12-08 05:26](https://x.com/poteto/status/2130051332526489634)（回复 @sbalujaish；问句不是她的原文）

## 8. 过时 skill / 更新 skill 前要做评估

有人问 skill 更新策略时，她的回答是：若只是把过期内容刷新，可以；否则会让它先跑一遍 eval。见 [2026-11-28 01:57](https://x.com/poteto/status/2126374995098288438)。

**原话：**

> depends on the skill. if it’s updating something that’s stale it’s fine, otherwise i will make it run an eval first

（该句来自对提问的回复，完整上下文见原帖。）

## 9. Bot 很多并不更好管

「少量好 bot 比一大队更有用、更好管理。」见 [2026-11-01 01:01](https://x.com/poteto/status/2116576229319233596)。

## 10. 不要默认把写作交给 agent

她坚持文档和对外文字自己写，以免停止思考、也避免表达失真。见 [2026-10-13 13:52](https://x.com/poteto/status/2109885001584292091)。这是她的个人原则，不是对所有文档场景的强制禁令。

## 11. 侧项目做法不等于生产规范

「不用 CI、agent 自己合 PR、游戏四天约 1,150 个 PR」等，是她公开的个人/演示项目节奏（例如 tibo.dog 相关帖 [2026-11-02 07:57](https://x.com/poteto/status/2117043478140276847)、[2026-11-03 11:06](https://x.com/poteto/status/2117453342477852824)）。核心生产路径上她又提到 agentic codeowners 与人类批准。不要把侧项目吞吐直接套到受监管或高风险系统上。
