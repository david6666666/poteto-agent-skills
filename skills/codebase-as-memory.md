# Skill: 把代码库当成 Agent 的记忆

## 何时用

Agent 反复犯同一类错、或你发现自己在微管理同一类纠正时。

## 步骤

1. 记录本次失败模式（错误代码、坏抽象、性能回退、错误注释等）。
2. 优先做成**结构性约束**：类型、lint、API 形状、测试、禁止某模式的架构——让错误「类别上不可能」，而不是只写一句自然语言规矩。
3. 若只能先加规则/skill，也要配套验证；她甚至说可以先 forget rules and skills，把验证与代码库记忆做起来。
4. 同类口头纠正出现多次 → 升级为环境修正（对应她说的 `/correct` 思路）。
5. 循环：观察 → 固化约束 → 再观察，直到低上下文 agent 也能一次交出可接受 PR。

## 她的原话依据

> your codebase is memory

> every mistake and bad pattern you observe from agents, needs to turn into a constraint, or the agents will just keep repeating those same mistakes like a virus in your code.

> it's easy to fall into the trap of micromanaging your agents instead of correcting the environment that shapes its behavior.

出处：[2026-10-13](https://x.com/poteto/status/2109699980248408574)，[2026-10-04](https://x.com/poteto/status/2106542593656111276)（Asia/Shanghai）

## 相关

2026-12-06 她公布的 Grok Bot samwise，公开页写的是把拔掉的杂草变成规则、以免再长。这是同一原则，不另开 skill。见 [tools-and-stack.md](../experience/tools-and-stack.md) 第 7 节，[2026-12-06 03:51](https://x.com/poteto/status/2129302748898484386)，公开页 [samwise by Lauren](https://x.ai/bot/XVhPCRTLUKviN4Lr4-AlP)。
