# 讲演笔记：如何把大量 PR 做到生产

Lauren（@poteto，开场自称 Potato）为伦敦 Cursor Compile 准备的约 38 分钟讲演。因要直播 Grok Bot Galaxy 未能到场，2026-09-21 免费发在 X，并建议 2 倍速观看。

- 原帖：[here's how i shipped 2,500 PRs last month to production](https://x.com/poteto/status/2102050467505430555)（2026-09-21 23:01，Asia/Shanghai，UTC+8）
- 本地文件：`videos/2026-09-21-shipped-2500-prs-720p.mp4`（约 38 分 02 秒；**未纳入 git**）

本篇根据该公开成片的**本地音频转写**整理（faster-whisper `small.en`），**不是**画面或幻灯片的逐镜分析。转写会有识别误差；摘录里已把明显误识别改回通行写法（如 Grok Bot、Dune、lint、Bugbot、heap snapshot、hill climb）。数字以口播为准。

关于数量：口播说的是「上个月向生产合入了 **2,000** 个 PR」；原帖标题写的是 2,500。后一场 AIE 演讲（约两个月后）口播变成「上个月 3,000」，并给出团队合计数字，见 [talk-all-code-is-slop.md](./talk-all-code-is-slop.md)。这些数字属于不同时间窗口，不要混成一个指标。

## 一句话

先把环境做成可以信任的，再去并行；不要在还不信任产出时硬开 100 个 agent。信任来自代码库、静态分析、rules / Bugbot / skills，以及能让 agent 自己验证工作的 skill——不是先追求「软件工厂」这个词。

## 论题：信任，以及为什么更像米其林厨房

她能把大量 PR 合到生产，靠的是信任：即使自己不在场，也相信 agent 能交出高质量工作。核心论点是：把 agent 的环境搭得足够好，就会得到类似个人或团队「软件工厂」的产出速度。但她不喜欢这个词，更喜欢 **Michelin kitchen（米其林厨房）**：这不是装配线上的批量生产，产品工作仍有创造性，甚至是某种艺术。Agent 不再亲手「烹制」每个零部件，人仍然要对成品负责，并布置厨房——厨师和副厨怎么排、设备与训练如何、洗碗工和厨师的比例，都会影响端上桌的菜。

> if you set up your environment for your agents really, really well, you can end up with something that looks more like a personal or even team software factory

（约 00:34。）

## 故事：从手工做性能，到验证型 skill

约六个月前她加入 Cursor（当时尚未并入 SpaceX AI），手里没有现成的 agent skill，产品与代码库都是新的。当时 Cursor 在做 IDE 的替代品——新的 agents 窗口，且性能问题不少；因她此前在 React 团队待过，经理请她帮忙。

PR 合入速度很快，像一堵不断增高的墙，她无法判断应用性能有没有在退化。早期大量时间花在 Chrome DevTools 里看性能、录 trace、拍 heap snapshot，极其手工。手工到后来她开始想：我们明明有 agent，我在干什么？于是开始做**验证型 skill**：让 agent 自己跑应用、录 trace、读懂 trace、找热点，并自动 hill climb 把性能做上去。

她说自己从未把「每月 2,000 个 PR」当作目标。这些 skill、工具和代码库改造，最后都指向信任：她是瓶颈，必须把工程师的知识传给 agent 团队，才不会事事卡在自己这里。

## 最难的一段：卡在 1 到 5 个 agent

起步阶段往往是 1 个，或 1 到 5 个 agent：每个对话都要盯着，不断纠偏；人不在，事情就不发生，或 agent 做错。她认为这是最难走出来的阶段，因为出路并不总是清楚。之所以没法从这档扩到大约 100 个，是因为还不信任产出。没有信任就硬开 100 个 subagent 或 cloud agent，得到的会是大量低质量 PR、回归和被发上线的 bug，谁都不会满意。

## 验证有层次：从 Control Glass 到形式化方法

对她来说，起点就是加入 Cursor 做性能时意识到需要验证。验证是有层次的：

- **较低的一端：** 验证型 skill。教 agent 如何运行应用，使用 Chrome DevTools Protocol（或你们的调试协议），如何调试、录性能 trace、拍 heap snapshot。
- **很难、仍是开放问题的一端：** 更形式化的验证。用形式化方法，或 Lean、TLA+ 这类语言，检查业务逻辑不变量始终成立，并形式化地确认应用总处于正确状态。她说即便做不了形式化方法（真正能用的人很少），只靠验证型 skill 也能走得很远。

她为 Cursor agents 窗口做的第一个 skill 叫 **Control Glass**：通过 Chrome DevTools Protocol 教 agent 跑应用、录 trace。迭代之后，这类控制/验证 skill 通常有两部分：

1. **CLI：** 放在 skill 目录里，让 agent 可复现地运行应用、收集 trace 和实证（功能可用、性能达标），而不是每次临时写脚本、会话之间还不一样。CLI 本身要认真投入，才能覆盖不同用例。
2. **Feature map（功能地图）：** 她用的叫法。灵感接近站点地图，是一种「物化的记忆」：应用有哪些功能、用户如何到达（快捷键、要点哪个 DOM）、各功能做什么。它存在 skill 目录里，并有自动化流程维护。起因是 Slack 上常出现很模糊的截图加三个问号，agent 能把应用跑起来，却只能猜用户在指什么。

CLI 和功能地图合在一起之后，agent 既能可复现地操控应用，也能理解内外部用户的需求。这类 skill 几乎成了团队的关键基础设施，需要持续维护。让 agent 验证自己的工作，对建立信任非常有用。

## 正确性之外：用 skill 教它像工程师那样工作

验证解决的主要是**正确性**：功能是不是做了你想要的事（例如结账按钮是否真的结了账），并能给出经验证据。它不太能说明性能或代码质量。这时需要另一类 skill：教 agent 像真正的软件工程师那样工作。她做了插件 **pstack**（本场不展开），里面是她多年做调试、功能开发、原型等任务时用过的工作流，有一批 playbook 和 skill，教 agent 按你想要的方式写代码。资深工程师可以一起建团队共享的 skill 仓库。把这些与验证型 skill 结合，agent 就既能证明「对」，也能证明「好」，并能收集真实性能指标、统计和遥测。

## 架构要对 agent 友好

她几乎想说：如果真的相信未来代码都会由 agent 来写，**把架构重构成对 agent 友好，是一个工程团队能做的最重要的事之一**——让代码库默认就做对的事。

## 纠正 agent 时的五个层级

她把建立信任的环节排成一条连续光谱，列了五个点（越往下越硬、越值得优先投入）：

1. **代码库：** 最好的记忆形式。Agent 爱延实现有模式；这和 LLM 更倾向于使用上下文窗口里已有内容有关，而它读过、打开过的文件就在窗口里。Agent 不会在每个 PR 里都帮你重构，多半是看现有的再往下延伸。
2. **静态分析：** linter、编译器诊断、CI。把反复出现的错误写成 lint 规则；更好的做法是重构，让那个错误**从类别上不可能发生**。
3. **Rules、Bugbot、skills：** 开始从硬约束进入引导。多数时候会被用到，但 agent 可能忘了读某条规则，操纵它的人也可能忽略它们，因此不如前两层好强制执行，但对环境仍然重要。
4. **风格指南：** 基本上只能靠人在 code review 里执行（当然也可以写进 rules / Bugbot / skills）。若不往前四层沉淀，评审里就会出现明显缺口：人得逐行看改动、还得记得留言。以现在的 PR 速度，这不可能。她明确不建议只靠风格指南。风格指南或人工评审意见，适合用来发现「还缺什么」，真正该投入的是前四项。

> whenever you correct your agent, you find that they just keep making the same mistake. You can add those as lint rules, or even better, you can refactor your code base so that the mistake that the agent is making becomes categorically impossible.

（约 16:48。）

## Dune：让捷径正好是正确的路

在 Grok Bot 代码库里，他们投入做了名为 **Dune** 的 agent 友好框架。灵感来自 Cursor agent 窗口的性能问题。落地的核心原则是：**agent 喜欢走捷径**。那能否设计一个框架，让最容易走的路恰好就是正确的路？这样的代码库对人可能很烦，因为能做和不能做都被卡死；但对上下文很少的 agent 却是好环境。以后往代码库里贡献的不再只是工程师，设计师、产品经理、CEO 都可能直接发功能，所以更要让忙碌、上下文不多的人操纵的 agent，默认也能做对。

反过来说：代码库里如果已经有 anti-pattern，就会像病毒一样扩散。一个小小的 workaround，或一条解释它的注释，agent 特别爱照抄；几天或几周内就会变成所有 agent 的「事实标准」。这是非常糟糕的处境。所以每次纠正时，都要想到改代码库、加静态分析，再叠 rules、Bugbot 和 skills。

花园比喻：一开始无害的 workaround，被反复复制后，会变成很难维护、还有性能问题的「vibe coded」代码库。在她看来，理想的 agent 代码库约束严到人写代码都觉得烦，但又足够约定俗成，连看起来无害的模式也可以一律禁止。

最好的例子是**注释**。乍看无害：人遇到边界情况、变通写法、或想给同事留提醒，也会写注释；她起初也觉得 agent 的很多注释是 slop，但不一定是坏事。在 Cursor 代码库里很快发现：agent 会拿周围注释当理由，不去解决真正的问题，只贴创可贴。所以在支撑 Grok Bot 的 Dune 里，他们选择禁止注释，以免这种写法被复制到各处。

## 每个团队都需要「园丁」

她主张每个团队都需要一个她称为 **gardener（园丁）** 的角色：留意会悄悄长出来的杂草和害虫，在扩散之前掐掉。Dune 背后的原则可以收成三点：

1. 删除已有的技术债（理由同上）。
2. 保持或强制只有一条「铺好的路」（paved path）作为最受认可的写法；每件事应有一种约定做法，代码库、CI、lint 里要有足够引导，让 agent 不必猜。
3. 一看到技术债或坏模式，第一反应应是写一条 lint 规则。不必立刻清完，lint 至少能先止血、防止蔓延。然后再花时间让 agent 去清理，使代码库始终处于「被照抄你也乐意」的状态。

Dune 的细节她只点了几处（本篇不做画面还原）：功能集中在一个文件夹；React 侧有类似路由的 entry point；Grok Bot 里有 transcript card；host 跑在 Grok Bot 的虚拟机上；client 驱动应用。进程边界被严格执行：Electron 主进程/主线程的代码不许在渲染线程跑——这是 Cursor agent 窗口的教训（代码被意外 import 进渲染进程，把它拖慢）。渲染线程要流畅，就不能有 long task：60 fps 不能超过约 16ms，120 fps 不能超过约 8ms，必须把工作切小。Dune 用 import 和依赖图强制这些边界，从架构上消灭这类性能问题。

重点不是 Dune 本身，而是：**拥有你们自己的、对 agent 友好的框架，非常有价值**，可以把最优秀工程师的部落知识编码进去。过去活在风格指南和互相留评论里的东西，要提炼进框架和代码库，让代码库充当记忆——它是你希望 agent 去延展的那个状态的物化快照，应当干净到下一个 agent 极有可能把好模式继续下去。

## 外循环：Grok Bot、routines、cloud agents

把上述环节做够，就真的能搭起米其林厨房（或她随即又划掉的「软件工厂」）。代码库、lint、诊断、rules、Bugbot、skills 叠在一起，信任会很高：在锁得很死的 Grok Bot 代码库里，上下文很少、推理也不强的 agent，进来也能写出好代码。厨房里如果发现有人总被同一块东西绊倒，就要修好，免得别人也绊倒；对待代码库也应是同一心态。

Grok Bot 和 Cursor 的配合里，Grok Bot 擅长提供她说的 **outer loop（外循环）**：连上 Slack、Datadog、Sentry、PlanetScale 等 connector，汇总信息再做决策。有人称之为「公司大脑」；她认为不必搞得很复杂，因为 agent 本来就会用工具。用 Grok Bot 自动拉起 cloud agent，并不需要先堆很多基础设施。也可以用 **Grok Bot routines** 订阅 Slack 讨论串、Sentry 告警并自动触发后续动作。代码库、rules、skills 会复利；Grok Bot 响应外循环事件后再拉起 cloud agent。还可以设 Cursor Automations，用他们的 SDK 再搭 bot，复用已经建好的 agent 基础设施，做更复杂的任务。

她展示了一些在 Cursor 上跑的自动化截图（本篇未分析画面）：自动复现 bug 报告、自动开 PR，这些会给整个团队叠加价值。

## 只记住一件事

如果这场演讲只记住一件事，就是纠正、干预 agent 时，沿这五个层级去想：哪一步最能让它变得更可信。推荐顺序是：先用代码库、架构和数据结构让那个模式不可能出现，或从静态分析入手，再叠加 rules、Bugbot 和 skills；再花些心思用 skill 提高代码质量。做到这一步，你会非常信任这个环境，可以让 agent 自由发挥。

她说自己在 Grok Bot 代码库上为此花了很多时间——「秘诀」其实就是大量辛苦工作。欢迎在 X 上找她，账号是 poteto，带一个 E。
