# 团队与流程

Grok Bot / Cursor 团队如何用 agent 大规模交付，以及她建议的团队级用法。数字与节奏均来自她的公开帖，属于当时自述，不是第三方审计。日期均为 Asia/Shanghai（UTC+8）。

## 1. 公开给出的交付规模

她多次谈到团队（不只是她个人）的吞吐：

- 某个月落地 **2,500** 个生产 PR，并为此录了一场本要在 Cursor Compile London 做的分享，后免费发在 X 上（约 38 分钟视频）。见 [2026-09-21 23:01](https://x.com/poteto/status/2102050467505430555)，视频清单见 [videos.md](../videos.md)。本版**未观看**该视频，不转述讲演内容。
- 其后又提到 Grok Bot 团队上个月合并 **11,000** 个 PR，且客户端至少每天一个稳定版。见 [2026-11-07 11:12](https://x.com/poteto/status/2118904450106654888)、[2026-11-10 01:16](https://x.com/poteto/status/2119841446308221152)。
- AI Engineer 演讲预告幻灯片：在「不把代码读完」的前提下吞吐约 **30 倍**，性能不差于上线时；2026 年 10 月约 **230** 人至少向 grok bot 提交过 1 个 PR。见 [2026-11-05 00:26](https://x.com/poteto/status/2118017093677494706)。
- 演讲标题（YouTube oEmbed，非观看结论）：*All Code Is Slop (Except Mine) — Lauren Tan, SpaceXSI*，链接 [youtu.be/O_zcc6Xl12g](https://youtu.be/O_zcc6Xl12g)，她发帖见 [2026-11-15 02:36](https://x.com/poteto/status/2121673563489140863)。本版**未观看**演讲。

**原话：**

> very excited to share how we ship crazy amounts of code (30x'd) without reading it, yet perf is as good if not better then when we launched
>
> … i think that our agent friendly architecture bets are paying off at taming the slop
>
> fun fact: ~230 people landed at least 1 PR to grok bot in october!

来源：[2026-11-05 00:26](https://x.com/poteto/status/2118017093677494706)

> the grok bot team (not just me) merged 11k PRs last month, and we release a new stable version of the client at least once a day.

来源：[2026-11-07 11:12](https://x.com/poteto/status/2118904450106654888)

她强调这些 PR 图是整个 grok bot 仓库的贡献，不只是她个人。见 [2026-11-05 02:43](https://x.com/poteto/status/2118051545468301479)。

2026-12-04 这场对谈里她补充：那 11,000 个 PR 里不到两成是新功能。同场她举例，让自己的 bot 去跟同事的 bot 谈，再带回一个 PR。见 [talk-grok-bot-1-0-deep-dive.md](./talk-grok-bot-1-0-deep-dive.md) 第 2、5 节。

2026-12-08 13:18 她在要 factory 那边 “bring receipts” 之后贴了五张图，帖子本身没有文字。那句在 [pitfalls-and-failures.md](./pitfalls-and-failures.md) 第 6 节。下面只记图上能看清的标题和数字，是她贴出的自述，本仓库没有另测。上面 2026-11-07 的 “merged 11k PRs last month” 不在这里重复。图 3 各档分段人数和图顶总数对不齐，分段数字不记。

来源：[2026-12-08 13:18](https://x.com/poteto/status/2130170003983081566)

**图 1** 标题 “grok bot team merged 11k PRs in oct”。左上 “23,370 total”。各月合并 PR：jun 809、jul 1,784、aug 4,203、sep 5,648、oct 10,926。

2026-12-11 07:37 她在另一条回复里转述了对方的 “11k PRs per day cannot being be meaningfully done in a large enough scale”。引号里的数字和 “cannot being be” 是对方的说法，不是这张图的 “grok bot team merged 11k PRs in oct”，也不是上面 2026-11-07 的 “merged 11k PRs last month”。原话在 [tools-and-stack.md](./tools-and-stack.md) 第 7 节，不在这里重抄。

**图 2** 标题 “desktop app releases a month”。左上 “41 total”。每月发布次数：aug, from the launch 为 7、sep 19、oct 15。图下方 “median time between releases”：44 hours、25 hours、28 hours。

**图 3** 标题 “everyone is more productive”，纵轴 people。柱顶人数：jun 15、jul 48、aug 95（标 “launch, aug 11”）、sep 163、oct 227。图例 “PRs each”：1,000+ PRs 为 core、100–999 为 core、10–99 为 casual、2–9 为 drive by、1 PR 为 drive by。

**图 4** 标题 “revert rate”，副标 “% of commits reverted”：jun 0.98%、jul 0.61%、aug 0.47%、sep 0.48%、oct 0.47%。

**图 5** 标题 “velocity without compromise”，may 对比 now。变好的百分比标绿，变差的标红。startup：cold launch 2,304→1,395 ms（-39%）、relaunch 1,348→829 ms（-39%）、first paint, cold 2,268→1,379 ms（-39%）。typing（图上标 “one frame”）：short chat, median 3.8→2.8 ms（-26%）、long chat, median 8.4→2.9 ms（-65%）、long chat, p90 9.7→3.4 ms（-65%）。opening（图上有 100 ms 参照线）：settings 112→92 ms（-18%）、long chat, cold 153→165 ms（+8%）、long chat, warm 138→86 ms（-38%）。switching, resizing：to a short chat 88→49 ms（-44%）、back to long chat 105→63 ms（-40%）、resize the window 3.0→6.9 ms（+130%，图上标 “one frame”）。resources：memory, idle 488→545 MiB（+12%）、idle cpu 0.40%→0.80%（+100%）、js+css at startup 2.0→7.7 MB（+285%）。底部两行是 “there is a ceiling, but electron apps can be decently fast” 和 “(i am however toying with the idea of a rust rewrite)”。PR 数量她另说不是目标，见第 6 节。

## 2. 用 bot 做 bot；团队日常 dogfood

**原话：**

> we are just getting started with Grok Bot! all of us on the team dogfood it daily, and use bot to build bot and i hope it shows.

来源：[2026-10-03 04:09](https://x.com/poteto/status/2106114332434309616)

> because we use grok bot to build grok bot

来源：[2026-10-01 04:14](https://x.com/poteto/status/2105390971425030372)

## 3. 核心包仍要人批：agentic codeowners

并非所有东西都自动合入。她说更多核心包和基础设施设置了 **agentic codeowners**，合并前仍需人类批准。

**原话：**

> more core packages and infra have agentic codeowners set on them so those still require human approval before merging

来源：[2026-11-28 02:47](https://x.com/poteto/status/2126387506036040180)

另一方面，她个人也说过「我的 agents 自己合 PR，没有人类 review」。见 [2026-09-22 09:01](https://x.com/poteto/status/2102201638824157449)。这两条应放在一起读：自动合入与「核心路径必须人批」可以同时存在，取决于仓库区域和策略。她还提到在某个游戏 side project 上「完全没用 CI，只让 agents 在合并前跑检查」。见 [2026-11-03 11:06](https://x.com/poteto/status/2117453342477852824)。这是特定项目做法，不宜直接当成所有生产系统的规范。

## 4. 多玩家 Projects 与一次从零重写

Cursor 被重写并成为 Grok Build 时，她描述了团队用法：Paul 先用 Projects 里的 agent swarm 独自做出概念验证；因为复用了 Grok Bot 的客户端框架（她称为 dune），agent 能较快完成重写；从发起到功能对齐大约 **6 周**，随后团队通过 **multiplayer Projects** 一起打磨。

**原话：**

> @paulr_co had the crazy idea to do this and quickly spun up a swarm of agents in Projects to singlehandedly build a proof of concept a few months ago.
>
> … it took roughly 6 weeks from inception to full parity, with the rest of the team jumping in via multiplayer Projects to get to parity and a high degree of polish.

来源：[2026-12-01 02:48](https://x.com/poteto/status/2127474814063645003)

2026-12-08 她又给出一组她自己的数字：在一个 multiplayer 项目里重写了整个 cursor，多项指标上快了 3-10 倍，一个聊天里 28 个人，前后 69 天。这是她帖子里的说法，本仓库没有另做测量。「3-10x」「28」「69」都按原帖，不改成别的数。她引用的 @build 公告说 Grok Build 的 agent 现在默认就是多人的；那句是 @build 写的，不是她的（[公告](https://x.com/build/status/2130018821020987417)）。

**原话：**

> multiplayer agents are one of the best features in both grok @bot and @build!

> fun fact: we rewrote all of cursor and made it 3-10x faster across multiple metrics in a single multiplayer project, with 28 people in a single chat over 69 days

> standups and planning meetings are a thing of the past!

来源：[2026-12-08 04:18](https://x.com/poteto/status/2130034239722971458)

同一串里有人问 grok bot 这边的多人是否已经可用（[问帖](https://x.com/ryanflorence/status/2130035243172376757)，不是她的原文）。她说还在探索 grok bot 里直接做多人会长什么样；可以走 Slack，并且记忆应该会让它更聪明：

> not yet, we are still exploring what multiplayer directly in grok bot would look like. but yeah you can go through slack, and it should have memories that make it smarter.

来源：[2026-12-08 04:25](https://x.com/poteto/status/2130036092456018224)

## 5. 把高质量 bot 共享给同事

团队计划下，把 bot 放到 Slack，复用团队已维护的高质量 bot 与工作流。见 [2026-11-01 01:18](https://x.com/poteto/status/2116580481236115933)、[2026-09-29 04:07](https://x.com/poteto/status/2104664283808428165)。验证类 skill 也可以在向同一代码库贡献的人之间共享。见 [2026-10-03 02:08](https://x.com/poteto/status/2106084005682790549)。

项目组织上，她倾向「一个真实项目对应一个 Project」，例如 grok bot 的性能改进、React 升级各用独立 Project。见 [2026-09-12 14:25](https://x.com/poteto/status/2098659341054398514)。

2026-12-08 她把团队 bot 再说成分享专长的办法：她自己会用别人做好的 bot，从数据 bot 到领域专家搭的 GTM bot，让自己的 bot 拿到高质量上下文。数字见上一节，不在这里重复。

> team bots in grok @bot are also an incredible way of sharing your expertise with your whole team.

来源：同上，[2026-12-08 04:18](https://x.com/poteto/status/2130034239722971458)

## 6. 管理 agents 的隐喻：经理，而不是「软件工厂」

她推荐用《High Output Management》思考如何管理 agents。见 [2026-12-01 06:09](https://x.com/poteto/status/2127525487660683349)。

有人把大规模 agent 生产叫做 factory，她更愿意称为「按触发或日程跑的自动化」，并提醒不要把「再堆一批 agent」当成解决方案。见 [2026-11-07 11:26](https://x.com/poteto/status/2118907880082690474)。2026-12-06 她又收成两句（集中式软件工厂是计划经济，押注个人卓越），原话见 [pitfalls-and-failures.md](./pitfalls-and-failures.md) 第 6 节，该帖引用的仍是已收录的 AIE 预告 [2026-11-15 02:36](https://x.com/poteto/status/2121673563489140863)。

2026-12-07 她把这场争论说完整：投资代码库、静态分析和验证，让代码和工作流自己治理自己；把工程师当成成本中心正是问题所在；她宁可要一小支 cracked 工程师，也不要一大群人被要求去用管理层定下的集中式流程。长帖、她对 centralized 的界定（核心基础设施由工程师定义，CTO/VPE 规定工作怎么做），以及「这个词该淘汰」「fire the CTO」「这些公司五年内可能不在了」，都在 [pitfalls-and-failures.md](./pitfalls-and-failures.md) 第 6 节，此处不把长帖再抄一遍。

管理上她反对给工程师设 token 预算，并要让他们自己试验、把自己的手艺升级。这条回复同时引用了 Geoffrey Huntley 2026-10-09 的帖（[原帖](https://x.com/GeoffreyHuntley/status/2108484955437416543)，正文不是她的）：

> let your engineers experiment with AI and upgrade their craft, don't impose token budgets on them

来源：[2026-12-07 03:39](https://x.com/poteto/status/2129662071524725004)

对方问大型非 cracked 团队的 CTO 会怎么选时，她只回了 [ghuntley.com/replaced/](https://ghuntley.com/replaced/)。页面标题是 “if your team is too busy doing their 'normal job' to experiment with AI, you're preparing them to be replaced”。Huntley 2026-10-09 的帖子也指向这篇文章。本仓库不转载文章正文，也不把文中的主张写成她的原话。来源：[2026-12-07 03:47](https://x.com/poteto/status/2129663962300260834)

2026-12-06 09:24，有人问：如果每个开发者都让 agent 去盯服务器日志和客户工单，怎么避免多人同时做同一件事（[对方原帖](https://x.com/un_montagnard/status/2129385612667236592)，2026-12-06 09:21）。她的回答是沿用过去的办法，靠沟通：

> the same way we did in the past, by communicating

来源：[2026-12-06 09:24](https://x.com/poteto/status/2129386573150171546)

2026-12-08 11:03 她就 Zohar 的提问写了一则长回复，并说因此才对那条推给了严厉的回答。上面 12-07 的 “don't impose token budgets” 不在这里重抄。原帖在 “Zohar's premise in” 后面嵌了一个链接，本次没有另记它指向哪里，引语里保留 [link]。$100 一个月的预算、买来的工厂，以及文化变化，见 [pitfalls-and-failures.md](./pitfalls-and-failures.md) 第 6 节。

**原话：**

> i actually entirely reject the premise of Zohar's premise in [link], hence my harsh answer to that tweet.
>
> if the entire engineering team is truly full of people who can't code, then what i said is true: leadership has messed up big time by hiring the wrong folks, and so who else is more accountable than the CTO who built the team?
>
> the reality is that there is talent everywhere even if they're not FAANG or engineers working in labs. the CTO just doesn't recognize it, and has even enabled them to stay mid.
>
> engineers working in companies like that are hamstrung in the agentic era because they're not given any autonomy to experiment with AI and only allowed to have small token budgets. they are not cracked (yet) because they haven't had the resources to explore the frontiers of what agents can do. solid engineers like that should find a new job where they actually have a big or unlimited token budget, or they risk getting left behind. only you are responsible for your own career after all, the company owes you nothing. but it can certainly hold you back
>
> if i was an engineer in this situation, i would definitely start investing in Ultra plans with the various labs and start learning how to use agents effectively, and then find a new job. $200 a month is a small investment to stay relevant

来源：[2026-12-08 11:03](https://x.com/poteto/status/2130136029373804932)

11:23 她在同一串里补了一句 “also very relevant”，引用的是她自己 2026-12-03 的帖，讲旧公司拆掉 pre-agent 官僚、对比 agent-native 公司。那条旧帖的正文这次不重抄。来源：[2026-12-08 11:23](https://x.com/poteto/status/2130141129429692770)，被引用帖 [2026-12-03](https://x.com/poteto/status/2128197700608790626)。

11:29 她又回：

> exactly! the other big flaw in Zohar's question is that it assumes engineers never get better or learn new things, which is completely silly

来源：[2026-12-08 11:29](https://x.com/poteto/status/2130142774087291366)

2026-12-08 14:10 她回复 @charbs_io。对方问为什么 PR 数重要（[对方原帖](https://x.com/charbs_io/status/2130177056092877004)，不是她的原文）。她说多发 PR 不是目标，但是曲线两端有用的信号。第 1 节的按月数字是这个背景，不是目标本身。

**原话：**

> it's not a goal of ours to ship a lot of PRs of course. but it's still a useful signal to look at at the tail ends of the curve.
>
> think about it: we have models that can solve Navier Stokes and the Riemann Hypothesis now. but if someone is still shipping the same amount of stuff as they were before agents, wouldn't you be suspicious? where is all their time going?
>
> on the reverse side, if you have an engineer on your team who is shipping high quality work at a pace no one else is, that's an interesting outlier and you would want to know how exactly they can move so much faster than everyone else without compromising on quality
>
> # of PRs is not a goal, but it's another background metric that tells a story and gets you asking questions.

来源：[2026-12-08 14:10](https://x.com/poteto/status/2130183219127460228)

14:18 她补充。“about” 和 “in” 之间的两个空格按原帖保留：

> yeah and to be clear we don't even track this, i just had my bot do a count of commits manually for my talk lol. i do think managers should look at it every now and then though, just as a signal to ask about  in 1:1s

来源：[2026-12-08 14:18](https://x.com/poteto/status/2130185233714573445)

Peter Yang 访谈的节目介绍里，引用了厨房隐喻、以及「先看 bot 工作并纠正 → 把有效做法写成 skill → 一次做对后改成 routine」的流程。该引述来自 [Peter 的发帖](https://x.com/petergyang/status/2104213287353356531)，她转发时只说一起聊了 Grok Bot 配置。本版**未观看**访谈视频，这些句子不作她已核实的逐字讲稿，仅作相关公开转述索引。见 [2026-09-28 01:24](https://x.com/poteto/status/2104260894004039831)。

## 7. 用 agent 团练做真实产品实验

她与同事在 Grok Bot Galaxy 直播里用「只用 Grok Bot、三天时间」去速通组建公司/游戏工作室，并公开过回顾视频与后续游戏更新。直播入口她给出 [x.ai/galaxy](https://x.ai/galaxy)。见 [2026-09-13 00:48](https://x.com/poteto/status/2098815981787414978)、[2026-09-15 22:59](https://x.com/poteto/status/2099875666313527436)、[2026-09-24 03:01](https://x.com/poteto/status/2102835770784694385)。这些是公开演示，不是可逐条复现的内部 playbook；视频本身本版未做内容分析。

## 8. 软件工程师往上走：框架作者 → 库维护者 → 语言设计者

2026-12-10 07:45 她发了一张分层图（图片，不是视频），用来框软件工程师这份工作正在怎么变。图本身不纳入仓库。图上文字按图逐字：

- 自上而下五个盒子：language designer、library maintainer、framework author、（虚线框）product engineer / consumer with taste。相邻盒子之间向上的箭头标 “uses stuff from”。
- 右侧指向上面三个盒子：“software engineers need to move up here to have more leverage/impact”
- 右侧指向下面虚线框：“anyone can build, so these are merging”

她把造一门新语言说成同一张图的原因。12-08 05:59 已经把「语言是 agent harness」收进 [evals-and-quality.md](./evals-and-quality.md) 第 12 节，这里不重抄那条。

**原话：**

> i'm working on a new way to frame how the job of the software engineer is changing/evolving. does this resonate?
>
> it's also why i'm creating a new programming language: the language you choose is a form of agent harness

来源：[2026-12-10 07:45](https://x.com/poteto/status/2130810986537885779)

07:57 她回复 @matvelloso。对方问为什么工程师要深入语言设计、是不是 overkill（[对方原帖](https://x.com/matvelloso/status/2130811943032390046)，不是她的）。她说这张图的一部分想法，来自她怎么看 AI 时代最有条件爆发的公司：像 Roblox 这样的平台，自己做框架（Roblox Studio）、库（SDK）和语言（Luau），现在被 AI 赋能的用户可以来做游戏。同样，在团队里做内部服务框架的工程师，对其他工程师做出来的东西的质量影响特别大；设计师、PM、GTM 也可能在不操心技术细节的情况下就在搭应用和产品。她认为编程语言杠杆最大，某种意义上是纵向整合的，因为语言对 agent 能做什么的约束，大于 “a library of framework author” 所能做的。这半句按原帖保留。她还相信，需要发明给 agent 写、给人不用读就能懂的语言。

**原话：**

> well some of this thinking was inspired by how i think about companies that are most poised for breakout success in the AI era: platforms like Roblox, where they build the framework (Roblox Studio), libraries (SDK), and language (Luau) and where users who are now empowered by AI can build games
>
> in the same sense, the engineer working on an in-house framework for building services in their team has outsized impact on the quality of stuff being built by other engineers and even designers/PMs/GTM who might be spinning up apps and products without needing to worry about the technical details
>
> programming languages i think have the most leverage and are vertically integrated in a sense as the language constrains what agents can do to a greater degree than a library of framework author can. and that i also believe that languages designed for agents to write and humans to understand without reading will need to be invented

来源：[2026-12-10 07:57](https://x.com/poteto/status/2130814202428194898)

「不用读就能懂」这句，08:23 她回复 @topclanker 时没有展开。那条只记在 [evals-and-quality.md](./evals-and-quality.md) 第 12 节。

08:05 她在同一串接着说，用 Lean 的维护者作例子：

> also like think about how much value to the world the maintainers of Lean have brought to mathematicians who might not know how to code

来源：[2026-12-10 08:05](https://x.com/poteto/status/2130816063491186772)

08:13 她再回复 @matvelloso。对方问这是否只适用于 DSL，还是连成熟的通用语言也要重做（[对方原帖](https://x.com/matvelloso/status/2130816434544812246)，不是她的）。她赌 DSL 会消失，因为已经有了终极 DSL：English。通用语言和框架（例如 @trueadm 的 Octane）仍有很大创新空间，而且都是给 agent 写的。

**原话：**

> my bet is that DSLs go extinct because we already have the ultimate DSL: English
>
> I do think there is still much more room to innovate in general purpose languages as well as frameworks (eg Octane from @trueadm), all designed for agents to write

来源：[2026-12-10 08:13](https://x.com/poteto/status/2130818087310311526)

08:23 她在分层图那条下面回复：

> turns out computer science is not dead after all

来源：[2026-12-10 08:23](https://x.com/poteto/status/2130820658011517434)

同日 01:44 她写，最有意思的软件和游戏，会由一辈子没写过代码、但已经积累了很多 taste 的人做出来。这句和分层图底部的 consumer with taste，以及 “anyone can build, so these are merging”，是同一方向。后半句 “delusional goals work” 见 [prompts.md](./prompts.md) 5.1。附带的视频不是她的口播，未观看、未转写，见 [videos.md](../videos.md)。弯引号按原帖：

> some of the most interesting software and games are gonna be built by people who’ve never coded in their lives but have built up a lot of taste

来源：[2026-12-10 01:44](https://x.com/poteto/status/2130720250438230217)

2026-12-10 09:23 她回复 @duyng_dev。对方问 CS 学生现在有什么建议，问句不是她的。她只写：

> @duyng_dev take courses on programming languages and compilers

来源：[2026-12-10 09:23](https://x.com/poteto/status/2130835870576202005)

2026-12-11 她在分层图下面继续回复。图右侧的标签是 “move up here”。下面几条里她写的是 “moving lower into the stack”，12:08 那条写的是 “moving down the stack”。两种说法都是往框架、库、语言那一层。用词按各帖原样保留，不把其中一种改写成另一种。

02:22 她回复 @johncrickett 的长帖。长帖不是她的。“saying,” 后面的两个空格按原帖保留。本节 08:05 已有一句更短的 Lean 维护者说法；下面这句是另一条帖，用词不同，不并成一句。

**原话：**

> that’s not incompatible with what I’m saying,  which is that swes might prefer moving lower into the stack.
>
> the reason they might not want to go in the reverse direction, going into domains they’re not experts in, is that a consumer with taste there (like a doctor for example) will be able to build something much more likely to succeed given their depth in the domain which you can’t simply get without years of experience. and also, that would make them not swes anymore but product managers which not every engineer wants.
>
> you’ll have more leverage of your engineering abilities going lower in the stack and empowering others to build with high quality and confidence. that doctor will build on top.
>
> just think about how much impact the creators and maintainers of Lean have on the world, by empowering mathematicians who might not know how to code.

来源：[2026-12-11 02:22](https://x.com/poteto/status/2131092185181462807)

02:26 同串补充，并点了 @waterenjoyer42。对方的话不是她的：

> @johncrickett @waterenjoyer42 how is what i said incompatible with distributed systems? it’s shortsighted to not see from my quick diagram that what im saying is engineers might prefer moving lower into the stack, obviously not every engineer will become a language designer

来源：[2026-12-11 02:26](https://x.com/poteto/status/2131093315357663600)

02:58 她说这张图要重画，当时只是两分钟的草图：

> @the_dismal_tide @johncrickett yeah I need to redraw it, it was a quick 2 min scribble

来源：[2026-12-11 02:58](https://x.com/poteto/status/2131101157288513668)

03:16 她引用自己 12-10 的 Roblox / Luau 长帖（已在本节，不重抄），并补上 Unreal Engine。她把这说成自己的预测，并说自己当然可能错：

> @johncrickett yes it’s just my prediction, I could certainly be wrong. I do think Roblox and Unreal Engine are interesting examples however, where the consumer with taste is rapidly becoming a product engineer because the platform enables them to

来源：[2026-12-11 03:16](https://x.com/poteto/status/2131105826056409097)

07:27 她回复 @The_Leitmotiv。对方的看法不是她的：

> @The_Leitmotiv i can see that pov! do you think mathematics would've advanced as much if languages like Lean didn't exist?

来源：[2026-12-11 07:27](https://x.com/poteto/status/2131168945348767916)

11:04 她在分层图那条下面引用了 @UberEng 介绍 Uber 内部平台 Vibe 的帖（[原帖](https://x.com/UberEng/status/2131092922678608292)，不是她的）。她只写：

> one real world example

来源：[2026-12-11 11:04](https://x.com/poteto/status/2131223616629191101)

11:05 她回复 @johncrickett，同样引用该帖：

> @johncrickett here’s another example

来源：[2026-12-11 11:05](https://x.com/poteto/status/2131223922339373227)

Uber 帖自己的说法（不是她的）：“Uber built Vibe as an internal forward-deployed engineer…” “30k+ apps built. 25k+ users.” 这些数字不是她的结论。

12:08 她回复「以后还需要库/框架吗」。问句不是她的。她再次引用 Uber Vibe。这一条写的是 “moving down the stack”：

**原话：**

> yeah i think so, but i think teams may want to keep them internal.
>
> for example i created/maintain our virtualization library and the client framework that powers grok bot and grok build. and as another example, the Uber team builds their own internal vibecoding platform, which similarly is an example of engineers moving down the stack to operating a platform instead of building products themselves (designers/PMs/anyone else can now do that)

来源：[2026-12-11 12:08](https://x.com/poteto/status/2131239705173799002)

2026-12-13 02:13 她回复 @clipsbyaditi，并引用自己 2026-10-10 07:15 的旧帖。对方那条是访谈剪辑，讲 xQc 直播做 Roblox 游戏、产品工程向所有人开放。剪辑文字不是她写的（[剪辑](https://x.com/clipsbyaditi/status/2131773572720857308)，剪自已收录的与 Matt Palmer 的对谈，不是新内容）。10-10 那条仓库此前未收。第一段是 “i'm a bit torn”：她觉得软件工程原则和模式仍然重要，同时又在想，会不会有一天不必再显式知道 agent 在做什么，靠自己的直觉补上缺口。她把这叫做 “skill compression”。12-10 01:44 “never coded in their lives but have built up a lot of taste” 和分层图底部 consumer with taste 是同一方向，原句见本节前面，不重抄。

**原话：**

> on a related note, there's been some chatter recently about software engineering skills (eg the ruby/rust/elixir drama). i'm a bit torn because while i do feel like they're software engineering principles and patterns are still important, at the same time i wonder if there will come a point in time when they just won't matter anymore. not that they're no longer useful, but that your own intuition can fill in the gaps as you use agents in an intuitive sense rather than knowing explicitly what they're doing
>
> if that doesn't make sense, the analogy i have is the first iphone. 20 years ago you had to be a professional with expensive equipment, now just with a phone and some creativity you can film content that's compelling to a new audience. i don't know if there's a term for this but i want to call it "skill compression". where what used to be gatekept and prohibitive to experts becomes accessible to a new audience of creators with a whole new meta. the details have sort of faded away and now the craft is not in knowing the equipment and how to use it, but how you use it creatively
>
> we're going to see a whole new generation of builders who've never seen or written a line of code build incredible things

来源：[2026-10-10 07:15](https://x.com/poteto/status/2108697834581340358)

2026-12-13 02:13 的回复：

> @clipsbyaditi exactly. i think ugc platforms are gonna be huge, and my prediction from a few months ago looks like it was directionally right

来源：[2026-12-13 02:13](https://x.com/poteto/status/2131814703123095655)

02:14 她另发一条主帖，同样引用 10-10 那条：

> we are seeing this happen in real time

来源：[2026-12-13 02:14](https://x.com/poteto/status/2131814953074192871)

02:29 她回复 @rae1101x。对方说在 Uber 试验她的理念。对方的话不是她的。本节 12-11 已记 Uber Vibe 帖里的 “30k+ apps built. 25k+ users.”，那些数字不是她的。撇号按原帖：

> @rae1101x what else are u seeing? Uber’s Vibe platform looks cool and directionally right imo

来源：[2026-12-13 02:29](https://x.com/poteto/status/2131818672524329410)

03:56 她回复一条提问：怎样区分软件工程技能和直觉。提问不是她的。她引用 12-10 的分层图（本节开头，不重抄）。1,000 concurrent players 是她举的消费者说法，不是指标。弯引号按原帖：

> i think a consumer with taste and high standards will be able to say things like “make it really fast”, “this shit keeps breaking”, “needs to support 1,000 concurrent players” and models will just figure it for you
>
> a lot to be done lower in the stack though. product taste will compress for consumers. engineering taste will move into frameworks, libraries, databases, compilers, runtimes, languages, etc. the work we should now be doing will unlock high quality for everyone

来源：[2026-12-13 03:56](https://x.com/poteto/status/2131840674303738211)

2026-12-16 04:05 她在本节开头那条分层图主帖（2026-12-10 07:45）下回复，并引用了 @SeanPinnock 的 Talos Engine 发布帖。她只写了：

> frameworks

来源：[2026-12-16 04:05](https://x.com/poteto/status/2132930086185877951)

所引的帖是 @SeanPinnock 2026-12-16 01:19 写的（[原帖](https://x.com/SeanPinnock/status/2132888284900606079)），不是她的。帖子介绍一个用 Rust 写、面向 agent 做游戏的引擎。其中的速度、token 比例等数字不是她的结论，这里不转录。

同一节 12-10 08:13 她写过，通用语言和框架仍有很大创新空间，例子是 @trueadm 的 Octane，“all designed for agents to write”。原句在本节前面，不重抄。她这次只写了 “frameworks”，没有展开。这次引用与那句话并列放在这里；她没有说明引用 Talos 就是在举例说明那句话。

2026-12-18 02:57 她回复 @rauchg。对方关于 PR、changelog 和事故的观察是他的，不是她的。她写：

> good software engineering + agents is the dream! we can finally have our cake and eat it too, quality at scale

来源：[2026-12-18 02:57](https://x.com/poteto/status/2133637824083898672)

03:52 她另发一条：

> rewrites and refactors are good actually

来源：[2026-12-18 03:52](https://x.com/poteto/status/2133651519618895892)

2026-12-19 06:35 她回复 @matvelloso。对方写 “I suppose @poteto was right about the opportunity for new languages”，并引用 @deedydas 谈 Anthropic 的 Rattle（[对方原帖](https://x.com/matvelloso/status/2133990470258982999)，不是她的）。Deedy 的性能或验证主张不是她的，这里不转录。她同意新语言和研究还有爆发的空间，并说这会有助于更有把握、更安全地构建软件。她说 Rattle 看起来很酷。她写自己希望很快分享一件更令人兴奋的事，但没有说那是什么。弯引号按原帖：

> yes! and I think I have something hopefully even more exciting to share soon🤞but in general I think there’s a lot of room for an explosion of new languages and research, it will be a great thing for building software safely with more confidence - Rattle looks very cool

来源：[2026-12-19 06:35](https://x.com/poteto/status/2134054998640414777)

2026-12-20 06:11 她回复 @petergyang。对方问的是：“Do you think AI will rewrite all software in a language humans will no longer understand? And does that matter?”（[问帖](https://x.com/petergyang/status/2134407670098780179)，问句是他的）。她把下面这句写成自己的愿景：agent 会写全部代码，人不必读其中大部分，但仍能深入理解；并且会是安全、快、正确的。

> the vision i have is that agents will write all the code, humans will not need to read most of it, but yet understand it deeply. and it will be secure, fast, and correct

来源：[2026-12-20 06:11](https://x.com/poteto/status/2134411245658964424)

已有笔记里，@topclanker 说过不需要被读就能理解的语言是矛盾的，她当时没有展开。见 [evals-and-quality.md](./evals-and-quality.md) 第 12 节。12-20 这条回复没有提到那次交换。

2026-12-24 10:31 她发主帖，谈很资深的工程师里一种常见看法。她写，这些人花了一辈子学着像工匠那样写代码，身份失落很重，而且这可以理解。

> this is quite a common take from very senior engineers. they've spent a lifetime learning how to code like craftsmen, and there is a major sense of identity loss (understandable)

她接着写 “but someone else said it best”，并引出下面这句。这句是她标明来自别人的话：

> a bunch of idiots with tractors will outperform one expert with a scythe

她引用的那条帖见 [这条链接](https://x.com/poteto/status/2135641799796384028)。那条帖的主张是：用 AI 生成代码就会失去控制、变得无用。那些主张不是她的话，这里不写成她的观点。

她自己接着写，今年一直在对付的漏洞，都来自专家写的人类代码：

> all the vulnerabilities we've been fighting this year have come from expert human code.

她认为更好的看法，是把这件事当成机会，最大限度地用 agent 做好事：把世界上的软件重写成质量高得多的软件。这需要新语言、对软件测试和验证多得多的关注，以及大量 agent 来帮忙。

> it's better to see this as an opportunity to use agents in a maximal way for good: rewriting all of the world's software to be of a much higher quality.

> this will require new languages, much more focus on software testing and verification, and lots of agents to help us

新语言的已有讨论见本节前面，以及 [evals-and-quality.md](./evals-and-quality.md) 第 12 节，不重抄。测试与验证的已有笔记见 [evals-and-quality.md](./evals-and-quality.md)，不在这里重讲。

同一串里，10:35 回复 @leogorder 的 “but the tractors are built with alien tech” 是玩笑，不成做法。

来源：[2026-12-24 10:31](https://x.com/poteto/status/2135926240011817284)

没有新开 skill。
