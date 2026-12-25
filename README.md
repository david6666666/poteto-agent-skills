# 土豆姐（@poteto）Agent 使用与自动化 AI 工程笔记

本仓库是对公开 X 账号 [lauren / @poteto](https://x.com/poteto)（中文社区常称「土豆姐」，poteto ≈ potato）的主题整理，聚焦她在 **Agent 使用** 与 **自动化 AI 工程** 上的公开经验，便于后续持续监测与沉淀 skill。第一版写于 2026 年 12 月 3 日，之后按监测继续补充。

> 第一版根据 2026 年 12 月 3 日（Asia/Shanghai，UTC+8）通过 X 官方公开读取接口收集到的帖子写成，之后按监测继续补充（本版补至 2026-12-04）。2026-12-05 增补她转发的这场对谈的口播笔记。2026-12-06 的监测也覆盖了 samwise 的公布，以及她关于集中式软件工厂的两句。2026-12-07 再补这场工厂争论的后续：长回复、确定性护栏、pstack 会消失、ADR 要拿去 eval。2026-12-08 再补她从 AIE 演讲抽出的七类清单、multiplayer 的 3-10x / 28 人 / 69 天，以及 potetolang 的工作标题和 eval。语言设计和分数没有写进帖子的，笔记里不补。2026-12-09 再补工厂争论的后续（bring receipts、由代码库执行标准、做法本身不新但现在更便宜、golden age）、五张按月收据图、token 预算与 PR 数作为背景指标、生产信号自动化会放大 slop、routine 过多与用量，以及 potetolang 把 pstack 做进语言并形式化验证的那句和命名投票。投票不记票数。图上的数字是她贴出的自述，本仓库没有另测。2026-12-10 再补她的软件工程师分层图（language designer、library maintainer、framework author，以及 anyone can build 之后 product engineer 与 consumer with taste 汇合）、Roblox / 内部框架的杠杆、Lean 维护者、DSL 让位给 English、way faster 和 delusional goals，以及命名投票已截止、potetolang 得票最多。投票仍不记票数。「语言是 agent harness」和 generalizes out of distribution 只交叉引用 12-08，不整段重抄。没有新开 skill。两场关键讲演另据公开文字稿和/或本地音频转写整理，见 `experience/talk-*.md`；未把视频二进制纳入仓库，也没有做画面逐镜分析。2026-12-12 再补 2026-12-10 08:29 之后尚未入库的帖：分层图后续回复（原话保留 “moving lower into the stack” 与 “moving down the stack”，不改写成图上的 “move up here”）、greenfield 比 brownfield 更难、三张讽刺工厂图（不是她给出的实现；图上的 99.4% 与 10,000 PRs 不是她的指标），以及她转发的与 Matt Palmer 的 software factories 对谈（https://www.youtube.com/watch?v=7_kbBlaCQ9k ，笔记见 `experience/talk-software-factories-discussion.md`）。口播依据是 YouTube 公开文字稿，没有说话人标签，不是观看画面。重复已有观点的 “delete as much unstructured text” 只补进行索引。没有新开 skill。没有把图片、二维码、视频、音频或完整转写放进仓库。2026-12-13 再补 rageprompt 清单（并行 5 个版本择优、headless bot 找崩溃并存 replay seed、bot 对局找 degenerate strategy、把 scuffed bug 做成永久 property test、以及 “stop telling me "it works."” 的实证验证；10,000、1,000、5、200、120fps 是 prompt 里的指令数字，不是实测结果），以及 2026-10-10 的 skill compression（第一段是 “i'm a bit torn”，她觉得原则和模式仍然重要）和产品品味压到消费者、工程品味下沉到框架、库、数据库、编译器、运行时和语言。1,000 concurrent players 是她举的消费者说法，不是指标。他人的话标明不是她的。没有新开 skill。2026-12-14 再补她不先写详细 spec、保持流动迭代、尽快拿到可批评的实物，以及 learn more words 与 /reframe、/sharpen 的再次表述（词汇、概念、心智模型让你把愿景说得更清楚）。没有新开 skill。2026-12-15 再补：可以用 agent 按最适合自己大脑的方式学任何东西，并从还缺的前置知识开始；“knowing more words” 的例子是 “diegetic ui” 比 “i don't like this ui, there's too much stuff on the screen” 更清楚，她也说明当时是想开个小玩笑；工程师有知识诅咒，prompt 有时写得太具体，反而让模型不能放手。他人的话标明不是她的。她附上的文章不是她写的，不把文中观点写成她的。没有新开 skill。2026-12-16 再补 embrace the slop：她用 speedpainting 先制造熵、再从混乱里的形状打磨，类比让 agent swarm 出 architecture、character designs、UI layouts 等的粗糙原型，并给出一段可复用 prompt（prompt 里写的是列出 10 种最常见做法并全部忽略，做 5 个彼此远离的一次性原型，放在一个切换器后面；10 和 5 是指令数字，不是实测结果）。以及她转发的约 292 秒直播回顾（@0xaneri 发布，她没有另写评论），按本地音频转写整理，没有观看画面；@0xaneri 称为 4.5-hour stream 的完整回放没有转写。笔记见 `experience/stream-2026-12-15-agent-recap.md`。她在 2026-12-10「语言是 agent harness」那条下面只补了一个词 “frameworks”，并引用 @SeanPinnock 的 Talos Engine 发布帖，没有展开。这次引用与 12-10 那句「框架仍有创新空间」并列，不把引用 Talos 写成她在举例说明那句话。他人的话标明不是她的。没有新开 skill。没有把视频、音频、图片或完整转写放进仓库。

## 她是谁（公开资料）

| 项 | 值 |
| --- | --- |
| 用户名 | `poteto` |
| 显示名 | lauren |
| 数字 ID | `2832427459` |
| 简介 | Grok @Bot Super Overlord at @SpaceXSI（2026-12-13 接口读到。她于 2026-12-12 09:52 发 “just updated my bio”，https://x.com/poteto/status/2131567788917473286 ，附 11 秒视频，未观看。不是工程经验，正文不展开） |
| 公开身份 | SpaceX Super Intelligence（SpaceXSI）一侧，参与 Grok Bot；此前亦与 Cursor 工程相关 |
| 账号创建 | 2014-09-26 |
| 地点 | OC |
| 规模（采集时） | 关注者约 35.8 万，帖子约 8337，媒体约 546 |

她的公开写作大量围绕：用 Grok Bot / Cursor 云端 agent 做工程与生活自动化、pstack skill 包、验证（empirical + formal）、团队级 agent 流程，以及「agent 友好架构」。

## 本仓库范围

**收录：** agent 工作流、自动化与 routines、skill / pstack、connectors、验证与 eval、团队协作（Projects、multiplayer、codeowners）、失败与坑、可复用的工程原则。

**不收录或只一笔带过：** 与工程经验无关的个人生活、游戏闲聊、纯产品安利口播；中文回复里与家人/玩家打招呼的短句（见来源说明）。2026-12-14 不单独成笔记的还有产品回复 “will fix”（https://x.com/poteto/status/2131975387907523067 ）和 “pls fix”、纯产品转发、口号 “build things that only you can build”（https://x.com/poteto/status/2132239697800048735 ），以及直播短句 “we are zerging” 和 “megacooking”。2026-12-15 不单独成笔记的还有表情回复、直播预告 “let's make a game from scratch”（https://x.com/poteto/status/2132325221256532115 ）与 “let's make a real GOTY”（https://x.com/poteto/status/2132614003549778325 ）、关于 mocap 的闲聊，以及转发后的短评 “actually a 500iq move, i might steal this tech”；这些直播没有公开文字稿，未观看，不写口播分析。2026-12-16 不单独成笔记的还有：2026-12-15 11:53 引用 @bot 的 “build apps with bot!”（https://x.com/poteto/status/2132685573051843012 ，产品公告）、11:58 转发 @build 的 SDLC 指南且没有她的评论（https://x.com/poteto/status/2132686599775539602 ，指南不是她写的）、15:44 短回复 “swarm it”（https://x.com/poteto/status/2132743491524726917 ）；以及 2026-12-16 的 “big”、“love it”、“nooooo we will miss you!”、“ball knower”（https://x.com/poteto/status/2132998622258291142 ）、对 @infinterenders 的 React 闲聊 “we used to say that react is a programming language masquerading as a UI library”（https://x.com/poteto/status/2132999256802046229 ），和引用 “enjoy more efficient bots!”（https://x.com/poteto/status/2132948132262727718 ，公告不是她写的，属产品安利）。

引用均为短摘 + 原帖链接。长文（如 X Article《Automate Anything with Grok Bot》）只做结构摘要，不整篇转载。

## 资料如何收集

- 工具：X 公开读取接口（`get_users_posts`、`search_posts_all`、`get_posts_by_ids`），按账号 ID `2832427459` 与 `from:poteto` 主题检索。
- 主题词包括：agent / agents / Grok Bot / Cursor / skill / routine / automation / eval / MCP / computer use / pstack / formal verification 等；并检索了中文词与 `lang:zh`。
- 长帖全文取自 `note_tweet` / `note_post`；长文取自帖子附带的 `article.plain_text`。
- 时间戳一律换算为 **Asia/Shanghai（UTC+8）**。
- 本版覆盖的主题帖时间范围：**2026-09-12 至 2026-12-04**。第一版整理到 2026-12-03，约 289 条去重后的原帖/回复；此后按监测补充，不在这里重计条数。2026-12-05、2026-12-06、2026-12-07、2026-12-08、2026-12-09、2026-12-10、2026-12-11、2026-12-12、2026-12-13、2026-12-14、2026-12-15 只追加当次监测的几条，没有把第一版语料重新点数。更早历史（2025 年及以前、2026 年 9 月 12 日之前）主题检索仍有下一页 token，**本版未穷尽**，见文末缺口。本次上沿是 2026-12-15 07:09（Asia/Shanghai，UTC+8，https://x.com/poteto/status/2132614003549778325 ）。上一次上沿 2026-12-14 09:04 的 https://x.com/poteto/status/2132280461514924209 。其间新帖里，用 agent 补前置知识、diegetic ui 的例子、工程师的知识诅咒写入笔记，其余按上面的范围说明一笔带过。2026-12-16 同样只追加当次监测的几条。扫描上沿更新为 2026-12-16 08:40（Asia/Shanghai，UTC+8，https://x.com/poteto/status/2132999256802046229 ）。上一次上沿是 2026-12-15 07:09 的 https://x.com/poteto/status/2132614003549778325 。09:28 复查，其后没有更新的帖。其间新帖里，embrace the slop 的原型 swarm、转发的直播回顾，以及 “frameworks” 那一词写入笔记，其余按上面的范围说明一笔带过。此后另补入 2026-12-18 的 quality at scale 与 “rewrites and refactors are good actually”、2026-12-19 关于新语言和研究还有空间的回复、2026-12-20 关于 agent 写代码而人仍能深入理解的愿景，以及 2026-12-24 关于重写软件质量的主帖。这些日期晚于上面的 2026-12-16 上沿；这里不重计条数，也不把上沿改写成一次新的完整扫描。

**最后更新：** 2026-12-25（Asia/Shanghai，UTC+8）

## 目录

```
README.md                 本说明
experience/               按主题整理的经验条目（每条含要点、原话短摘、链接、日期）
  agent-workflows.md      Agent 工作流与日常用法
  automation-engineering.md  自动化思路、routines、闭环
  tools-and-stack.md      工具栈：Grok Bot、Cursor、pstack、connectors
  evals-and-quality.md    验证、formal methods、代码质量
  team-and-process.md     团队、项目管理、codeowners
  pitfalls-and-failures.md  坑、代价与她明确反对的做法
  talk-2500-prs.md        38 分钟讲演「如何把大量 PR 做到生产」笔记
  talk-all-code-is-slop.md  AIE 演讲《All Code Is Slop (Except Mine)》笔记
  talk-grok-bot-1-0-deep-dive.md  Latent Space《Deep Dive on Grok Bot 1.0》口播笔记
  talk-software-factories-discussion.md  与 Matt Palmer 的 software factories 对谈口播笔记
  stream-2026-12-15-agent-recap.md  2026-12-15 直播回顾的本地音频转写笔记（约 292 秒剪辑；完整回放未转写）
  prompts.md              常用 prompt / 指令分类手册
skills/                   从上述经验蒸馏出的可复用 skill（有足够证据才写）
sources.md                本版引用过的帖子与视频索引
videos.md                 相关视频清单与讲演分析说明（大视频文件不纳入 git）
```

采集时的原始接口缓存、完整转写和视频文件不纳入本仓库。
