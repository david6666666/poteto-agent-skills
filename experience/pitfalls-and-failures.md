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

## 7. 形式化方法的边界与规格漂移

Formal methods 不能证明规格本身正确；规格不是代码，存在 drift 风险，需要经验验证配对。定理证明与有界模型检测各有代价。见 [2026-11-06 02:52](https://x.com/poteto/status/2118416074601545968)。验证本身也是近似，仍可能错。见 [2026-10-12 08:09](https://x.com/poteto/status/2109436202554372476)。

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
