# Agent 工作流

整理她如何把 agent 用进日常工程：先对齐意图，再给环境与验证，而不是逐条盯梢。日期均为 Asia/Shanghai（UTC+8）。

## 1. 先改环境，不要微管理每一个 agent

**要点：** 反复纠正同一类错误时，应把纠正写进架构、类型和检查，而不是反复口头「再改一下」。她把涌入代码库的提交比作快速生长的盆栽，要用约束去修剪，而不是放任或每刀都亲手管。

**原话：**

> it's easy to fall into the trap of micromanaging your agents instead of correcting the environment that shapes its behavior.

> i like to imagine that commits rapidly flowing into the codebase are like a bonsai tree rapidly growing in whatever direction it pleases. what you want to do is not to give in to the chaos, but tame it intentionally with the right constraints

来源：[2026-10-04 08:31](https://x.com/poteto/status/2106542593656111276)

同帖介绍 pstack 的 `/correct`：若你不断纠正同一类错误，它会找出模式，并用 architecture、types、checks 去修。她还建议用 `/poteto-mode` 开一个 Project agent，结合 `/correct` 与 `/architect` 回看历史提交，找 agent 最常踩的坑，先出带数据的高层计划再执行。

## 2. 第一公里与最后一公里

**要点：** 她最喜欢的 Grok Bot 用法，是把「该做什么」和「把事做完并闭环」交给 bot，而不是让人在中间复制粘贴上下文。

- **第一公里：** 接上日历、CRM、Slack、邮件等 connectors，组合上下文（例如「看这个 Slack 频道里的新功能，再对照 CRM 决定该催哪些客户」），而不是微管理每一步。
- **最后一公里：** 真正跟进并闭环，例如做功能或修用户反馈的 bug；此处 Bot 可以把任务交给 Cursor 云端工程 agent（它们有自己的电脑写代码）。
- **再进一步：搭一个环。** 她日常用的例子见 [automation-engineering.md](./automation-engineering.md)。

**原话：**

> my favorite use case for Grok Bot is for the first and the last mile of getting work done.

> the first mile begins when you combine these connections, allowing you to provide context to your bot … instead of micromanage it.

来源：[2026-10-07 00:37](https://x.com/poteto/status/2107510472601985336)

## 3. 用自己的话复述目标，确认对齐

**要点：** 在开工前让 agent 用自己的话重述目标和问题，确认它理解了意图。这后来成为 pstack 的 `/in-your-own-words`。语音/转写「脑内倾倒」后，同样用这句收口。

**原话：**

> this has become one of my most used prompts recently:
> restate in your own words what you think my goals are and what the problem i'm trying to solve is

（她引用并产品化了这条自己常用的 prompt）

> extremely useful to ensure that you and your agent are aligned on the goal and that it understands your intent clearly

来源：[2026-10-14 00:37](https://x.com/poteto/status/2110047236369547621)（引用更早的用法）；指南里的语音版见 [2026-11-01 01:01](https://x.com/poteto/status/2116576229319233596)

## 4. 少而精的 bot，边用边沉淀 skill

**要点：** 不必堆很多 bot。少量高质量 bot 更好管。把重复指令写成 skill；需要时可把 skill 存进独立的私有仓库。把 bot 想象成新来的实习生：介绍你是谁、你做什么，再问它如何帮你自动化。

**原话：**

> you don’t need a lot of bots. a few good bots can be more useful and easier to manage than a large team

> tell your bots to create skills for itself as you give it instructions on how to do tasks. this lets them do them more consistently even over long conversations.

> imagine you hired an intern, how would you onboard them…

来源：[2026-11-01 01:01](https://x.com/poteto/status/2116576229319233596)

她用 **Dr Eggbot** 作为「bot 设计师」来创建其他 bot，并多次建议安装该模板、在升级时让旧 bot 迁移需要保留的内容。见 [2026-11-19 05:01](https://x.com/poteto/status/2123159763626430464)。

## 5. 上下文越多，bot 越有用；带到会上，让它自己采集上下文

**要点：** Connectors 和工具越多，bot 对工作和生活越有帮助。例子包括：看家人消息并更新重要日程；看潜在客户消息并协助预约。也可以把 bot 带进会议，让它自己采集上下文。

**原话：**

> one of the best ways to get the most out of grok bot is with our many connectors. the more context and tools your bot has, the more helpful it can be to your work and life!

来源：[2026-11-13 03:50](https://x.com/poteto/status/2120967515224609057)

> bring your bot to meetings!  
> it's a great way to let them gather their own context, making your bots smarter.

来源：[2026-11-14 03:25](https://x.com/poteto/status/2121323671587606654)

## 6. 并行多个 Project，人做「调度」而不是全看代码

**要点：** 她会同时跑很多 Cursor Project（曾说 routinely 至少 10 个，另一次说自己大概在大约 30 个项目之间「直升机式」巡视），用 `/bro`、`/ketchup` 等技能协助跟进。人的角色更像管理者：给方向，让 agent 在 pstack 和自我验证下跑。

**原话：**

> cursor projects are just too good with pstack. i now routinely have at least 10 projects running in parallel, tackling everything from perf work, to tech debt clean up, experiments

来源：[2026-09-25 06:37](https://x.com/poteto/status/2103252563999232092)

> I basically just helicopter between projects (have around 30), usually through my bots and a lot of /bro and /ketchup

来源：[2026-11-13 13:40](https://x.com/poteto/status/2121115992353091815)

> i give plenty of direction to my agents in the beginning, then i let them run with pstack and self verification

来源：[2026-10-07 04:23](https://x.com/poteto/status/2107567417316831523)

Cloud agent 场景里，她明确希望 bot 更像经理、而不是自己写光所有代码：

> since they each have their own computer, it frees up your bot to be more of a manager rather than write the code itself!

来源：[2026-10-01 03:19](https://x.com/poteto/status/2105377066942349794)

## 7. 你能想到的，才能提示出来

**要点：** 提示质量受限于你的想象与词汇。她为此在 pstack 加了 `/reframe`：你知道自己想要什么、但说不清时使用。另有一条高互动帖把「学会新词」与「你只能要你想象得到的东西」连在一起。

**原话：**

> you can only prompt what you can imagine

来源：[2026-11-24 08:50](https://x.com/poteto/status/2125029185379008573)

> learn new words. you can only ask for what you can imagine

来源：[2026-12-03 04:28](https://x.com/poteto/status/2128224903812006072)

> knowing the right word incantations to get an agent to produce a desired goal almost feels like spellcasting.

来源：[2026-10-13 13:52](https://x.com/poteto/status/2109885001584292091)

2026-12-14 的再次表述（词汇、概念、心智模型，以及 `/reframe` 与 `/sharpen`）写在 [prompts.md](./prompts.md) 1.4 末尾，这里不重抄。

## 8. 自己的公开文字仍坚持手写

**要点：** 文档、推文、甚至多数 prompt，她尽量不让 agent 代写。理由是「写作即思考」，并认为清楚表达、掌握领域词汇，会直接提高对 agent 的指挥质量。

**原话：**

> i love writing. i never let agents write for me. whether it's docs, or tweets, or shitposts, or even prompts (okay maybe that one's harder as agents manage other agents)

> there's a simple reason for that: i still strongly believe that writing is thinking.

来源：[2026-10-13 13:52](https://x.com/poteto/status/2109885001584292091)

## 9. 不先写详细 spec，保持流动迭代，尽快拿到可批评的实物

**要点：** 她偏好不预设 spec，边做边弄清自己要什么。目标是尽快到达第一个能对实物提出批评性反馈的时刻。

这是她在回复 @trq212（Thariq）。对方 [2026-12-14 03:52](https://x.com/trq212/status/2132202069406994826) 的帖主张：用 agent 做复杂新项目时先写详细 spec、让模型采访你，做覆盖核心流程的交互式 html mockup 并迭代，再把上下文给 agent 拆块实现；偏离太多就带着新信息重来；从 spec（或 prompt）一次生成仍然不好。那是 Thariq 的说法，不是她的方法。

**原话：**

> @trq212 i like not having a spec and keeping it fluid and iterative. i almost always learn more about what i want as it's being built, so getting to the first moment i can give critical feedback on something tangible is what i try to get to first

来源：[2026-12-14 06:39](https://x.com/poteto/status/2132243920314872156)

说不清目标时让 bot 采访，仍是她长文里的做法，见 [prompts.md](./prompts.md) 1.5。
