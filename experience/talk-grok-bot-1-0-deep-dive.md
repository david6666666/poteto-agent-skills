# 讲演笔记：Deep Dive on Grok Bot 1.0

Latent Space 在 AI Engineer CODE 现场录的一期访谈，嘉宾是 Lauren Tan（@poteto）与 Matt Palmer（@mattyp）。公开页标注约 63 分钟；X 成片 `duration_ms` 为 3760429（约 62 分 40 秒）。

这不是仓库里已有的两场讲演：

- [如何把大量 PR 做到生产](./talk-2500-prs.md)（约 38 分钟，2026-09）
- [All Code Is Slop (Except Mine)](./talk-all-code-is-slop.md)（约 17 分钟，AI Engineer CODE 主舞台）

本场是 1.0 发布前后的对谈，补了技能评测、上下文污染、多 bot 协作和「专用计算机」等她在帖子里较少展开的细节。

本篇根据公开文字稿整理，**不是**画面逐镜分析。主要依据：

- [Latent Space 节目页](https://latent.space/p/deep_dive_on_grok_bot_1_0_lauren_tan_matt_palmer_spacexsi/)（标注 2026-12-03）
- 同一页链出的[官方 VTT 文字稿](https://rss.beehiiv.com/podcasts/transcriptions/01a23f49-35b8-7e4b-966e-e7154afe9eb1.vtt)
- 她转发并引用的 X 成片：[swyx 原帖](https://x.com/swyx/status/2128724609763877013)；她的转发（[2026-12-04 13:35](https://x.com/poteto/status/2128724861879230593)）与评语 “this was a ton of fun!”（[2026-12-04 13:40](https://x.com/poteto/status/2128726142148628828)，Asia/Shanghai）
- 节目页称为「带标注的 YouTube 成片」：[Why Bots are Hot](https://youtu.be/wyM8cSv85hk)（用于对照章节；本篇未做画面分析）

官方 VTT 是自动转写，常把 Grok Bot 写成 GroqBot / GraphPad，把 pstack 写成 PStack / P Stack。下面短摘已改回通行写法，不改变原意。说话人按上下文判断：主持人是 swyx；两位嘉宾会标明。拿不准的不写成她的原话。

时间码按官方 VTT。swyx 原帖和节目页的章节略有出入，以 VTT 为准。

## 一句话

先把 connectors、Slack 和会议接进同一只 bot，让它自己去取上下文；技能保持短、默认选择加入，并用 eval 证明它配得上上下文。多 bot 协作和「专用虚拟机」是方向，但身份与社交线索仍要靠 harness 补；产品判断和「有没有把事做完」不能被工厂式 setup 代替。

## 1. Connectors、Slack，以及把助手放进真实协作场景

她说自己用 Grok Bot 的关键是接上大量 connectors（日历、Google Sheets、银行、X Money、X 等），这样 bot 能主动抓上下文，不必她再复制粘贴。她也越来越多在 Slack 里跟 bot 说话：和同事（例如 Matt）在同一条线程里一起跟 bot 讨论功能。她提到当时刚上线的 Cursor Projects multiplayer，也可以由 Grok Bot 去驱动。

> the trick for me is having a lot of connectors. … it's made my Grok Bot so powerful at grabbing all of the context that I would otherwise have to copy-paste to my agent. … it can grab that for me proactively as well.

> I actually find myself talking to my bots a lot on Slack, and that unlocks this new multiplayer capability

（约 06:11–07:08。）

她把下一阶段概括成：助手不再只藏在桌面 UI 里，而要活在 Slack / Teams 这类真实场景中。

Matt 把采用路径分成三档，并说第一档「就是 Lauren 说的：先接上这些东西，再开始提问」：

1. 先接三样常用工具，问那些在原应用搜索里找不到的问题；他入职 Cursor / SpaceXSI 时给自己定的目标是少给经理 Lee Robinson 发 Slack，很多答案其实已在知识库和 Slack 里。
2. 反观日常工作：「如果这件事要雇人做，能不能雇一只 bot？」
3. 多只 bot 分工，例如一只去 X 上收集反馈，再交给另一只去拉起 Cursor 云端 agent。

主持人问有没有第四档。她不太喜欢 factory 这个词，但认为方向是：编码 agent 能从构想、写代码、部署、监控到修 bug 自动跑通；个人助理型 bot 则更像可短信、可打电话、会记住你的同事。

> the idea is really … empowering your agents and bots to the degree where a lot of the things that you used to have to do by hand, you can now have an agent do completely end to end.

（约 09:53–11:06。）

会议场景她举的例子：bot 知道她在做性能，她人在 AIE 没参会时，bot 代为参加客户会，听到有人提加速想法，再把这一点接回她正在做的工作。Matt 补充：多数人不知道可以把 bot 头像设成动图，它进会时会带上这个形象；Lauren 演示过带武士刀的动画形象。更实际的是 bot 不只在会里听，还能在会议聊天里被点名去查 X、Notion 等已连接的工具。这些是产品演示，本篇不把动图头像写成工程方法。

## 2. 11,000 个 PR 不等于 11,000 个新功能

她把数字放回自己那次 CODE 主舞台讲演的语境（详见 [talk-all-code-is-slop.md](./talk-all-code-is-slop.md)）：

> we shipped 11,000 pull requests last month. That does not mean we have 11,000 new features. In fact, only maybe, like, less than 20% of those PRs go to new features. The rest of it goes to polishing, you know, fixing bugs, making the application more reliable, faster, more performant. … that part of teams, you know, having good taste and judgment hasn't really gone away.

（约 15:10。）节目开场冷开场也用了前两句。她在后文再次强调：尽管 PR 量很大，他们也在不断 unship；真正决定留下什么的，是内部是否形成产品市场契合，而不是谁喊要这个功能。产品愿景这件事，她认为目前还不能用 agent 替换。

内部习惯是猛 dogfood：常用内部构建发现新功能，再进对应 Slack 频道给反馈，或直接问自己的 bot「这是什么功能」。早期一个反复出现的争论是：为 Grok Bot 做定制 UI，还是更彻底地走 agentic。她觉得现在平衡得还可以——应用里的 UI 功能数量和刚发布时差别不大，没有堆上大量按钮和弹窗。

她还提到常用 feature flag：她会先不跟大家打招呼就做成实验，再拉同事试用；没有内部产品市场契合的功能不会发出去。开发是自下而上的。

## 3. pstack 会收缩；「用你自己的话」对准意图

主持人原本以为她会在主舞台讲演里讲更多 pstack。她的回答是：自己在 X 上确实常谈 pstack，但长期看这个 skill 插件会越来越小，甚至可能删掉一些 skill，因为模型会更强。他们能跑得快，更多是因为在读代码、想架构。

> I actually feel that in the long term that skill plugin's gonna shrink and shrink and shrink. Maybe I'll even delete skills because the models just get more capable. But I think where … we've spent a lot of our time is, like, actually reading some of the code and thinking about our architecture, and that's kind of why we're able to move so fast.

（约 16:13。）后文她又说，也许一两年后 pstack 会变成「正在消失的插件」。这和已有笔记里「skill 是加分项、验证与代码约束更根本」是同一方向，本场把「模型变强后主动删 skill」说得更明确。2026-12-07 她在帖子里又说了一遍：disappearing plugin，临时补丁，直到模型自己会做；原话和她写下的拼写见 [tools-and-stack.md](./tools-and-stack.md) 第 2 节。

她当前最喜欢的一条是 `/in-your-own-words`：大约一句话，让 agent 用自己的话复述你刚说的内容。原因是 agent 已经能默认写出不错的代码，瓶颈变成意图——它是否真听懂、是否在做对的事。她做游戏配乐、自己没有音乐词汇时，也常用这条来核对。主持人把这称作给 coding agent 最被低估的建议之一：模型能连续干几小时甚至几天时，先确认它理解你要什么。已有 skill 见 [align-intent.md](../skills/align-intent.md)；原帖出处仍以 2026-10-14、2026-11-01 为准，本场是她再次亲口展开。

附带一则：讲演标题 *All Code Is Slop (Except Mine)*，她说是自己把 Grok Bot 指向她的 X 帖、请它起的。

## 4. 技能要短、默认选择加入，并用 eval 证明它有用

Matt 转述她的一个思路：先让 agent 把一件事做成，再抽象高一层，变成可复用 skill；模型换代时要拆除或删掉过时 skill，否则只是在往上下文里灌。他提到 pstack 的「保护上下文」，以及 skill 并非彼此隔离——另一个 skill 的存在可能影响当前 skill。主持人推测「实践上 100 个 skill 已是绝对上限」（因为描述也会占上下文、可能被截断）；她表示完全同意，并解释了自己的做法：

> that's why for pstack, all of the skills actually have this front matter field called disable model invocation. … most harnesses, if not all, will respect that, and basically … it tells the harness, “Do not auto-inject that description into the agent's context window,” like the default context window. … it's more opt-in … because I'm … very aware of this problem of … too much context pollution … from just random skills that … should not be applied to every conversation.

（约 22:44。）主持人归纳：她用 skill 更像宏展开——只有自己明确调用时才拉进来；早期 skill 设计里那种「始终在场的氛围」通常并不想要。她还说会把正文写得相对短，把材料放到 assets / references 里；很多 V1 skill 正文能有上万词，她觉得难以理解。

她把现在的 skill 更多看成省得重复打字的已保存 prompt。模型还不强时，skill 里会写「先做 A，再跑这条命令」这类 how；模型变强后，skill 里该留的东西应当缩小。同时：

> a skill that is easy to read for a human doesn't necessarily translate to better performance for an agent.

若要客观使用，值得做 eval、消融；对会默认、反复用到的 skill 更值得做。Matt 那种「剪视频偏好」类已保存 prompt，则不必评那么深。她说 pstack 里也有 eval playbook：一起写 rubric，用 LLM 做评委跑 eval，并且会再用**另一个模型家族**的评委交叉比较——因为她发现模型往往更偏向自家模型的回答。

主持人提到把「这次遇到的 bug」记进 skill、下次禁止再犯；她同意那会变成一份 bug 清单，是糟糕的 skill，也是一种过拟合。她设计 pstack 时更偏向原则类 skill：把教训蒸馏成「好工程师」的稳定原则，而不是罗列具体事故。例子是 attack the premise：卡住时先质疑问题的前提，而不是假定原假设成立。可以先从具体事故出发，再往上抽一层。

她还在想下一代 skill 会不会更有主张：随 skill 附上代码（有的只是示例，有的也许该是可运行代码），以及每次调用写入自己的日志。有人想把 skill 当记忆用，她觉得这个原语目前很有用，但还很初级，不一定为此设计得好。

可复用步骤见 [opt-in-short-skills.md](../skills/opt-in-short-skills.md)。

## 5. Harness 还在托着模型；身份是多 bot 的难点

她同意一个判断：harness / 系统提示 / skill 里有不少是「模型现在还不会」的补丁，模型变好就该拆掉。她认为目前 harness 还在托着模型一把；大概六个月到一年，harness 可能继续缩小，但新体验、新玩法如果还没进权重，仍可能需要定制 harness。她提到同事 Jediah 在 AIE New York 做过相关讲演，本篇未核对该场。

她自己大约有 10 到 15 只 bot，它们会互相协调，但她也说「现在几乎没法让两只 bot 把对话谈清楚」。难点是模型还不善处理身份和社交线索：分不清谁在说话，也不知道该更听产品负责人和普通闲聊的区别。这类问题目前可能还要 harness 教；模型更强之后也许能自己概括人类如何协作。尽管如此，已有能用的例子：每只 Grok Bot 都能进 Slack，她会让自己的 bot 去跟同事 Ian 的 bot 谈，并带一个 PR 回来。她形容「还可以，还能更好」，视为同事式 bot 的早期信号，大概还要六个月到一年才更接近「虚拟同事」。不要把「已经很顺」写成现状。

> Hey, go chat with Ian's bot and figure this out, and come back to us with a PR.

（约 34:03；开场冷开场也用了相近的句子。）

关于「为什么 bot 要有自己的计算机」：她把时机和基础设施放在一起讲。Cursor 做云端 agent 已经很久，Grok Bot 建在这些能力之上。每只 bot 有自己的计算机和虚拟机，而不是只活在你的电脑里，才会开始更像一位有自己东西的同事。Matt 从产品差异补充：这是带终端和浏览器的 Linux VM，可安装兼容软件；Cursor 插件也是 Grok Bot 插件。画面和安装步骤以原片为准，本篇只记口头结论。

## 6. 翻译日常工作本身是技能；反对生产力表演

谈到非工程师同事时，她说真正困难的是把每天做的事翻译成自动化，这本身是一种技能；Grok Bot 的形态只是让人可以靠说话来做这件事。生活与家庭向的用例她和 Matt 都举了一些（日程、学校邮件、咖啡店经营、Claire Vo 的 bot 模板等），工程方法论弱，此处不展开。

被问到「怎样算走太远」时，她对「模型有没有意识」不做硬结论。对烧大量 token 却说不清交付了什么，她称为 productivity theater：有人在搭「工厂」，这个触发那个，结果工厂什么也不生产。判断标准很简单：

> What was your goal? Did you get the thing done that you intended to do? If your goal was to ship something, and you're not shipping something, and you're spending all your time configuring your setup, well, then that is a poor use of money, which is what tokens are essentially.

（约 56:34。）她也承认实验若能改进行为、两个月后还能派上用场，可以算学习，不等于白费。她拿代码重写作比：从 PHP 迁到 Rust 变快，往往不只是换语言，也用上了做第一个系统时的教训；第一个系统并非没有价值。被问如果重写 Grok Bot 会怎么做时，她说他们其实一直在重写、一直在按「六个月后的模型」而不是「六个月前的工具」来想，否则就是在亏待用户。

## 7. 反馈可以交给 bot，再进团队 Slack

收尾时她说，很多人不知道可以直接让自己的 bot 给团队送反馈：消息会进他们的 Slack 频道，再由一些 bot 接住并跟进。这和仓库里已有的「反馈到合并」闭环一致，见 [feedback-to-merge-loop.md](../skills/feedback-to-merge-loop.md)，本场补了一个具体入口。她在当天稍后还引用官方更新帖，写了 “keep the feedback coming!”（[2026-12-05 03:10](https://x.com/poteto/status/2128929963403247774)），与节目收尾的口头建议一致，但那条本身是产品转发，不另做经验条目。

## 与已有笔记的关系

- 11,000 PR、回滚与质量数字的主出处仍是 [talk-all-code-is-slop.md](./talk-all-code-is-slop.md)；本场补充的是「其中不到两成是新功能」以及 unship / 内部产品市场契合。
- `/in-your-own-words` 的原帖与 skill 已在 [align-intent.md](../skills/align-intent.md)。
- 「把意图对准再开工」、避免过拟合式 skill，可与 [evals-and-quality.md](./evals-and-quality.md) 对看。本场把 skill 消融、跨模型家族评委说得更具体，但没有给出公开数据集或指标，不编造数字。
