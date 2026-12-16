# 工具与技术栈

她公开使用并反复推荐的组合，以及 pstack 里有足够出处的 skill。日期均为 Asia/Shanghai（UTC+8）。产品功能会随版本变化，以下以她当时的公开表述为准。

## 1. 核心组合：Grok Bot + Cursor 云端 agent + pstack

**要点：** 她多次把生产力提升归到这三者一起用。Grok Bot 负责更广的工作与生活自动化、调度与「第一/最后一公里」；Cursor（含 cloud agents / Projects）偏工程执行；pstack 是她开源的 skill / 原则包，按她的说法为他们的 harness（Cursor 与 Grok Bot）设计。

**原话：**

> Grok Bot, cursor cloud agents, and pstack have 1000x-ed my productivity

来源：[2026-10-05 01:45](https://x.com/poteto/status/2106802802567848324)

> i use cursor for coding (grok bot can kick off cloud agents), and grok bot for everything else

来源：[2026-09-25 07:55](https://x.com/poteto/status/2103272103042773502)

> obviously i think it will work best in cursor and grok bot since pstack was designed for our harness

来源：[2026-09-13 00:54](https://x.com/poteto/status/2098817639892353395)

公开入口（她帖子里给出的链接）：

- pstack 仓库：[github.com/cursor/plugins/tree/main/pstack](https://github.com/cursor/plugins/tree/main/pstack)（见 [2026-11-09 04:02](https://x.com/poteto/status/2119521036660314339)）
- 原则的更早来源（加入 Cursor 前的 side project）：[github.com/poteto/noodle/tree/main/brain/principles](https://github.com/poteto/noodle/tree/main/brain/principles)（见 [2026-09-12 13:44](https://x.com/poteto/status/2098648935619551698)）
- Grok Bot 插件示例：`https://x.ai/bot/plugin/9717366`（pstack 更新帖，如 [2026-11-21 01:03](https://x.com/poteto/status/2123824683862855898)）

在 Grok Bot / Cursor 里通过官方路径安装的 pstack，她说会自动更新。见 [2026-10-14 00:39](https://x.com/poteto/status/2110047891201114165)。模型路由可用 `/setup-pstack` 再配置。见 [2026-11-21 01:03](https://x.com/poteto/status/2123824683862855898)。

2026-12-08 她说 grok build 不只能用 grok 模型。对企业和团队她认为是好选择；对个人方案，她说也许不如以前。帖子没有给模型名单或价格：

> you can use any model in grok @build btw, not just grok models. it's a great choice for enterprises and teams, maybe not as good as it used to be for individual plans

来源：[2026-12-08 06:59](https://x.com/poteto/status/2130074724189303104)（回复 @MrKingLollipop；对方的判断不是她的）

有人用流水线做比喻，追问工厂还缺什么（[问帖](https://x.com/tomus_sherman/status/2130084399819673724)，比喻是对方的）。她指向 grok bot 和 grok build 的 projects，并说这是模型中立的，grok build 里可以用最好的那些模型：

> grok @bot and grok @build projects solve this for you natively in a model neutral way (you can use all the best models in grok build)

链接是她帖子里的 [cursor.com/blog/projects](https://cursor.com/blog/projects)。来源：[2026-12-08 08:17](https://x.com/poteto/status/2130094254751965591)

## 2. pstack 的设计意图：通用、第一性原理，而不是过窄的专项脚本

**要点：** 她希望 skill 不要过专、能覆盖各类工程任务，并教会 agent「像她一样从第一性原理思考」。内部先有一个 `/lauren-mode`，按任务类型路由到各 skill，开源后叫 `/poteto-mode`。

**原话：**

> i wanted to have skills that were not overly specific but durable across any engineering task, something that could teach an agent how to think like me from first principles

> pstack came together pretty organically. it was just a collection of skills and these principles, and then i got tired of calling all the skills so i made a /lauren-mode internally which just routes to all my skills based on the type of task im doing. then i open sourced it as /poteto-mode

来源：[2026-09-12 13:44](https://x.com/poteto/status/2098648935619551698)

关于 skill 是否仍有价值：她承认自己有偏见，但认为至少它们是「保存下来的、能抓住某个工作流的 prompt」。见 [2026-10-13 15:42](https://x.com/poteto/status/2109912648116826250)。

随着模型变强，她在做 **pruning**：skill 写得更短。见 [2026-11-21 01:03](https://x.com/poteto/status/2123824683862855898)（「lots of pruning, skills are now much shorter」）。她也曾表示，随着模型更聪明，多数 pstack skill 可能压缩成简短原则或工作流。

2026-12-07 她在回复里把同一方向说成：pstack 是一个正在消失的插件，会一直缩到一个不剩；可以看成临时补丁，直到模型自己就会做这些事。引语按她写下的拼写保留，包括 “on their on”。这和 [talk-grok-bot-1-0-deep-dive.md](./talk-grok-bot-1-0-deep-dive.md) 第 3 节里「也许一两年后变成正在消失的插件」是同一判断的帖子版。确定性护栏比堆 skill 更省 token，见 [evals-and-quality.md](./evals-and-quality.md) 第 10 节。

**原话：**

> i have said that pstack is a disappearing plugin
>
> it will shrink more and more until there are none left
>
> you can think of it as a temporary patch until the models naturally do these things on their on

来源：[2026-12-07 01:04](https://x.com/poteto/status/2129623012693725272)

入门技能 `/poteto-help`：不清楚 pstack 能帮什么时先跑它。见 [2026-10-06 01:17](https://x.com/poteto/status/2107158163145576902)。

## 3. 本版能从原帖核对到的 pstack skill / 模式

下列名称均出现在她本人帖子中，此处只记录她怎么描述，不臆造未出现的行为。

| 名称 | 她怎么说 | 出处 |
| --- | --- | --- |
| `/poteto-mode` | 按任务类型路由到她的 skill；开源自内部 `/lauren-mode` | [2026-09-12](https://x.com/poteto/status/2098648935619551698) |
| `/setup-pstack` | 安装/配置，含模型选择与预算等 | [2026-09-26](https://x.com/poteto/status/2103602533428326661)、[2026-10-08](https://x.com/poteto/status/2107949669695582437) |
| `/poteto-help` | 介绍 pstack 能如何帮你 | [2026-10-06](https://x.com/poteto/status/2107158163145576902) |
| `/correct` | 反复同类纠正 → 用架构、类型、检查固化 | [2026-10-04](https://x.com/poteto/status/2106542593656111276) |
| `/architect` | 含「如何设计 agent 友好架构」的说明 | 同上 |
| `/benchmark-checklist` | 基于 Brendan Gregg 的 benchmarking checklist | 同上 |
| `/recall` | 从过往对话里找上下文 | 同上 |
| `/in-your-own-words` | 让 agent 用自己的话复述目标与问题 | [2026-10-14](https://x.com/poteto/status/2110047236369547621) |
| `/no-comments` | 清理无用注释，保留真正该留的（如浏览器 quirk） | [2026-10-14](https://x.com/poteto/status/2110149626133438732) |
| `/reframe` | 知道要什么但表达困难时，改善提示 | [2026-11-24](https://x.com/poteto/status/2125029185379008573) |
| `/statechart` | 把代码里隐含的状态机画清楚，便于在更高层审查意图 | [2026-11-06](https://x.com/poteto/status/2118416074601545968) |
| `/create-formal-verification-skill` | 按子系统为状态机建模 | [2026-11-09](https://x.com/poteto/status/2119521036660314339) |
| 经验验证 skill（她说本应叫 `/create-verification-skill`） | 教 agent 如何运行和调试你的系统，与 formal 版不同 | [2026-11-06](https://x.com/poteto/status/2118425409276801121) |
| `/interrogate` | 偏对抗式审查；她认为大多浪费 token，已减少使用，并考虑去掉 | [2026-11-03](https://x.com/poteto/status/2117437607940681849) |
| `/swarm`、`/ketchup`、`/bro` | 出现在她的工作流描述中（巡视项目、清注释的 swarm 等），公开帖未展开全部实现细节 | [2026-11-13](https://x.com/poteto/status/2121115992353091815)、[2026-10-14](https://x.com/poteto/status/2110149626133438732) |

她提到自己游戏里「每个子系统都有自己的 formal verification skill」，agent 会负责保持其更新。见 [2026-11-06 03:05](https://x.com/poteto/status/2118419507685544058)。

## 4. 团队 bot、Slack 与凭证

Grok Bot 的 multiplayer：可做团队 bot，带上 plugins、skills、credentials，一键加到 Slack，便于共享工作流。见 [2026-09-29 04:07](https://x.com/poteto/status/2104664283808428165)。

指南里还提到：给 bot 工具与 vault 访问权限；也可以让 bot 自建邮箱、自行注册账号以便隔离。见 [2026-11-01 01:01](https://x.com/poteto/status/2116576229319233596)。（操作凭证时需自行遵守安全规范；本仓库不记录任何密钥。）

2026-12-04 她转发的深访里又说到：先把大量 connectors 接上，再在 Slack 里和同事一起跟同一只 bot 说话；每只 bot 有自己的虚拟机，而不只活在使用者的电脑里。见 [talk-grok-bot-1-0-deep-dive.md](./talk-grok-bot-1-0-deep-dive.md) 第 1、5 节。

2026-12-08 有人希望 grok bot 能读到自己放在别处的计划文档。她的回复只有一句问话，没有描述 Pages 的功能：

> why not use Pages in grok bot?

来源：[2026-12-08 07:00](https://x.com/poteto/status/2130074928355434618)

同日她转发了 @bot 关于 Pages 的短片。片子里「评论就能改、能拉实时数据」是 @bot 的公告，不是她写的。未观看，见 [videos.md](../videos.md)。

## 5. 压缩（compaction）与上下文腐烂

有人问 pstack / 长会话如何处理 context bloat，她的公开回答是：Cursor / Grok Bot 的 compaction「非常好」，不必担心 context rot。见 [2026-09-12 13:45](https://x.com/poteto/status/2098649173478527037)。这是她的使用感受，不是对所有产品、所有会话长度的保证。

## 6. 用 bot 生成视频等多媒体，只是工作流的一种演示

她曾让 Grok Bot 根据自己「完全外行、笨拙的描述」制作 [tibo.dog](https://tibo.dog) 配乐介绍视频，并公开成片。这更多是「bot 能完成复杂制作流程」的例子，不是工程验证方法论本身。见 [videos.md](../videos.md) 与 [2026-11-08 14:18](https://x.com/poteto/status/2119313621188849806)。本版**没有观看**该视频，不转述画面内容。

## 7. samwise：定期给代码库除草，把拔掉的杂草写成规则

**要点：** 2026-12-06 她公布新的 Grok Bot **samwise**。可复用的做法是：立一套定期例行，让代码库对 agent 更确定、可验证、更省 token；注意到的杂草拔掉之后写成规则，以免再长；底层用 pstack。公开页标题是 “samwise by Lauren”。这和「代码库即记忆」是同一原则，不另写 skill，见 [codebase-as-memory.md](../skills/codebase-as-memory.md)。

**原话（帖子）：**

> it's a good day to do some gardening of your code! introducing my new @bot samwise
>
> he'll set you up with a regular routine to make your codebase more deterministic, verifiable, and token efficient for agents, and uses pstack under the hood

来源：[2026-12-06 03:51](https://x.com/poteto/status/2129302748898484386)（帖子链到下面的公开页）

**公开页描述（不是推文正文；推文卡片更短，以下引自公开页）：**

> A codebase gardener. It notices weeds in incoming PRs, or in a codebase you ask it to run on, and turns every weed it pulls into a rule so it can't grow back.

来源：[x.ai/bot/XVhPCRTLUKviN4Lr4-AlP](https://x.ai/bot/XVhPCRTLUKviN4Lr4-AlP)

跟帖只点明这是个名字玩笑（Samwise 在《指环王》里是园丁），没有再展开：

> lol thank u for noticing (also samwise is a gardener!!)

来源：[2026-12-06 03:59](https://x.com/poteto/status/2129304633516724588)

同日 @donlinuxdev 发了一则使用报告。数字是该用户的自述，不是她给出的指标；她只回了一句认可。

**第三方原话：**

> samwise trimmed my tests from 1300 to just 500, trimmed a lot of repeated tests and tests against the framework or tools!!

来源：[@donlinuxdev](https://x.com/donlinuxdev/status/2129334438332870880)

她的回复：

> super cool!

来源：[2026-12-06 07:06](https://x.com/poteto/status/2129351704005214339)

2026-12-11 07:37 她回复 @waterenjoyer42。对方说 agents 在 brownfield、中等规模的项目里，不如在较小的 greenfield 里有效。对方原话不是她的。她认为方向反了：greenfield 一旦超出演示级代码，agent 更吃力；人要更有本事，才能设计出一种架构，让 agent 少被审、更自主地干活。agent 出现之前就开工的 brownfield，往往已经有人仔细维护过的模式、lint 规则和测试，因此更容易。她把这和自己在 Meta 的 React 团队待过的 6 年放在一起：agent 出现之前，他们花了很多力气用 codemod 和 lint 去挡人会写出的 React anti-pattern。第 3 节的 `/architect` 只记过「如何设计 agent 友好架构」这个说明，这里不另开 skill。把坏模式写成约束见 [codebase-as-memory.md](../skills/codebase-as-memory.md)。

引号里的 “11k PRs per day cannot being be meaningfully done in a large enough scale” 是她转述对方的说法，包括 “cannot being be”，不是她给出的数字。不要和 [team-and-process.md](./team-and-process.md) 第 1 节收据图上的 “grok bot team merged 11k PRs in oct”，或 2026-11-07 的 “merged 11k PRs last month”，当成同一个口径。对方把 grok bot 和 grok build 称为 “small”；那是对方的用词。

**原话：**

> i think you have it the other way around though. i think agents struggle more with greenfield beyond just demo grade code, and it requires more skill on the human's part to design an architecture that allows them to have agents work more autonomously without review. greenfield with agents is harder
>
> also calling grok bot and grok build "small" is quite amusing. all of us, myself included, work on both client and backend changes. you have all these points that you're stating here but you're really just guessing, you don't know anything about how we ship code
>
> brownfield projects that were started prior to agents tend to have it easier, as they've likely already had established patterns, lint rules, tests that were carefully maintained by people.
>
> a lot of what i say is informed by the 6 years i spent at meta working on the react team. prior to agents, we spent considerable effort codemodding and linting against anti-patterns in react that humans would write, making sure we had good quality code throughout the codebase.
>
> "11k PRs per day cannot being be meaningfully done in a large enough scale" is not true at all on large teams, if you look around you will see that it's not just us who are seeing significant increases in productivity

来源：[2026-12-11 07:37](https://x.com/poteto/status/2131171538686931271)
