# 直播回顾笔记：2026-12-15 用 agent 做游戏

@0xaneri 于 2026-12-16 01:56 发了一条回顾帖，附一段约 292 秒的视频。他写道 “Last night, @poteto's 4.5-hour stream”。4.5 小时是他的说法。她于 2026-12-16 02:19 转发这条帖，转发本身没有她的评论。

| 项 | 值 |
| --- | --- |
| 她的转发 | https://x.com/poteto/status/2132903442490527817 （2026-12-16 02:19，Asia/Shanghai） |
| @0xaneri 原帖（视频在这条下面） | https://x.com/0xaneri/status/2132897573266772327 （2026-12-16 01:56）。原帖文字和下面的 20 条列表是他写的，不是她的 |
| 时长 | 约 292 秒。这是从直播里剪出的片段 |

本篇依据对这段约 292 秒视频音轨的**本地音频转写**（faster-whisper，small.en），**不是**观看画面。自动转写有识别错误。下面只引用听得清楚的短句，并标明「本地转写」。明显错听的词不当作她的原话，也不改写成听起来更顺的词。开头的人名不逐个引用。@0xaneri 称为 4.5-hour stream 的完整回放，本次没有转写，也没有拉取回放文件。视频、音频和完整转写没有放进 git。

这是剪辑，片段之间的上下文缺失。哪些句子是对观众的讲解，哪些是对 agent 的指令，转写本身不能完全区分。下面按内容归纳，不断言说话对象。以下每条的视频出处都是上面这一对链接，短摘旁边只再写视频内时间。

@0xaneri 的列表（不是她写的，只作索引）：

1. Name your agents and give each one a job
2. Hand off work to a specialist agent
3. Have it restate what you said
4. Lost? Ask the agent for the vocabulary
5. Ask it questions, don't just yell
6. But make it research and pick defaults
7. Send agents to do the research
8. Ask for the short version
9. Don't use max mode for everything
10. Save swarms for parallel work
11. Ask for a status update
12. Run a 1:1 and ask for honest feedback
13. Give it a performance review
14. Try calm rage prompting
15. Scope your feedback, or fire the agent
16. Raise the stakes
17. Have it build you a feedback button
18. Let agents do the playtesting
19. End the day with a handoff note
20. Use ElevenLabs

他的第 3 条 “Have it restate what you said” 和第 4 条 “Lost? Ask the agent for the vocabulary”，这段本地转写里没有对应的清楚句子，不写成这段视频里的原话。复述目标的已有笔记见 [prompts.md](./prompts.md) 1.1 与 [agent-workflows.md](./agent-workflows.md) 第 3 节，不重抄。

没有新开 skill。

## 1. 按角色分工

本地转写开头是一段按角色分工：QA、concept art、game design、community manager、sound design。转写里的人名可能不准，这里不引用。他的第 2 条 “Hand off work to a specialist agent” 是他自己的概括，不是这段里的原句。

## 2. 问问题，而不是只下命令

> This is the best use of agents, is asking them questions. Don't just yell at them, ask them questions.

本地转写，约 0:01:02。

相邻一句也听得清楚：

> maybe you just recommend me some good references and why you think they're good.

本地转写，约 0:00:53。

## 3. 先自己调研，并给出默认方案

> I don't want you to ask me questions without you doing the research yourself.

> Maybe just make some defaults

本地转写，约 0:01:09–0:01:13。接着还有 “stop asking me these questions that I don't know the answers for.”（约 0:01:19）。

## 4. 让 agent 做调研

> one of my favorite uses of agents, to just getting them to do a bunch of research

本地转写，约 0:01:24。同一段里还有去 YouTube 找参考、并把视频拆成帧：“go look at YouTube”“break it down into frames”（约 0:01:29–0:01:40）。语法不顺的那半句不引用。

## 5. 要简短总结

> Can you just give me the summary?

本地转写，约 0:01:45。同一段还有 “pretend that my brain has rotted whenever you talk to me.”

## 6. 不要总用 max mode

> you definitely don't want to pick max Max mode all the time.

> Because that will definitely lead you to over cooking everything.

本地转写，约 0:01:53–0:01:58。“max Max” 和 “over cooking” 按转写原文保留。帖子里另有一句 overfitting / overcooking，指的是多轮抽象 review，见 [evals-and-quality.md](./evals-and-quality.md) 第 4 节。两处按各自出处并列。

## 7. swarm 留给容易并行的任务

本地转写里听得清楚的是：

> if you're trying to save your tokens

> Not swarm everything.

约 0:02:14–0:02:22。后面那几个词是转写错误，不引用。@0xaneri 的列表把同一条写成 “Save swarms for parallel work”。那是他的措辞，不是这段转写里的原话。已有的 rageprompt / swarm 清单见 [prompts.md](./prompts.md) 5.2，不重抄。2026-12-16 的 “embrace the slop” 见 5.6，也不在这里重讲。

## 8. 要状态更新，像管理者一样被对待

> we need a status update.

> You need to treat me like a manager and have some respect.

本地转写，约 0:02:30–0:02:38。听不清的那半句不引用。像管理者那样要求质量的已有帖见 [prompts.md](./prompts.md) 6.4 与 [automation-engineering.md](./automation-engineering.md) 第 6 节，不重抄。

## 9. 征求建议，并要求坦诚

> Give me your suggestions. What can we be doing differently?

> Be brutally honest.

本地转写，约 0:02:43–0:02:49。紧接着的 “Too many agents in one editor.” “We built the house before checking the foundation.” “We cooked a bit too hard on the art.” 是谁说的，转写判断不了，不归给她。

## 10. performance review

> You've been doing pretty good work so far, but I have to give you some negative feedback.

> This is your performance review

本地转写，约 0:03:04–0:03:08。

## 11. calm rage prompting

> Calm rage prompting.

> You know how when like someone's really mad at you, but then they're not yelling, but they're like talking in a really calm way.

> Oh, that's when you know you're really in trouble.

本地转写，约 0:03:19–0:03:27。接着还有 “Like your mom is way worse.”（约 0:03:30）。5.2 的 rageprompt 是另一条帖里的清单，不把这里改写成那份清单。

## 12. 反馈限定范围，或换掉 agent

> This is the most embarrassing model I have ever seen in my life.

> The previous program was much better.

> I wanted you to just adjust the thickness.

> I can fire the agent, though.

> Whoever made this model change, fire that agent and replace it with a new one.

本地转写，约 0:03:15–0:03:41。“model” 按转写原词保留。

## 13. 提高 stakes

这几句的语境是在做游戏：工作室快没钱、快关张、这是最后一次机会。这是角色扮演式的施压。

> You are the manager of our game studio, right?

> And we're running out of money.

> Our game studio is about to close. This is our last final shot at the game.

> If it doesn't hit game of the year, we are going to starve.

本地转写，约 0:03:48–0:03:59。“last final shot” 按转写原文保留。

## 14. 游戏内反馈按钮

> This is actually a really good tip.

> Tell your agent, build you a in-game feedback option so you can play, and you can just hit a button and it'll take a screenshot or recording in the game.

本地转写，约 0:04:04–0:04:12。“a in-game” 按转写原文保留。

## 15. 让 agent 自己 playtest

> The really laborious parts of making games, which is like the play testing part.

> hey, go and actually play test the game on your own and find bugs.

本地转写，约 0:04:17–0:04:24。后一句前面还有 “tell your bot or your agent”。

## 16. 收工交接

> Pause all the work on the prototype safely.

> Push it to a branch or something and write a note somewhere on where we left off.

本地转写，约 0:04:28–0:04:32。

## 17. 用 11Labs 插件做音效概念

> use the 11Labs plugin to start sketching out some sound

> get another cloud agent to use the 11Labs plugin to come up with some better sound effects

本地转写，约 0:00:08 与约 0:00:23。片尾约 0:04:44 又出现一次后一句。转写写成 “11Labs” / “11 labs”。@0xaneri 的列表写的是 “Use ElevenLabs”。那是他的措辞。这里不把插件用法展开成转写里没有的步骤。
