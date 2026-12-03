# Skill: 分层验证（约束 / 经验 / 形式化）

## 何时用

系统有状态机、并发、协议等「难靠读代码审完」的部分，或纯抽象 review 已经不奏效时。

## 步骤

1. **护栏层：** 类型、lint、API 设计、让错误类别不可能的重构。
2. **经验层：** 测试、evals、真实用户路径、录屏/截图证据。
3. **形式化层（按需）：**  
   - 模型检测（如 TLA+）理解端到端性质；规格可能漂移，需与跑真码对照。  
   - 有界模型检测可跑真码，但步数有限。  
   - 定理证明覆盖规格内全输入，但成本高。
4. 用状态图（她的 `/statechart`）把隐含状态机画清，在更高层检查是否符合意图。
5. 少做纯对抗式、抽象 nit 审查；把 token 留给经验+形式化组合。

## 她的原话依据

> you'll still need to layer your codebase: constraints and guardrails … empirical verification … and formal verification for the parts that really need it.

> far better to use those tokens on empirical combined with formal verification.

出处：[2026-11-06](https://x.com/poteto/status/2118416074601545968)，[2026-11-03](https://x.com/poteto/status/2117437607940681849)（Asia/Shanghai）
