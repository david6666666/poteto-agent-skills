# 自动化工程

自动化在她看来首先是一种思维方式：先有目标，再有过程，然后才把过程交给机器或 bot。日期均为 Asia/Shanghai（UTC+8）。

## 1. 自动化 = 目标 + 过程（长文纲领）

2026-11-19 她发帖指出：很多人没用好 Grok Bot，是因为「如何自动化」本身就很难学。她为此写了 X 长文 [《Automate Anything with Grok Bot》](https://x.com/i/article/2122921713864171520)。

**原话（发帖）：**

> I think a lot of people aren't using Grok Bot to its full potential, because knowing how to automate things is actually quite a difficult skill to learn. I wrote this post to break down how I approach automating anything with Grok Bot!

来源：[2026-11-19 05:00](https://x.com/poteto/status/2123159537016533493)

长文结构摘要（不转载全文）：

- **思维方式：** 自动化是系统化、逻辑化地把事情拆成朝向目标的小步骤。例子：烤苹果派、换轮胎——都是目标加过程。
- **两个部分：** a goal, and a process。再加上机器或代码，让过程不必每次亲力亲为。
- **Grok Bot 降低门槛：** 不必先会写代码；可用自然语言描述目标，再和 bot 一起找出步骤。文中强调 bot 能操作电脑（鼠标点击、安装/连接应用、自己浏览、参加会议并记笔记等）。
- **从目标开始：** 先想清楚要什么，再聊天。文中给了理财、预约客户、招聘、收集产品反馈、准备周会幻灯片、做产品功能等示例目标。
- **过程要讲清四件事：** 你通常怎么做；你盯哪些风险；用哪些应用和工具；你如何检查工作做对了。她建议的句式大意是：告诉 bot「我自己通常这样完成这个目标：…」。
- **教 bot 你的思考方式，并让 bot 自我改进。**
- **把工作变成自动运行：** 结合 routines；并建议安装 Dr Eggbot 协助。

## 2. 先想目标，再问 bot 如何替你做手工步骤

在「高质量 bot 指南」里，她把自动化落到可执行的清单：接好 connectors 与 vault；找出你仍在手工做、或要来回复制给 bot 的步骤，直接问 bot 能否代劳。

**原话：**

> thinking about all the work you do by hand, or steps in your workflows where you have to copy and paste information back to your bot. ask your bot how it can do that for you instead!

来源：[2026-11-01 01:01](https://x.com/poteto/status/2116576229319233596)

## 3. Routines：让 bot 主动；优先事件驱动，小心频率

**要点：**

- 可设**定时** routine（如每天早上检查 issue tracker 的新 bug）。
- 也可设**订阅/事件** routine（如「只要收到客户 X 的邮件，就自动摘要并写进 Notion」）。
- 触发太勤会很贵：定时 routine 她建议最密到**每小时**；订阅则应先过滤事件。
- 2026-12 她更明确建议：让 bot 把 routine **改成基于事件的**，只在需要时唤醒。

**原话：**

> routines help your bot be more proactive. you can setup a scheduled one, like “check our issue tracker every morning for new bugs”, or a subscription routine that responds to something happening…

> routines can be expensive if they fire too often. hourly is the most frequent interval i would recommend for scheduled ones, and for a subscription you should filter the events first

来源：[2026-11-01 01:18](https://x.com/poteto/status/2116580481236115933)

> ask your bot to convert your routines to event based ones so it only wakes when it needs to!

来源：[2026-12-02 02:07](https://x.com/poteto/status/2127826975704088770)

她还把 Cursor 里从年初就有的 automations / cloud agents 称作「按触发或日程跑的自动化」，并警告：**只靠堆更多 agent 很贵，并不是好的「工厂」定义。** 见 [2026-11-07 11:26](https://x.com/poteto/status/2118907880082690474)。她自己则逐渐用「带 routines 的 Slack bot」替换了更多 Cursor automations。见 [2026-11-07 07:29](https://x.com/poteto/status/2118848201323368645)。

2026-12-06 她公布的 Grok Bot samwise，公开说法是用一套定期例行去打理代码库，底层用 pstack。原话见 [tools-and-stack.md](./tools-and-stack.md) 第 7 节。

2026-12-08 22:21 她回复 @yairwein。对方说被忽略的是生产里发生的 signals，并主张 software factory 就是持续用生产信号抓 bug、调查并开 PR（[对方原帖](https://x.com/yairwein/status/2130264689514778737)，不是她的原文）。她说自己在 AIE 演讲里讲过：这就是自动化，事件或 cron 都行，任何 harness 都能搭。若 agent 在写 slop，自动化只会让更多 slop 被写出来。弯引号按原帖。堆 agent 不等于工厂，见 [pitfalls-and-failures.md](./pitfalls-and-failures.md) 第 6 节。

**原话：**

> I talk about it in my AIE talk. It’s just automation (whether it’s event or cron based) which you can setup in any harness. But if your agents write slop then you’re just automating more slop to be written

来源：[2026-12-08 22:21](https://x.com/poteto/status/2130306877506679129)

2026-12-09 02:57 她回复 @justdeepam。对方抱怨额度大幅下降（[对方原帖](https://x.com/justdeepam/status/2130374165094117612)，不是她的原文）。她说用量上已经做了很多改进，可以加上她的 bot 让它帮忙优化用量，通常是因为 routine 太多。帖末链到她的 bot “dr eggbot v2 by Lauren”（https://x.ai/bot/rJW52lmFLtCvy2tSHcIag）。触发过勤的更早提醒见 [pitfalls-and-failures.md](./pitfalls-and-failures.md) 第 5 节。

**原话：**

> we have made a lot of improvements to usage! try adding my bot and asking it to optimize your usage, usually it comes from having too many routines

来源：[2026-12-09 02:57](https://x.com/poteto/status/2130376229849354339)

## 4. 能写成代码/脚本的，就不要每次让 bot 现场做

**要点：** 代码比 bot 每次亲自做更省 token。让 bot 指出哪些流程可以变成脚本和 skill，并把脚本放到私有 GitHub 仓库。

**原话：**

> ask your bot to write code for you to automate tasks! code is much more efficient as it doesn’t require as many tokens as the bot doing the task itself. just ask your bot which parts of your workflows could be turned into scripts and skills instead.

来源：[2026-11-01 01:18](https://x.com/poteto/status/2116580481236115933)

2026-12-06 有人问怎样让 AI 每次都交出相同格式（工作底稿、信函、财务报表、幻灯片一类）。对方写自己已经把规则写进 markdown，并把成品样例放进 skill 和 agent 参考文件（[对方原帖](https://x.com/Bsoutherland23/status/2129236463787077968)）。她指向已经收录的长文《Automate Anything with Grok Bot》，不在这里重讲全文，并说里面有一个 @bot 模板，可以把这些工作流变成确定性代码，从而每次得到同样的结果。

**原话：**

> i wrote a post about this! there's a @bot template in there that you can use to turn these workflows into deterministic code - which gives you the same results every time

来源：[2026-12-06 13:24](https://x.com/poteto/status/2129446769574736124)，指向 [2026-11-19 05:00](https://x.com/poteto/status/2123159537016533493)

## 5. 一个可复制的「反馈 → 修复 → 合并」闭环

她公开过自己日常使用的闭环（Grok Bot + Linear + Cursor 云端 agent + pstack + 小规模 swarm）：

1. 盯某个 Slack 频道里关于应用的反馈  
2. 在 Linear 建 ticket  
3. 开 Cursor cloud agent，在它自己的电脑上用 pstack 分诊并复现  
4. 若能明确复现，提修复，并用一小群 agent 对 PR 做 fuzz  
5. fuzz 没问题则在 Slack 提醒她；1 小时内若她未要求修改，则 rebase 并自动合并  

**原话：**

> when you've gotten the hang of this, the next thing you can try is building a loop.

来源：[2026-10-07 00:37](https://x.com/poteto/status/2107510472601985336)

同类思路也出现在云端工程 bot 的用法：建团队工程师 bot 进 Slack，需要写代码时 @ 它，并可让它创建 Projects，把相关 agent 收进同一对话。见 [2026-10-01 03:19](https://x.com/poteto/status/2105377066942349794)。

2026-12-08 她把「用生产信号抓 bug、再开 PR」说成任何 harness 都能搭的自动化；agent 若在写 slop，自动化只会写出更多 slop。原话在第 3 节。

## 6. 像管理者那样要求质量，把人的时间腾给更难的事

**原话：**

> think like a manager: how do you get bots to do your tasks with the same or even better quality than you can? if you can setup your bots this way, this frees you up to do much more ambitious things

来源：[2026-11-01 01:18](https://x.com/poteto/status/2116580481236115933)

她另推荐用 Andy Grove 的《High Output Management》来理解如何管理 agents。见 [2026-12-01 06:09](https://x.com/poteto/status/2127525487660683349)。

## 7. KTLO 杂务：多数 harness 已经能直接搭

**要点：** 2026-12-07 @karrisaarinen 把工厂留给低创造性的活：修 bug、推文档、做素材、维护、杂务和扩写（[他的帖](https://x.com/karrisaarinen/status/2129481373199343979)，范围是他划的）。她同意，并补了一句：现在搭 KTLO agent 很简单，多数 harness 都允许这样做。集中式工厂争论的长帖在 [pitfalls-and-failures.md](./pitfalls-and-failures.md) 第 6 节。

**原话：**

> yep. and it's trivial to setup KTLO agents these days, most harnesses let you do that

来源：[2026-12-07 03:31](https://x.com/poteto/status/2129659946304442814)

2026-12-08 的清单把反馈环（CI、可复现构建、沙箱、快的测试循环、evals）列成让上面这些检查能被 agent 用起来的一层。标题和短摘在 [pitfalls-and-failures.md](./pitfalls-and-failures.md) 第 6 节，不重抄细项。
