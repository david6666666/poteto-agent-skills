# 对谈笔记：Software factories（与 Matt Palmer）

与 Matt Palmer（@mattyp）的一场对谈。她 2026-12-10 11:07 发了直播入口：“the debate continues! come hang with us”，链接 [x.com/i/broadcasts/2JQpXzoKkleqbm](https://x.com/i/broadcasts/2JQpXzoKkleqbm)（[她的帖](https://x.com/poteto/status/2130862011382947984)）。成片由 @mattyp 于 2026-12-11 23:00 发布，她于 2026-12-11 23:37 转发。

| 项 | 值 |
| --- | --- |
| 她的直播入口 | https://x.com/poteto/status/2130862011382947984 （2026-12-10 11:07，Asia/Shanghai） |
| 她的转发 | https://x.com/poteto/status/2131413123383144784 （2026-12-11 23:37） |
| @mattyp 原帖 | https://x.com/mattyp/status/2131403649116979420 （2026-12-11 23:00）。原帖正文 “A discussion on software factories with @poteto” 是他写的，不是她的 |
| YouTube | https://www.youtube.com/watch?v=7_kbBlaCQ9k （Matt Palmer 频道） |
| 标题 | Software factories, the future of engineering, and mindset with Lauren Tan |
| 时长 | 1:32:41，约 5561 秒 |

本篇依据 YouTube 页面上的公开文字稿（英文自动字幕整理成的 Transcript），**不是**观看画面。文字稿没有说话人标签，也没有时间码。下面短摘按上下文判断是她在说，仍可能有串话，**不是**逐字核验过的她的独白。页面文字稿末尾有一行被截断。Q&A 后半关于语言的回答不完整，这里不补没看到的句子。视频和完整转写没有放进 git。

YouTube 说明文字写他们在 X 上直播辩论 software factories。那是页面说明，不是她的原话。YouTube 章节比 X 原帖更细；本篇只索引原帖给出的章节，不另抄一份摘录里没有的章节标题。

@mattyp 原帖章节：0:00 Intro；2:54 The future of engineering；10:42 Taste (sorry)；18:53 What is a software factory?；32:24 Verification at scale；39:25 The poteto pyramid v2；53:54 DevEx；58:38 Ira Glass；1:05:56 Buyhards；1:13:03 Ship at 85%；1:20:59 Q&A。

这些要点大多是已有笔记的展开：先把循环做成高信任再自动化、把检查移出散文、routine 作为触发器。没有新开 skill。

## 1. 这个词含糊；她说自己反对的是词

文字稿里，她并没有把 software factory 叫成 weasel word，但认为这个词很含糊。2026-12-08 的帖把这个词写成 weasel word，见 [pitfalls-and-failures.md](./pitfalls-and-failures.md) 第 6 节。两处按各自出处保留，不把这场的说法改写成那条帖。

> the word software factory, I think is very ambiguous and uh it's like so broad that you can really contort it to mean anything.

> you can build one of your own

她也不喜欢这个说法把自动化显得比实际更高级：

> a factory, the reason I also don't really like the term is because it just makes it sound fancier than it really is.

她说自己不是反对 factory 这个概念，而是反对这个词：

> it's not that I'm against the concept, I'm against the term.

她更愿意直接叫 automation。例子是 Grok Bot 的 routine / trigger：邮件、Slack、cron。更早的 routine 笔记在 [automation-engineering.md](./automation-engineering.md)，不在这里重讲。Matt 的两句概括不是她的原话：“A factory is just an automation”，“A factory is a trigger in a loop.” 文字稿里接着的一句，按上下文算是她的：

> Yeah, that that's literally it.

“that that's” 按文字稿保留。

## 2. 分层，以及文字稿写作 Dune

文字稿里，产品工程这一层被 agent 拉平，工程师的杠杆移到 framework / library / language，去给别人做平台。她提到团队内部框架，文字稿写作 “Dune”，用来把工程品味编码进去，让 designer、PM 也能端到端交付。文字稿可能把 Grok Bot 识别成 Graphbot / Graphdat；本篇不把这个识别错误当成产品名。框架名只按文字稿写作 Dune。更早讲演里的 Dune 见 [talk-2500-prs.md](./talk-2500-prs.md) 与 [talk-all-code-is-slop.md](./talk-all-code-is-slop.md)。12-10 的分层图和 12-11 的帖子用词（“move up here” 与 “moving lower into the stack”）在 [team-and-process.md](./team-and-process.md) 第 8 节，不在这里调和。

## 3. 不要自动化坏循环；内循环高信任之后才加 trigger

agent 写出不好的代码、人成为验证瓶颈时，自动化只会制造大量要人审的 PR，并浪费 token。先质量，再吞吐。

> you don't want to just automate a loop that produces slop.

只有内循环已经高信任、可以较少照看时，才加上 trigger。这件事已有 skill 覆盖，这里只交叉引用：[verification-first-loop.md](../skills/verification-first-loop.md)、[automate-goal-process.md](../skills/automate-goal-process.md)、[event-driven-routines.md](../skills/event-driven-routines.md)。

## 4. 验证

发布前，bot 会拉起生产构建，在虚拟机里点选，看新功能是否可用、是否崩溃，通过这些 fuzz 之后才推出。还有属性测试，以及 Antithesis 的 Bombadil 做 UI property-based testing。Bombadil 的推荐，按上下文判断是她说的；文字稿没有说话人标签。更早讲演里已经记过开始用 Bombadil，见 [talk-all-code-is-slop.md](./talk-all-code-is-slop.md)，不把两处并成一次发言。

## 5. potato pyramid v2

rules、skills、人工评审是 agent 循环里最贵的部分。skill 描述会被拼进系统提示，所以大量 skill 会在对话一开始就占掉上下文。能机械检查的放到代码库、静态分析和 CI，这些不耗 token。若要知道某条 rule 或 skill 是否有用，需要 eval，换模型后还要重跑。她提到有人叫她 “token princess”，并说希望通过把更多东西移到确定性检查来帮人省钱。

倒金字塔和五层纠正顺序是更早讲演里的说法，见 [talk-all-code-is-slop.md](./talk-all-code-is-slop.md) 与 [talk-2500-prs.md](./talk-2500-prs.md)。把检查移出散文、用 eval 证明面向 agent 的文字，见 [evals-and-quality.md](./evals-and-quality.md) 第 8 节和第 10 节，以及 [ablate-agent-facing-text.md](../skills/ablate-agent-facing-text.md)、[codebase-as-memory.md](../skills/codebase-as-memory.md)。这里不另开 skill。

## 6. 可复用的脚本，以及告警可以当触发器

可复用的脚本或模板，比每次让 agent 重新生成更省 token。这一点是顺着 Matt 的例子说的，她表示同样适用。例子本身是 Matt 的，摘录里没有他的原句，这里不补。

可观测性：监控或告警可以成为触发器。例如崩溃率升高时让 bot 调查、复现并修复，再由 on-call 审 PR。前提仍是循环本身足够好。她提到自己的文章 Automate Anything。文字稿作 “Automate Anything with Grafana”。仓库已有标题是《Automate Anything with Grok Bot》，不按文字稿改标题。长文只索引，不重讲，见 [automation-engineering.md](./automation-engineering.md)。

## 7. 还没交付就做工厂，是干扰

“buy hard”：还没交付就先追求工厂或装备，是新手陷阱。下面这句是对话里接她的话，说话人不完全确定，不写成她已经核实的独白：

> You haven't shipped anything and yet you want a software factory.

她明确说的是：人们会沉迷工厂本身，把 token 花在自动化上，却没有推进原本要做的产品。产品还没出来时，她说工厂是干扰：

> if you're still trying to build your product, right, I would say don't even think about the factory at all. Uh the factory is a distraction.

> mute the word factory

先做不能规模化的事。有了用户反馈、速度成为瓶颈之后，再考虑自动化。Matt 关于 85% 就分享、工厂和产品一起演进的说法是 Matt 的，摘录里没有他的原句，不写成她的话。

## 8. Q&A：cloud agents，以及语言（文字稿在这里被截断）

她说过去几个月才转为主要使用 cloud agents。原因包括不用担心本机过热，或 worktree 占满磁盘。

> I've been all in on I have like zero local agents

编程语言像一种 agent harness：语言塑造 agent 能做什么，例如 Rust 迫使写出内存安全的代码。这与 2026-12-08 / 2026-12-10 已收录的说法一致，只作交叉引用，见 [evals-and-quality.md](./evals-and-quality.md) 第 12 节和 [team-and-process.md](./team-and-process.md) 第 8 节。公开文字稿在这里被截断，不补全没看到的句子。
