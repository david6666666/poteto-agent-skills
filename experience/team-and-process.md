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

Peter Yang 访谈的节目介绍里，引用了厨房隐喻、以及「先看 bot 工作并纠正 → 把有效做法写成 skill → 一次做对后改成 routine」的流程。该引述来自 [Peter 的发帖](https://x.com/petergyang/status/2104213287353356531)，她转发时只说一起聊了 Grok Bot 配置。本版**未观看**访谈视频，这些句子不作她已核实的逐字讲稿，仅作相关公开转述索引。见 [2026-09-28 01:24](https://x.com/poteto/status/2104260894004039831)。

## 7. 用 agent 团练做真实产品实验

她与同事在 Grok Bot Galaxy 直播里用「只用 Grok Bot、三天时间」去速通组建公司/游戏工作室，并公开过回顾视频与后续游戏更新。直播入口她给出 [x.ai/galaxy](https://x.ai/galaxy)。见 [2026-09-13 00:48](https://x.com/poteto/status/2098815981787414978)、[2026-09-15 22:59](https://x.com/poteto/status/2099875666313527436)、[2026-09-24 03:01](https://x.com/poteto/status/2102835770784694385)。这些是公开演示，不是可逐条复现的内部 playbook；视频本身本版未做内容分析。
