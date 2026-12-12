# Skill: 消融面向 Agent 的非结构化文本

## 何时用

仓库里 AGENTS.md、skills、cursor rules、架构/规格文档膨胀，或怀疑这些文字在浪费甚至伤害模型上下文时。

## 步骤

下面是整理者对她四步的转述。完整、未改写的 prompt 在 [experience/prompts.md](../experience/prompts.md) 第 3.5 节。

1. 盘点并分类：列出文档、规则和 skill，标出字节大小，把主张分成复述代码或类型、可以机械强制、以及不可再约的判断。
2. 能强制的先做成 CI、lint 或测试，删掉失效散文，把根指令缩到自动化检查抓不住的部分。
3. 对剩下的文字做预先登记规则的盲目消融 eval：完整指令、仅领域指令、最小根指令，各 3 次独立重复；审 transcript 泄漏；用独立 judge 加探针测试打分。预先登记的剪枝规则里，她举的例子包含 “at least 2 points”；这是原文中的举例，不是本 skill 另定的阈值。
4. 按预先登记的规则删掉没通过的，把会复发的失败做成测试或 lint，而不是再写散文。

## 她的原话依据

> increasingly feel like most if not all of the unstructured text you have in your codebase is a liability

> if you're being disciplined about it you should run evals. you may be surprised to see that it can hurt model performance

> much better to make it obvious in code so no text is needed

出处：[2026-12-04 04:52](https://x.com/poteto/status/2128593148456898836)，[2026-12-04 05:01](https://x.com/poteto/status/2128595523787431957)（Asia/Shanghai）

2026-12-07 她把 ADR 当成这条原则的一个例子：先同意「ADR 对 agent 撰写的代码库弊大于利」，再写应该 eval ADR 是在帮还是在害 agent，并引用上面 12-04 的原则帖。原话与对方帖的界限见 [evals-and-quality.md](../experience/evals-and-quality.md) 第 8 节。本 skill 不为此另写步骤。
