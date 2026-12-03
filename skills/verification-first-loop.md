# Skill: 验证优先的 Agent 环

## 何时用

希望减少人工盯梢、提高 agent 自主度，但还不想上复杂 skill 包时。

## 步骤

1. 定义「做完」的可观察标准：CLI/API/UI 各自如何证明正确。
2. 给 agent 运行与交互环境（本机或云端电脑），要求它像真实用户一样自测。
3. 要求产出**比整份 diff 更好审的证据**：例如复现步骤、测试输出、UI 截图或录屏。
4. 证据需同时支撑：正确性、符合意图、便于人抽查。
5. 再考虑加 skill；没有自验证就先不要追求全自动合入。
6. 记住验证是近似：保留抽查，尤其是难自动化验证的领域。

## 她的原话依据

> this is the entrypoint into your most basic agentic loop: verification.

> everything else like skill packs are really bonus and optional, all you need is a way for your agents to verify their own work to start using them more autonomously.

出处：[2026-10-12](https://x.com/poteto/status/2109436202554372476)（Asia/Shanghai）
