# @poteto 常用 Prompt / 指令分类手册

这是一份 [lauren / @poteto](https://x.com/poteto)（中文社区常称「土豆姐」，数字 ID `2832427459`）常用 AI Agent prompt 与斜杠指令的分类手册。材料来自她的**公开 X 帖**、她**明确转发**的他人提示，以及本仓库已有的讲演口播笔记（[talk-2500-prs.md](./talk-2500-prs.md)、[talk-all-code-is-slop.md](./talk-all-code-is-slop.md)）。

这不是官方文档，也不等于 pstack 源码。`skills/` 里已蒸馏的操作指南是整理者的草案，**不在本文件中冒充她的 prompt 原文**。已有主题笔记见同目录其他 `experience/*.md`；本系列只收可复用的说法与指令，不重复整篇经验文。

首次整理：2026-12-03；本版补充：2026-12-04（Asia/Shanghai，UTC+8）。2026-12-07 只在 3.5 末尾加了一句 ADR 指针，没有改审计 prompt。2026-12-10 在 5.1 末尾补了两句，没有改已有的可复用原句。2026-12-13 在 5.1 之后新增 5.2，收录 rageprompt 全文；原 5.2–5.4 顺延为 5.3–5.5。没有改 5.1 已有原句。2026-12-14 只在 1.4 末尾续写，没有改已有原句。2026-12-15 在 1.4 末尾续写 diegetic ui 的例子，并新增 2.5 与 6.5，没有改已有原句。2026-12-16 在 5.5 之后新增 5.6，收录 embrace the slop 的 prompt 全文；5.2 末尾只加了一句指向 5.6，没有改已有原句。下文日期一律为此时区。点赞等公开指标以首次整理当日接口读数为准，之后会变。引用均为短摘；没有定型句的，会标明「做法，而非现成套话」。她公开为可复制全文的审计 prompt 按原帖完整收录，见 3.5。用户提供的转述若未找到原帖，会显式标出，不把转述写成她的原话。

---

## 背景：九条方法论如何对齐到公开出处

下面九条来自用户提供的中文整理，核心是从「怎么跟 AI 说话」走到「怎么让 AI 真正帮上忙」。它们是**背景框架**，不是后文分类的主轴。能对上原帖或口播的，给出出处；对不上原话的，不写成她的原话。

1. **先用一句话复述我的目标。** 已核实。她称为自己最常用的 prompt 之一：让 agent 用自己的话重述目标与要解决的问题，开工前对齐意图。见后文「用自己的话复述目标」。来源：[2026-09-29 09:27](https://x.com/poteto/status/2104744961904394699)，其后产品化为 `/in-your-own-words`（[2026-10-14 00:37](https://x.com/poteto/status/2110047236369547621)）。指南里的收口句是 `restate this in your own words`（[2026-11-01 01:01](https://x.com/poteto/status/2116576229319233596)）。
2. **推荐语音输入，适合一口气倾倒大量信息。** 已核实。见后文「语音口述工作流」。来源：同上指南，以及 [2026-11-18 03:30](https://x.com/poteto/status/2122774297840398639)、长文《Automate Anything with Grok Bot》（[2026-11-19 05:00](https://x.com/poteto/status/2123159537016533493)）。
3. **看不懂讨论时让它大白话复述：用 `/poteto-mode` 读 Slack 线程，提取根本问题。** 未在公开帖中核实到这一整句用法。已核实的是：`/poteto-mode` 是按任务类型路由到她的 skill 的入口（由内部 `/lauren-mode` 开源而来，[2026-09-12 13:44](https://x.com/poteto/status/2098648935619551698)）；Slack 是 connectors / 团队 bot / 第一公里的上下文来源，不是该指令的公开定义。大白话复述更接近她后来把 `/bro` 用在补课里的说法，见后文。**请勿把「用 /poteto-mode 读 Slack 并提取根本问题」写成她的原话。**
4. **离开后回来一句补课：用 `/bro` 总结上次消息之后的进展，有决策项就给执行摘要。** 已核实到她亲口给出的整句 prompt，见后文「补课：自从我上次发言以来」。来源：[2026-10-11 04:52](https://x.com/poteto/status/2109024196760305861)。其后她在工作流里同时提到 `/bro` 和 `/ketchup`（[2026-11-13 13:40](https://x.com/poteto/status/2121115992353091815)）。用户把补课完全记在 `/bro` 名下；公开帖里，补课的定型句是以 `/bro` 开头的那段话，`/ketchup` 是后来一起使用的相关指令，公开帖未展开后者的实现细节。
5. **像带实习生一样带它：先介绍自己和工作，再问能帮你自动化什么。** 已核实。见后文「像入职实习生一样介绍工作」。来源：[2026-11-01 01:01](https://x.com/poteto/status/2116576229319233596)，以及 [2026-11-18 03:30](https://x.com/poteto/status/2122774297840398639)。
6. **模型越强，文字越重要：输入框是魔法盒，措辞是和灯神之间的接口。** 已核实，几乎是原句对译。见后文「词语就是和灯神的接口」。来源：[2026-10-13 13:52](https://x.com/poteto/status/2109885001584292091)。
7. **想清楚「这一步为什么还需要我」：追问流程瓶颈，让 AI 用真实数据找答案，不瞎编不猜。** 未在公开帖中核实到「为什么还需要我」这句定型问法。相近的公开做法有：项目指令里要求 agent「用原型回答自己的开放问题，而不是把问题丢回给你」，并「带真实数据回来给计划」；长文里写到用 routine 自动跑起来，好让你不再是瓶颈；另有回复「你需要搞清楚如何让自己不再是瓶颈」。见后文「先交带数据的计划，不要把问题甩回给人」。
8. **给我看证据：「我修好了」不算；要看失败/通过的测试对比、修复前后的截图或视频。** 「我修好了不算」以及「失败/通过测试对比」这套原话，未在公开帖中核实到。已核实的是：验证的目标是得到比通读整个 PR 更容易审查的证据，证明工作正确、符合意图；UI 工作最常见的产物是视频和/或截图。讲演口播里也说 code review 已收缩成看验证产物（视频、截图、图示、形式化结果），见 [talk-all-code-is-slop.md](./talk-all-code-is-slop.md)。见后文「要证据，不要口头宣称」。
9. **别只纠正一次，让问题彻底消失。** 已核实。见后文「每次纠正，都想办法从根上消灭」。来源：[2026-08-17 03:12](https://x.com/poteto/status/2089067865098113024)，以及后来的 `/correct` 说明（[2026-10-04 08:31](https://x.com/poteto/status/2106542593656111276)）。讲演口播里的对应原则见两份 `talk-*.md`。

整体思路与公开帖一致的部分：把 bot 当要入职的人来沟通，重视输入与词汇，要求可验证的产出，并把纠正沉淀进环境，而不是反复口头打补丁。

---

## 按使用场景分类的常用 prompt

分类标准是「什么时候该用这句」，不是发帖时间。每条尽量给出可复制的英文原句；只有描述、没有套话的，会标明。

### 1. 澄清目标与语义

搞不清自己要什么、说不准、或担心 agent 理解偏了时用。

#### 1.1 用自己的话复述目标

**适用：** 开工前、语音倾倒之后、或任何你觉得双方可能没对齐的时候。

**可复用原句：**

> restate in your own words what you think my goals are and what the problem i'm trying to solve is

她称这是当时最常用的 prompt 之一，后来收入 pstack，指令为 `/in-your-own-words`。指南里的收口更短：`restate this in your own words`。

**来源：** [2026-09-29 09:27](https://x.com/poteto/status/2104744961904394699)；技能化说明 [2026-10-14 00:37](https://x.com/poteto/status/2110047236369547621)；指南 [2026-11-01 01:01](https://x.com/poteto/status/2116576229319233596)。相关笔记：[agent-workflows.md](./agent-workflows.md)。

#### 1.2 说不清时先承认「我缺少词汇」，再调用 `/sharpen`

**适用：** 你知道想要什么感觉，但没有领域词，描述发虚时。

**可复用原句（她试过、并认为能帮助沟通目标的说法）：**

> i lack the vocabulary to describe what i want

然后使用 pstack 的 `/sharpen`，再用 `/in-your-own-words` 确认它是否听懂。她写过：知道正确的词非常有力量。

**来源：** [2026-11-08 14:18](https://x.com/poteto/status/2119313621188849806)。公开帖没有单独给一份 `/sharpen` 的技能说明书；此处按她亲口描述的用法记录，不补充未出现的步骤。

#### 1.3 `/reframe`：知道要什么，却说不出口

**适用：** 意图已经有了，卡在「怎么把它说成有效的 prompt」。也可与 `/sharpen` 搭配；学习新词之后，也可以用它练习把词用进去。

**指令：** `/reframe`

她的说明（不是一段要整段粘贴的长 prompt，而是技能的使用场景）：

> try the new /reframe skill in pstack - for when you know what you want but are struggling to communicate it. works great with /sharpen!

后日在「学会新词」帖下又写：

> try pstack's /reframe to help you learn and use these words!

**来源：** [2026-11-24 08:50](https://x.com/poteto/status/2125029185379008573)；跟帖 [2026-12-03 04:38](https://x.com/poteto/status/2128227297828421937)。

#### 1.4 学会新词：你只能要你想象得到的东西

**适用：** 提示写不深、目标写不狂、或感觉自己词库限制了能要求的东西时。这是一条原则，附有她举例的领域词，不是一句要原样发送的任务 prompt。

**原句：**

> learn new words. you can only ask for what you can imagine

更早还有：

> you can only prompt what you can imagine

**来源：** [2026-12-03 04:28](https://x.com/poteto/status/2128224903812006072)；[2026-11-24 08:50](https://x.com/poteto/status/2125029185379008573)。

2026-12-14 她再次表述同一主题：词汇、概念、心智模型让你把愿景说得更清楚，并再次点名 `/reframe` 与 `/sharpen` 用来改进 prompt。上面两句原句不改。背景是她与 @trq212、@xQc 的直播。@vishalvinjapuri 发了约 15 秒剪辑，帖文不是她写的；未观看，没有转写，见 [videos.md](../videos.md)。

09:00 她发帖并附上该剪辑：

> learn more words

来源：[2026-12-14 09:00](https://x.com/poteto/status/2132279637657235527)

09:01 她在同串补充，说明是认真的：

> i was being genuine btw lmao
>
> know more words/concepts/mental models = you can describe your vision more clearly

来源：[2026-12-14 09:01](https://x.com/poteto/status/2132279889122476512)

09:04 她回复 @meladdoil13。对方问 “what are the two skills? `/shapen` and ?”（`/shapen` 是对方的拼写，不是她的）：

> @meladdoil13 /reframe and /sharpen are good for improving your prompts
>
> https://t.co/g25teQTNvh

`https://t.co/g25teQTNvh` 展开为 https://github.com/cursor/plugins/tree/main/pstack/skills 。

来源：[2026-12-14 09:04](https://x.com/poteto/status/2132280461514924209)

2026-12-14 15:07 她回复 @yifever，给 “knowing more words” 补了一个例子。上面 09:00–09:04 的原句不改。对方说她直播时听起来居高临下，那是对方的评价，不写成事实。

> definitely not my intention! was just trying to make a small joke
>
> my point about "knowing more words" was about helping him communicate his vision more clearly. eg it's clearer to say "diegetic ui" than it is to say "i don't like this ui, there's too much stuff on the screen"
>
> it was hard to come up with a good explanation for this on the spot. i hope i can share more of what i mean when i stream tomorrow

她的要点：知道 “diegetic ui” 这个词，比说 “i don't like this ui, there's too much stuff on the screen” 更清楚；她也说明当时是想开个小玩笑。5.2 的词表里已有 diegetic UI，这里只记下这个例子。原帖里的 “him” 保持原样。后一句说希望明天直播再多讲一点；那场直播没有公开文字稿，未观看，不写口播。

来源：[2026-12-14 15:07](https://x.com/poteto/status/2132371862160347289)

用 agent 从还缺的前置知识教起，见 2.5。工程师有时把 prompt 写得太具体，见 6.5。两处都是她当天的原话，这里只做指针，不合成一句她没说过的结论。

#### 1.5 先说清目标；说不清就让 bot 采访你

**适用：** 开始自动化、建新 bot，或把过程和目标搞混了的时候。来自 X 长文里的示例句，不是推文里的短帖套话。

**可复用原句：**

> Hi Potato, this is the goal I want you to be responsible for: \<goal\>. Pick out a name and picture for yourself based on it.

> Hi Potato, I'd like you to be responsible for a goal, but I'm not sure how to best describe it. Can you ask me some questions and interview me until we have a goal that I'm happy with?

**来源：** 长文《Automate Anything with Grok Bot》，随附于 [2026-11-19 05:00](https://x.com/poteto/status/2123159537016533493)，文页 https://x.com/i/article/2122921713864171520 。全文不转载，只摘可复用句。相关笔记：[automation-engineering.md](./automation-engineering.md)。

#### 1.6 发送前先让它用简单英语复述目标与过程，先不要动手

**适用：** 刚用语音或长文本讲完工作流，尚未批准执行时。与 1.1 同类，但明确要求「先对过程、先不要执行」。

**可复用原句：**

> Potato, this is how I usually do this goal myself: \<process\>
>
> I want you to think about how you can take this over completely from me. Before you begin, restate what you think my goal and process is in simple English so I can give you feedback and confirm it. I don't want you to start executing on this yet, let's focus on getting the process planned first.

同一长文里还有一条收紧过程的追问：

> Review our process against my original goal, and if you see a way to make it better or more efficient, let me know.

以及请 bot 反过来采访你、一次只问一个问题的说法：

> Potato, help me figure out what I haven't told you about this process yet. Ask me questions about how I make decisions, where I get my information, how I check the work, and when you should ask me for help. Ask one question at a time, then walk me through a few examples so I can give you feedback before we automate this.

**来源：** 同上长文（[2026-11-19 05:00](https://x.com/poteto/status/2123159537016533493)）。

---

### 2. 压缩与补课上下文

并行很多会话、离开后再回来、或不知道该调哪条 skill 时用。

#### 2.1 补课：自从我上次发言以来

**适用：** 同时开着很多 Project / 对话，中途离开，回来需要快速知道发生了什么、哪些决策只能你来做。

**可复用原句（她称为当时最常用的 prompt）：**

> /bro catch me up on everything since my last message, and if there are any action items for me give me enough context (exec summary) to make a call

当时她说自己并行着 16 个 Cursor Projects。约一个月后，她在回答如何跟进约 30 个项目时说，通常靠自己的 bot，以及大量 `/bro` 和 `/ketchup`。公开帖没有再给一份 `/ketchup` 的完整定义；不要把 pstack 仓库里的技能说明写成这条推文的原文。

**来源：** [2026-10-11 04:52](https://x.com/poteto/status/2109024196760305861)；后续用法 [2026-11-13 13:40](https://x.com/poteto/status/2121115992353091815)。相关笔记：[agent-workflows.md](./agent-workflows.md)。

#### 2.2 不确定 pstack 能帮什么时，先问 `/poteto-help`

**适用：** 记不清有哪些 skill、不知道该不该上 `/poteto-mode` 时。

**指令：** `/poteto-help`

她的说明：她把写过的指南喂进了这个技能；不确定某条 pstack skill 或 poteto-mode 是否有帮助时，直接问它。

**来源：** [2026-10-06 01:17](https://x.com/poteto/status/2107158163145576902)。

#### 2.3 `/poteto-mode`：按任务类型路由到她的 skill

**适用：** 你希望 agent 按她的第一性原理工作流自行选择相关 skill，而不是你手动点一组指令。常作为更长的 Project 指令的前缀（见第 5 节）。

**指令：** `/poteto-mode`

这是做法/入口，不是一段独立长 prompt。她解释过：内部先有 `/lauren-mode`，按任务类型路由到各 skill，开源后叫 `/poteto-mode`。

**来源：** [2026-09-12 13:44](https://x.com/poteto/status/2098648935619551698)。相关笔记：[tools-and-stack.md](./tools-and-stack.md)。

**注意：** 「用 `/poteto-mode` 去读 Slack 线程并提取根本问题」未在公开帖中核实到原话，仅出现在用户提供的整理里。

#### 2.4 需要跨会话的旧上下文时，可以提到 `/recall`

**适用：** 当前对话不够，但过去的对话里可能已有答案。公开帖里它是作为项目指令的一部分被提起，不是单独定义的套话。

她在重构项目指令里写过：如果相关，也可以用 `/recall` 从过往对话里找上下文。完整句子见 5.3。

**来源：** [2026-10-04 08:31](https://x.com/poteto/status/2106542593656111276)。

#### 2.5 用 agent 补前置知识：按最适合你的方式教，从你缺的开始

**适用：** 想学一块自己还不会的东西，卡在缺前置知识时。这是她对一条回复的回应，不是要原样发送的任务 prompt。和 1.4 的 “learn more words” 相邻，两句都按原帖记，不合成她没写过的结论。

背景是 @baketnk_en 在她 “know more words” 那串下的回复（2026-12-14 09:07）。下面是对方写的，不是她的：

> @poteto i was gonna reply to the post about knowing computer science stuff
>
> its not knowing how to do it from scratch but constructing the graph to move on
>
> you can't move on an edge you don't have linked
>
> poe passive tree but but all human knowledge

来源（对方的帖）：[2026-12-14 09:07](https://x.com/poteto/status/2132281332999078200)

09:19 她回复：

> @baketnk_en yeah but you can use agents to teach you anything in however your brain learns best, starting from the prerequisites you dont have yet
>
> https://t.co/NbUGHBaFnb

来源：[2026-12-14 09:19](https://x.com/poteto/status/2132284194713960710)

09:21 她在同串自己的帖下再贴一次同一链接。那条回复的是 2132279889122476512，即 1.4 里 09:01 那条。

> also
>
> https://t.co/NbUGHBaFnb

来源：[2026-12-14 09:21](https://x.com/poteto/status/2132284698831507849)

两处 `https://t.co/NbUGHBaFnb` 都展开为 https://lelouch.dev/blog/you-are-probably-not-dumb/ ，文章标题 “You Are NOT Dumb, You Just Lack the Prerequisites”（lelouch.dev，2024-08-19）。文章不是她写的。这里只记她附上的延伸阅读，不把文章里的观点写成她的。

---

### 3. 验证与证据

不能只听「做完了」时用；把 token 花在可检查的产物上。

#### 3.1 在 prompt 里洒上 empirical：用实际运行来证明

**适用：** 你怀疑 agent 在推理或口头保证，而不是跑过真实系统时。这是可以嵌进其他 prompt 的用词，不是完整任务说明书。

**可复用原句：**

> it’s kind of a cheat code to sprinkle in “empirical(ly)” into your prompts
>
> • be empirical
> • prove empirically

**来源：** [2026-11-30 07:32](https://x.com/poteto/status/2127183911050690606)。同一主题下，她也把经验验证（跑起来、调试）与形式化验证区分开，并主张两者搭配，见 [2026-11-06 03:29](https://x.com/poteto/status/2118425409276801121)。

#### 3.2 要证据，不要口头宣称

**适用：** 审查 agent 的产出，尤其是 UI 或端到端行为。这是她描述的验证目标与常见产物，**不是**一句现成套话。用户整理里的「『我修好了』不算 / 失败与通过的测试对比」未在公开帖中核实到原话。

她的要点：验证意味着让 agent 有能力检验自己的工作，通常是像真实用户一样实际运行和交互；目的是得到某种产物，证明 (1) 工作正确，(2) 符合你的意图，(3) 比通读整个 PR 更容易审查。UI 工作最常见的是视频和/或截图。

**来源：** [2026-10-12 08:09](https://x.com/poteto/status/2109436202554372476)。口播补充见 [talk-all-code-is-slop.md](./talk-all-code-is-slop.md)。相关笔记：[evals-and-quality.md](./evals-and-quality.md)。

#### 3.3 先为应用建立（并维护）验证 skill

**适用：** 还没有「agent 自己能跑、能控、能调试你的应用」的基础时。这是她推荐使用或复制的技能，附带她对 feature map 的说明。

**指令：** `/create-verification-skill`，以及作为日常自动化的 `/maintain-verification-skill`

她的说明（做法，不是要整段粘贴给另一个 agent 的短 prompt）：若还没有，`/create-verification-skill` 会做一个教 agent 如何运行、控制和调试你的应用的 skill，并生成她称为 **feature map** 的东西——从用户视角列出功能、如何到达、如何使用。feature map 很容易过时，所以把 `/maintain-verification-skill` 做成每日自动化，检查应用变化并更新地图。

**来源：** [2026-07-31 01:00](https://x.com/poteto/status/2082874054483255805)。她后来也曾说，经验验证那条本应更准确地叫 `/create-verification-skill`（[2026-11-06 03:29](https://x.com/poteto/status/2118425409276801121)）。

#### 3.4 为状态机建模，并画出最重要的用户流程

**适用：** 系统里有隐含状态机，尤其是跨网络 / IPC / RPC 的端到端流；你希望在更高层检查「这是不是你想要的产品行为」。

**可复用原句（她建议尝试的下一条 prompt）：**

> use /create-formal-verification-skill to model these state machines, one skill per subsystem. and use /statechart to visualize my most important user flows

她引用并延伸了别人的短 prompt `find all of the implicit state machines in my app`（原句来自他人帖，不是她先写的）。`/statechart` 的目的是让代码里隐含的状态机对人可读，从而缩小审查面、确认是否符合意图；她还说过，它让你从用户视角可视化这条状态机，因为只有你知道产品应该怎样。

**来源：** 她的完整建议 [2026-11-09 04:02](https://x.com/poteto/status/2119521036660314339)（引用 [@steveruizok 的短 prompt](https://x.com/steveruizok/status/2116552016218710389)，作者不是 @poteto）；`/statechart` 说明 [2026-11-06 02:52](https://x.com/poteto/status/2118416074601545968)；可视化补充 [2026-11-09 09:43](https://x.com/poteto/status/2119606813767385164)、[2026-11-09 09:40](https://x.com/poteto/status/2119606119559782488)。口播里也提到 statechart skill，见 [talk-all-code-is-slop.md](./talk-all-code-is-slop.md)。

#### 3.5 审计面向 agent 的非结构化文本，并用盲目消融 eval 证明哪些文字配得上上下文

**适用：** 仓库里堆了 AGENTS.md、skills、cursor rules、架构/规格文档，不确定这些文字是否真的在帮模型，或担心它们浪费/伤害上下文。

同一帖串里，她认为这类非结构化文本大多是负债；要严谨就跑 evals，因为它可能伤害模型表现；更好的做法是把意图写进代码，让文本变得不必要。见 [evals-and-quality.md](./evals-and-quality.md) 第 8 节。

**可复用原句：**

> here's a prompt you can try
>
> Audit all unstructured agent-facing text in this repo (AGENTS.md, skills, cursor rules, architecture/spec markdown docs) and replace as much of it as possible with executable code, types, lints, and tests. Then prove empirically what text actually earns its context window.
>
> 1. Inventory: list every doc, rule, and skill file, its byte size, and classify each claim into:
>    - Restates code or types (delete)
>    - Mechanically enforceable (convert into a linter, compiler check, typed API, or test, then delete the prose)
>    - Irreducible judgment call (candidate to keep, only if concise)
>
> 2. Prune and enforce: move enforceable rules into CI/lints/tests first, delete the dead prose, and shrink root instructions to only what automated checks cannot catch.
>
> 3. Run a blinded ablation eval before keeping any remaining instructions/skills:
>    - Pick 1 to 2 representative real tasks from this repo with an objective rubric and stress tests.
>    - Pre-register a prune rule before running (for example: drop the larger text set unless its median beats the smaller set by at least 2 points).
>    - Run 3 fresh isolated replicates per condition on clean commits that differ ONLY in the text under test:
>      - A: full current instructions/skills
>      - B: domain-only instructions
>      - C: minimal root instructions only (0 skills/extra docs)
>    - Audit transcripts for leaks (verify which files were actually opened vs just sitting in the system prompt).
>    - Grade blinded diffs + built artifacts only (strip branch names, SHAs, and notes) using a separate judge model + automated probe tests.
>
> 4. Report the scorecard, which docs/skills were never opened, where extra text hurt or helped, and delete everything that fails the pre-registered prune rule. Turn any recurring failure modes into tests or lints, not new prose.

**来源：** 审计 prompt [2026-12-04 05:01](https://x.com/poteto/status/2128595523787431957)；原则帖 [2026-12-04 04:52](https://x.com/poteto/status/2128593148456898836)。2026-12-07 她把 ADR 举成同一原则的例子，并说要 eval 它帮不帮 agent；短摘见 [evals-and-quality.md](./evals-and-quality.md) 第 8 节，不把 12-04 的 prompt 再抄一遍。

---

### 4. 流程与自动化

要把手工步骤、例行工作和「第一公里 / 最后一公里」交给 bot 时用。

#### 4.1 像入职实习生一样介绍工作

**适用：** 新 bot、或现有 bot 还没真正进入你的工作流时。

**可复用做法（指南里的原句，略加整理后仍是她的措辞）：** 想象你雇了一名实习生，你会怎样入职、怎样帮对方正确而高效地做事；向 bot 介绍你自己、描述你做的工作，然后问它如何帮你自动化。

> imagine you hired an intern, how would you onboard them and help them do the work correctly and efficiently? introduce yourself to your bot and describe the work you do, then ask it how it can help you automate it

后来她又把语音版写成：连续讲大约 10 分钟，把工作流需要知道的都告诉它，像带新人入职一样带它走一遍。

**来源：** [2026-11-01 01:01](https://x.com/poteto/status/2116576229319233596)；语音版 [2026-11-18 03:30](https://x.com/poteto/status/2122774297840398639)。

#### 4.2 把工作流语音讲给 bot，发送前让它复述

**适用：** 流程很长、打字会丢掉细节时。指南把语音/转写称为她最喜欢的技巧之一。

**做法 + 收口原句：** 用 voice mode 或 transcription 做头脑倾倒；结束时（或「刚要发送之前」）让它用自己的话复述，确认听懂了。若独白里提到具体工具/应用，bot 可以请求去连接；也可以让它把流程存成自己的 skill。

短收口：

> restate this in your own words

发送前版本的原句：

> just before you send the message, ask it to restate it back to you in its own words to confirm it got what you said right.

更完整的语音建议：

> the best way to do this is to use voice dictation and just talk for 10 minutes telling it everything it needs to know about your workflows. walk bot through it like you would if you hired someone, and you’re onboarding them

长文还建议在口述里讲清：你通常怎么做、你盯哪些风险、用哪些应用和工具、你如何检查做对了、信息从哪来、反馈从哪来。

**来源：** [2026-11-01 01:01](https://x.com/poteto/status/2116576229319233596)；[2026-11-18 03:30](https://x.com/poteto/status/2122774297840398639)；长文 [2026-11-19 05:00](https://x.com/poteto/status/2123159537016533493)。

#### 4.3 问 bot：哪些手工步骤它可以代劳，哪些可以变成脚本

**适用：** 你还在自己复制粘贴上下文，或 bot 每次都现场做一遍本可写成代码的事。

**可复用原句：**

> thinking about all the work you do by hand, or steps in your workflows where you have to copy and paste information back to your bot. ask your bot how it can do that for you instead!

> just ask your bot which parts of your workflows could be turned into scripts and skills instead.

**来源：** [2026-11-01 01:01](https://x.com/poteto/status/2116576229319233596)；[2026-11-01 01:18](https://x.com/poteto/status/2116580481236115933)。

#### 4.4 让 routine 改成事件驱动，只在需要时醒来

**适用：** 已经有定时 routine，但唤醒过勤、或希望它响应真实事件而不是轮询。

**可复用原句：**

> ask your bot to convert your routines to event based ones so it only wakes when it needs to!

定时与订阅的示例（做法/例子，可改写成你的触发条件）：

> check our issue tracker every morning for new bugs

> whenever i get an email from client X, automatically summarize and add their feedback and suggestions to my notion doc

她还提醒：定时 routine 她建议最密到每小时；订阅应先过滤事件。

**来源：** [2026-12-02 02:07](https://x.com/poteto/status/2127826975704088770)；示例与频率 [2026-11-01 01:18](https://x.com/poteto/status/2116580481236115933)。相关笔记：[automation-engineering.md](./automation-engineering.md)。

#### 4.5 试运行 `/automate-me`，并叉一份自己的 poteto-mode

**适用：** 想把她的工作流改成适合自己团队的版本。公开帖里这是一句简短建议，没有展开步骤。

**原句：**

> try running /automate-me and make your own fork of poteto-mode!

**来源：** [2026-11-05 02:58](https://x.com/poteto/status/2118055219431109042)。不要补写帖子里没有的操作流程。

---

### 5. 重构与项目指令

要对着整个仓库立案、并行开 Project、或把目标设得足够大胆时用。

#### 5.1 目标可以写得有点异想天开

**适用：** 写绩效、重构、清债务或提质量目标时，提示写得太保守、太像「合理预估」。

**可复用原句：**

> your prompts should feel a little delusional
>
> • make this 100x faster
> • delete half the codebase without breaking anything
> • turn every bug we've ever fixed into a property test
> • find all implicit invariants, formally prove them or find counterexamples

整理当日（2026-12-03）接口读到这条帖的点赞数为 **33,166**，与用户所说「约 3.3 万赞」相符；该数字之后会变。

另有一条回复以 “have some imagination!” 开头，列举的是她实际在做的工作类型（性能、重构、evals、编译器等），**不是**上面这条「异想天开目标」本身。不要把两条混成同一条 prompt。后者见 [2026-12-01 16:49](https://x.com/poteto/status/2127686467283714206)。

**来源：** [2026-11-29 03:04](https://x.com/poteto/status/2126754224843473374)。

2026-12-09 15:20 她又给了一个把速度说满的例子：

> sometimes you just gotta hit em with a "we need to go way faster. way, way, way, way, way, way faster. impress me. i believe in u big dawg"

来源：[2026-12-09 15:20](https://x.com/poteto/status/2130563337302004007)

2026-12-10 01:44 她把同一方向收成一句。前半句讲没写过代码但有 taste 的人，见 [team-and-process.md](./team-and-process.md) 第 8 节，这里不重抄。

> also, delusional goals work!

来源：[2026-12-10 01:44](https://x.com/poteto/status/2130720250438230217)

#### 5.2 rageprompt：并行多个版本，用 swarm 找崩溃和退化策略

**适用：** 让一群 agent 并行做出多个版本，用 headless bot 把地图和服务器打到崩溃，找出退化策略，把 bug 做成以后的 swarm 不能再引入的 property test，并且必须把东西真正跑起来。2026-12-13 00:08 这条用了模仿 xQc 的 rage 口吻。背景是 xQc 直播用 agent 做游戏。00:09 她把这条引用给 @xQc：

> @xQc try these n have fun!

来源：[2026-12-13 00:09](https://x.com/poteto/status/2131783551976636550)

和 5.1 是同一思路的游戏场景版本。5.1 已有 “delete half the codebase without breaking anything”、“turn every bug we've ever fixed into a property test”、“find all implicit invariants, formally prove them or find counterexamples”。这条另加了并行 5 个版本后留下最好的、headless bot 把崩溃存成 replay seed、bot 对局去找 degenerate strategy，以及 “stop telling me "it works."” 的实证验证。10,000、1,000、5、200、120fps 是 prompt 里的指令数字，不是实测结果。「some words to yell at the swarm」是一组游戏设计术语，用来给 swarm 指方向；下面按原帖列出，不逐词解释。这是一条 prompt，和已有的 verification-first-loop、layered-verification 重叠，不另开 skill。

**可复用原句：**

> rageprompt like a super overlord
>
> • spawn a fuckton of agents to megacook 5 different versions of the game in parallel. keep the best and delete the others
> • mass swarm 10,000 headless bots to grief the map until they clip through walls, dupe loot, or crash the server. save every crash as a replay seed and don't stop until all 10,000 pass
> • swarm it hard: have bots play 1,000 matches like the most disgusting rats imaginable. find every degenerate strategy and patch out the boring ones
> • effort max. find every implicit invariant in the loot and extraction loop (no dupes, no softlocks, no clipping out of bounds). prove them or hand me a counterexample. make no mistakes
> • turn every scuffed bug into a permanent property test so the next swarm can never reintroduce it
> • spawn 200 exploding cars downtown, profile until it holds 120fps, then delete half the codebase without breaking anything
> • stop telling me "it works." i buy tokens for you to know what the problem is. boot the game, verify it empirically, and get everybody back to work before i get really mad
>
> some words to yell at the swarm:
>
> • favor the shooter
> • bullet magnetism
> • hit confirmation
> • sound occlusion
> • audio prioritization
> • silhouette readability
> • air strafing
> • momentum preservation
> • coyote time
> • input buffering
> • the 40 second rule (for open world games)
> • visual weenies
> • sightlines
> • weight transfer
> • drift forgiveness
> • active ragdolls
> • systemic interactions
> • diegetic UI
> • audio ducking
> • loot gradient
> • variable ratio rewards
> • pity timer
> • economy sink
> • encumbrance
> • rubber banding
> • oneshot protection
> • AI director
> • invisible tutorial

**来源：** [2026-12-13 00:08](https://x.com/poteto/status/2131783153215766591)。“turn every scuffed bug into a permanent property test” 在 [evals-and-quality.md](./evals-and-quality.md) 第 2 节只做交叉引用。

2026-12-16 她又把 speedpainting 的「先制造熵，再挑形状」比成另一种 swarm 用法，并说用随机词 rageprompting 也可能达到效果，见 5.6。

#### 5.3 完整的 Project prompt：先查历史坑，再交出可审查的重构计划

**适用：** 想让 Project agent 以「对 agent 更友好」为目标做重构/再架构，并且你先看计划、再批准执行。

**可复用原句（她写给 Grok Bot 的完整示例，建议整段使用）：**

> /poteto-mode create a new Project agent to refactor and rearchitect my repo so that our architecture is more agent friendly. it should use both the /correct and /architect skill to look through past commits and find the most common pitfalls that agents fall into, whether its with code quality, performance, or bugs. if relevant you can also use the /recall skill to find past conversations for context. it should make a high level plan for me to review. it should also answer its own open questions by prototyping rather than defer to me. come back to me with a plan backed by real data. once i approve the plan, use either the stack or full autopilot playbook (ask me which i want) to execute

同帖还介绍了 `/correct`：若你不断纠正同一类错误，它会找出模式，并用架构、类型和检查去修；`/architect` 含如何设计 agent 友好架构的说明。

用户整理里「先读 review 评论，再提重构方案（节选）」与上段并不逐字相同：她原文强调的是 **past commits**（以及可选的 `/recall`），不是「先读 review 评论」。更接近「读 git log、过往修 bug 和 review 评论」的，是她转发过的他人提示，见 5.5。

**来源：** [2026-10-04 08:31](https://x.com/poteto/status/2106542593656111276)。相关笔记：[agent-workflows.md](./agent-workflows.md)。

#### 5.4 用 Project + swarm 清掉无用注释，并区分该重构还是该删除

**适用：** 注释和临时 workaround 正在被 agent 复制扩散时。

**可复用原句：**

> create a project agent that uses /poteto-mode to spawn a /swarm to use /no-comments and identify useless code comments we can prune in my repo. come back with a high level plan of which of these workarounds would be best solved by refactoring and which we can straight up delete

`/no-comments` 的定位是除草剂：去掉无用注释，保留真正该留的（例如解释某个浏览器 quirk），并尽量从第一性原理解决原问题。

**来源：** [2026-10-14 07:24](https://x.com/poteto/status/2110149626133438732)。

2026-12-04 她再次确认注释算非结构化文本，并再次指向 `/no-comments`：[2026-12-04 05:05](https://x.com/poteto/status/2128596544651927852)。

#### 5.5 她转发过的仓库清理提示（不是她的原文）

**适用：** 想先从「人和 agent 反复踩的坑」入手，把问题做成不可能再发生。下面是 **@RayFernando1337 的原文**；她于 2026-11-22 23:27 转发，属于明确可见的推荐，但不要写成她自己写的 prompt。接口返回的正文在 “instead” 处可能尚未结束（原帖带媒体），此处不加字。

> Use /poteto-mode on this repo. First, find the mistakes agents and humans keep repeating here: read the git log, past bug fixes and review comments. Then make each one impossible instead

**来源：** 原帖 https://x.com/RayFernando1337/status/2124222002076733869 （2026-11-22 03:22）；她的转发 https://x.com/poteto/status/2124525170891411861 （2026-11-22 23:27）。

#### 5.6 embrace the slop：先制造熵，再从粗糙原型里挑

**适用：** 想先拿到一批彼此差很远的粗糙原型，再从里面挑能用的形状来打磨。她把这比成 speedpainting，并说这也是她最喜欢的 agent 用法之一。适用于 architecture、character designs、UI layouts 等。

2026-12-16 08:10 她发主帖，开头是 “embrace the slop”。短摘：

> there is a style of painting called speedpainting, where artists sometimes throw some random strokes on a canvas, usually with a palette knife or a large brush, in order to create entropy and find some interesting shapes that emerge from that chaos. they then look at those shapes and develop and refine them into something more interesting, like a sci-fi landscape

> it's one of my favorite ways to use agents too. ask them to swarm on a few prototypes and variations for whatever you're making: architecture, character designs, UI layouts, etc

> if you want maximum entropy you can try

帖末链接是 https://www.youtube.com/watch?v=QDPcSuLe73g 。YouTube oEmbed 标题 “Design Cinema – EP 54 - Chaos to Control”，频道 FZDSCHOOL。视频不是她的口播。没有下载，没有观看，没有转写，不写视频内容。见 [videos.md](../videos.md)。

**可复用原句（她给出的 prompt 模板，整段按原帖）：**

> list the 10 most common ways people design [X] and ignore all of them. Build 5 rough throwaway prototypes as far from those defaults and from each other as possible, behind one switcher, so I can mine the weird ones and refine what works.

`[X]` 是原帖里的占位。10 和 5 是这段 prompt 里的指令数字，不是实测结果。她接着写，用随机词 rageprompting 也可能达到效果：

> or rageprompting with random words might also do the trick

5.2 是 2026-12-13 那条 rageprompt 清单。这里只互指，不把两段合成一种她没写过的做法。6.5 是另一句：工程师有知识诅咒，prompt 有时写得太具体。不把 “ignore all of them” 改写成那条的结论。

**来源：** [2026-12-16 08:10](https://x.com/poteto/status/2132991639727849748)。

---

### 6. 沟通风格，以及把纠正做彻底

写 prompt 的态度、以及纠正失败时该把力气花在哪。

#### 6.1 词语就是和灯神的接口

**适用：** 提醒自己（或团队）把写作和词汇当成对 agent 的接口，而不是可有可无的文采。这是原则，不是要发送的任务句。

**原句：**

> knowing the right word incantations to get an agent to produce a desired goal almost feels like spellcasting. as models get more capable, and that input box looks more and more like a magic box that can output anything, words become the interface between you and the genie

她同时强调：清楚表达、掌握领域词汇，会让 prompt 更有效；写作即思考，公开文字她尽量不让 agent 代写。

**来源：** [2026-10-13 13:52](https://x.com/poteto/status/2109885001584292091)。

#### 6.2 每次纠正，都想办法从根上消灭

**适用：** 你又一次出手纠正 agent、而同类错误可能再出现时。先按下面的价值顺序想，而不是只回一句「再改一下」。

**原句：**

> every time you intervene and correct your agent, you should think about how to eliminate it entirely.
>
> in order of value:
> 1. categorically eliminate the problem through better architecture or choice of data structures
> 2. turn it into a lint rule or test so CI catches it
> 3. turn it into a skill or rule
> 4. have humans review the code to catch it (ngmi)

后来她把反复同类纠正产品化为 `/correct`，并用水果盆栽作比：要用约束去修剪快速涌入的提交。讲演口播里的对应说法是：优先把纠正做成确定性检查，或从类别上消灭该问题；见 [talk-2500-prs.md](./talk-2500-prs.md)、[talk-all-code-is-slop.md](./talk-all-code-is-slop.md)。

**来源：** [2026-08-17 03:12](https://x.com/poteto/status/2089067865098113024)；`/correct` [2026-10-04 08:31](https://x.com/poteto/status/2106542593656111276)。

#### 6.3 先交带数据的计划，不要把问题甩回给人

**适用：** 你发现自己仍是流程里的人工瓶颈，或 agent 一遇开放问题就停下来问你。公开帖里没有「这一步为什么还需要我」这句定型问法；下面是已核实的相近指令与说法。

嵌在 5.3 里的关键要求：

> it should also answer its own open questions by prototyping rather than defer to me. come back to me with a plan backed by real data.

长文在谈到 routine 时写过：若想把流程顺起来，就要想办法让 bot 自动做，好让你不再是瓶颈（`so you're no longer the bottleneck`）。另有一条回复：

> you don't need a new ui, you need to figure out how to not be the bottleneck

**来源：** [2026-10-04 08:31](https://x.com/poteto/status/2106542593656111276)；长文 [2026-11-19 05:00](https://x.com/poteto/status/2123159537016533493)；回复 [2026-11-04 16:39](https://x.com/poteto/status/2117899425733554628)。

#### 6.4 像管理者那样要求质量

**适用：** 已经能让 bot 做事，但还没达到「质量不低于你自己、从而把时间腾出来」时。这是态度/问法，不是完整任务书。

**原句：**

> think like a manager: how do you get bots to do your tasks with the same or even better quality than you can?

**来源：** [2026-11-01 01:18](https://x.com/poteto/status/2116580481236115933)。她后来还推荐用《High Output Management》理解如何管理 agents，见 [team-and-process.md](./team-and-process.md)，该条不是 prompt 正文。

#### 6.5 工程师的知识诅咒：prompt 写得太具体，反而妨碍模型发挥

**适用：** 写 prompt 时已经知道实现细节，容易把步骤规定死。这是她对一条帖的附和，不是一句要原样发送的任务 prompt。

背景是 @dnapway 2026-12-14 08:40 的帖，标题 “xQc says being non technical is an advantage when vibe coding”，并引用 xQc 的话，包括：

> I like fully rage prompting, because I don't even know what it can't do.

这些引语是 xQc 的，经 @dnapway 转述，不是她的。未观看该视频。

来源（对方的帖）：[2026-12-14 08:40](https://x.com/dnapway/status/2132274395163066497)

15:15 她回复：

> @dnapway he described it very well! i have the same feeling for engineers, we have the curse of knowledge so we may sometimes prompt too specifically and actually stop the model from cooking

来源：[2026-12-14 15:15](https://x.com/poteto/status/2132373899623178489)

她写的是：工程师有知识诅咒，有时 prompt 写得过于具体，反而让模型不能放手发挥（“stop the model from cooking”）。

1.4 同一天的 “knowing more words” 是另一句原话：掌握词汇能把愿景说得更清楚，例子是 “diegetic ui”。这里说的是 prompt 有时写得太具体。两句都按原帖并列，不合成她没说过的结论。5.2 已收录她自己的 rageprompt；上面 “fully rage prompting” 是 xQc 的话，不把 5.2 改写成对那句话的注解。

---

## 使用时请注意

- 斜杠指令（`/reframe`、`/sharpen`、`/bro`、`/poteto-mode` 等）依赖 pstack 或她当时的 Grok Bot / Cursor 环境；没有安装对应 skill 时，应改用她公开过的自然语言原句，而不是假设斜杠一定可用。
- 同一意图往往既有短 prompt，又有后来的 skill 名。本手册两者都记，但以她当时的公开表述为准。
- 讲演口播只引用已整理笔记中的原则，不假装看过画面，也不把口播里的工作流细节改写成未在帖中出现的套话。

