# 视频清单

日期均为 Asia/Shanghai（UTC+8）。

本页先列公开视频的元数据与链接。两场关键讲演已根据公开文字稿和/或本地音频转写做了口播内容整理（**不是**画面逐镜分析），见 `experience/talk-2500-prs.md` 与 `experience/talk-all-code-is-slop.md`。其余短片仍未做内容分析，说明只来自发帖文字或时长。2026-12-12 又索引了与 Matt Palmer 的 software factories 对谈，见 `experience/talk-software-factories-discussion.md`。依据是 YouTube 公开文字稿，不是观看画面；文字稿没有说话人标签。未把视频或完整转写提交进 git。2026-12-16 又索引了 @0xaneri 剪的约 292 秒直播回顾，见 `experience/stream-2026-12-15-agent-recap.md`。依据是本地音频转写（faster-whisper small.en），不是观看画面。@0xaneri 称为 4.5-hour stream 的完整回放没有转写。未把视频、音频或完整转写提交进 git。另索引 FZDSCHOOL 的 YouTube “Design Cinema – EP 54 - Chaos to Control”，未观看。

下载目录：`/workspace/poteto-agent-notes/videos/`（合计约 569MB）。推送到 Git 时建议使用 Git LFS，或不要把二进制放进仓库。

## A. 她账号上的、与主题相关的原发视频

### 1. 如何每月把 2,500 个 PR 做到生产（讲演录像）

| 项 | 值 |
| --- | --- |
| 链接 | https://x.com/poteto/status/2102050467505430555 |
| 日期 | 2026-09-21 23:01（UTC+8） |
| 时长 | 约 38 分 02 秒（`duration_ms` 2281984；本地文件 ffprobe 2282.0s） |
| 发帖说明 | 「here's how i shipped 2,500 PRs last month to production」。本为 Cursor Compile London 准备，因要直播 Grok Bot Galaxy 未能到场，故免费发在 X；她建议 2 倍速观看（「i talk slowly」）。 |
| 媒体 | X amplify video `2101938030122868736`；公开 MP4 有 270p / 360p / 720p / 1080p / 2160p |
| 720p 地址 | https://video.twimg.com/amplify_video/2101938030122868736/vid/avc1/1146x720/ZTI6iAqJmvcqiasi.mp4 |
| 1080p 地址 | https://video.twimg.com/amplify_video/2101938030122868736/vid/avc1/1720x1080/UUpyAVFZOyZiZPz-.mp4 |
| 本地 | `videos/2026-09-21-shipped-2500-prs-720p.mp4`（1146×720，约 118MB，下载成功） |
| 内容分析 | 已根据本地 720p 成片的音频转写整理，见 [experience/talk-2500-prs.md](./experience/talk-2500-prs.md)。不是画面/幻灯片逐镜分析。相关文字补充见 [experience/team-and-process.md](./experience/team-and-process.md)。 |

### 2. 用 Grok Bot 三天速通游戏工作室（回顾短片）

| 项 | 值 |
| --- | --- |
| 链接 | https://x.com/poteto/status/2102835770784694385 |
| 日期 | 2026-09-24 03:01（UTC+8） |
| 时长 | 约 2 分 28 秒（147902 ms） |
| 发帖说明 | 上周在 Grok Bot Galaxy 直播里用 Grok Bot 开了游戏工作室；回顾视频；过去直播见 https://x.ai/galaxy ；游戏 https://thursdayarena.com/ |
| 1080p 地址 | https://video.twimg.com/amplify_video/2102832736109268992/vid/avc1/1920x1080/R9qCU5pJyzxMtY7K.mp4 |
| 本地 | `videos/2026-09-24-game-studio-recap-1080p.mp4`（1920×1080，约 43MB，下载成功） |
| 内容分析 | **未做。** |

### 3. 回复 Roundtable 的短视频

| 项 | 值 |
| --- | --- |
| 链接 | https://x.com/poteto/status/2107283395831357610 |
| 日期 | 2026-10-06 09:34（UTC+8） |
| 时长 | 约 1 分 02 秒（62229 ms） |
| 发帖说明 | 仅「@RoundtableSpace」+ 视频。回复对象是 Roundtable 一条关于 Sam Altman 评价 GrokBot / Muse / Dots 的帖。主题相关度：产品对比语境，**不确定**是否包含工程方法论。同视频后来又被她转给他人：[2026-10-31 14:27](https://x.com/poteto/status/2116416854193308052)。 |
| 地址 | https://video.twimg.com/amplify_video/2107283193007357952/vid/avc1/576x660/F5M8bdDhKh4FqDEh.mp4 |
| 本地 | `videos/2026-10-06-roundtable-reply.mp4`（576×660，约 3.2MB，下载成功） |
| 内容分析 | **未做。** 该 API 结果的 includes 里还出现过一条约 8 分 05 秒（485296 ms）的视频 `2107143294400503808`，更像是被回复帖上的媒体，不是她这条的主附件；未当作她的成片下载。 |

### 4. 「Update 1 coming soon」（游戏更新预告）

| 项 | 值 |
| --- | --- |
| 链接 | https://x.com/poteto/status/2118529558945403204 |
| 日期 | 2026-11-06 10:23（UTC+8） |
| 时长 | 约 2 分 59 秒（178517 ms） |
| 发帖说明 | 仅「Update 1 coming soon」。时间线上看，更可能是 tibo.dog / 游戏工作室更新，工程方法论含量未知。 |
| 1080p 地址 | https://video.twimg.com/amplify_video/2118528297638547456/vid/avc1/1920x1080/DJKMohPLuWk0-XUU.mp4 |
| 本地 | `videos/2026-11-06-update-1-coming-soon-1080p.mp4`（1920×1080，约 161MB，下载成功） |
| 内容分析 | **未做。** |

### 5. 让 Grok Bot 制作 tibo.dog 配乐介绍片

| 项 | 值 |
| --- | --- |
| 链接 | https://x.com/poteto/status/2119313621188849806 |
| 日期 | 2026-11-08 14:18（UTC+8） |
| 时长 | 约 3 分 51 秒（230633 ms） |
| 发帖说明 | 她说自己对音乐制作没有经验，只做了笨拙描述，然后让 Grok Bot 做了一支关于 [tibo.dog](https://tibo.dog) 音乐如何做成的视频。这是「用 bot 完成复杂制作流程」的演示。 |
| 1080p 地址 | https://video.twimg.com/amplify_video/2119311856565391360/vid/avc1/1920x1080/kGtHxkldPKgtzy8i.mp4 |
| 本地 | `videos/2026-11-08-tibo-music-by-grok-bot-1080p.mp4`（1920×1080，约 243MB，下载成功） |
| 内容分析 | **未做。** |

### 6. Life before Grok Bot

| 项 | 值 |
| --- | --- |
| 链接 | https://x.com/poteto/status/2125041148423229570 |
| 日期 | 2026-11-24 09:37（UTC+8） |
| 时长 | 约 38 秒（37848 ms） |
| 发帖说明 | 「life before grok bot」。短对比/梗类视频可能性高，工程细节未知。 |
| 地址 | https://video.twimg.com/amplify_video/2124927571699855360/vid/avc1/774x576/xEbyUG0wIULk5TIH.mp4 |
| 本地 | `videos/2026-11-24-life-before-grok-bot.mp4`（774×576，约 3.4MB，下载成功） |
| 内容分析 | **未做。** |

## B. 她推荐、但发布在 YouTube / 他人账号上的视频

### 7. AI Engineer 演讲：All Code Is Slop (Except Mine)

| 项 | 值 |
| --- | --- |
| 她的发帖 | https://x.com/poteto/status/2121673563489140863 （2026-11-15 02:36 UTC+8） |
| 视频 | https://youtu.be/O_zcc6Xl12g |
| 标题（YouTube oEmbed，非观看） | All Code Is Slop (Except Mine) — Lauren Tan, SpaceXSI |
| 频道 | AI Engineer |
| 时长 | 独立成片约 17 分钟；大会日直播片段约 01:01:02–01:18:38 |
| 发帖说明 | 「my AIE talk is up! come hear how the grok bot team ships so quickly without compromise on quality」 |
| 相关文字 | 预告与幻灯片：[2026-11-10](https://x.com/poteto/status/2119841446308221152)、[2026-11-05](https://x.com/poteto/status/2118017093677494706) |
| 本地 | 无视频文件（未把 YouTube 成片入库）；口播分析见 [experience/talk-all-code-is-slop.md](./experience/talk-all-code-is-slop.md) |
| 内容分析 | 已根据 [官方机器转写](https://ai.engineer/api/code/reading-download/transcripts/lauren-tan.md) 与成片字幕整理。 |

### 8. Peter Yang 访谈（她转发）

| 项 | 值 |
| --- | --- |
| 她的发帖 | https://x.com/poteto/status/2104260894004039831 （2026-09-28 01:24 UTC+8） |
| 原帖 | https://x.com/petergyang/status/2104213287353356531 |
| 说明 | Peter 发帖称与她和 @pengzheng_ 聊了他们用于工作与生活的 14 个 bot。成片链接在该帖中。本版**未观看**，不把节目介绍里的引语当作已核对的逐字稿。 |

### 9. Latent Space：Deep Dive on Grok Bot 1.0（她转发）

| 项 | 值 |
| --- | --- |
| 她的发帖 | 转发 https://x.com/poteto/status/2128724861879230593 （2026-12-04 13:35 UTC+8）；引用评语 “this was a ton of fun!” https://x.com/poteto/status/2128726142148628828 （2026-12-04 13:40 UTC+8） |
| 原帖 | https://x.com/swyx/status/2128724609763877013 |
| 节目页 | https://latent.space/p/deep_dive_on_grok_bot_1_0_lauren_tan_matt_palmer_spacexsi/ （页上标注 2026-12-03，约 63 分钟） |
| 带标注的 YouTube 成片 | https://youtu.be/wyM8cSv85hk （标题 *Why Bots are Hot*，Latent Space 频道） |
| 官方文字稿 | https://rss.beehiiv.com/podcasts/transcriptions/01a23f49-35b8-7e4b-966e-e7154afe9eb1.vtt |
| 时长 | X 成片 `duration_ms` 3760429（约 62 分 40 秒）；1080p https://video.twimg.com/amplify_video/2128719713375301632/vid/avc1/1920x1080/-mkl235Y_IqhMhkn.mp4 |
| 说明 | 与 @mattyp 在 AI Engineer CODE 现场录的 Grok Bot 1.0 对谈。不是已整理的 38 分钟讲演，也不是主舞台《All Code Is Slop》。口播分析见 [experience/talk-grok-bot-1-0-deep-dive.md](./experience/talk-grok-bot-1-0-deep-dive.md)。未把视频二进制或完整转写纳入 git。 |

### 10. Ben Davis（@davis7）的 agent 会话拆解（她转发）

| 项 | 值 |
| --- | --- |
| 她的发帖 | https://x.com/poteto/status/2128750754047611190 （2026-12-04 15:18 UTC+8，转发） |
| 原帖 | https://x.com/davis7/status/2128710033798214020 |
| 时长 | `duration_ms` 1269935（约 21 分 10 秒） |
| 说明 | 作者说受到她「your prompts should feel a little delusional」等帖启发，拆了自己近一周的真实 agent 会话。主体是对方的实践，不是她的口播。本版未找到公开文字稿，**未做内容分析**，不把发帖介绍写成已核对逐字稿。 |

### 11. 与 Matt Palmer 的 software factories 对谈（她转发）

| 项 | 值 |
| --- | --- |
| 她的直播入口 | https://x.com/poteto/status/2130862011382947984 （2026-12-10 11:07 UTC+8）。正文 “the debate continues! come hang with us”。广播 https://x.com/i/broadcasts/2JQpXzoKkleqbm |
| 她的转发 | https://x.com/poteto/status/2131413123383144784 （2026-12-11 23:37 UTC+8） |
| 原帖 | https://x.com/mattyp/status/2131403649116979420 （2026-12-11 23:00 UTC+8）。正文 “A discussion on software factories with @poteto” 是 @mattyp 写的 |
| YouTube | https://www.youtube.com/watch?v=7_kbBlaCQ9k |
| 标题 | Software factories, the future of engineering, and mindset with Lauren Tan（Matt Palmer 频道） |
| 时长 | 1:32:41，约 5561 秒 |
| 原帖章节 | 0:00 Intro；2:54 The future of engineering；10:42 Taste (sorry)；18:53 What is a software factory?；32:24 Verification at scale；39:25 The poteto pyramid v2；53:54 DevEx；58:38 Ira Glass；1:05:56 Buyhards；1:13:03 Ship at 85%；1:20:59 Q&A。YouTube 章节更细，本页不另抄摘录里没有的标题 |
| 说明文字 | 页面写他们在 X 上直播辩论 software factories。这是说明文字，不是她的原话 |
| 内容分析 | 口播笔记见 [experience/talk-software-factories-discussion.md](./experience/talk-software-factories-discussion.md)。依据是 YouTube 公开文字稿，**不是**观看画面。文字稿没有说话人标签，也没有时间码。未把视频或完整转写提交进 git。 |

### 12. @0xaneri 剪的 2026-12-15 直播回顾（她转发）

| 项 | 值 |
| --- | --- |
| 她的转发 | https://x.com/poteto/status/2132903442490527817 （2026-12-16 02:19 UTC+8）。转发没有她的评论 |
| 原帖 | https://x.com/0xaneri/status/2132897573266772327 （2026-12-16 01:56 UTC+8）。正文 “Last night, @poteto's 4.5-hour stream was a masterclass in building with agents.” 和 20 条列表是 @0xaneri 写的，不是她的 |
| 时长 | 约 292 秒（本次整理所依据的本地文件） |
| 内容分析 | 口播笔记见 [experience/stream-2026-12-15-agent-recap.md](./experience/stream-2026-12-15-agent-recap.md)。依据是对这段音轨的本地转写（faster-whisper small.en），**不是**观看画面。自动转写有错词，笔记里只引用听得清楚的短句。@0xaneri 称为 4.5-hour stream 的完整回放没有转写。未把视频、音频或完整转写提交进 git。 |

## C. 检索命中、但主体是别人的视频（未下载）

`from:poteto has:videos` 在 2026-10 还命中一些她引用/引用他人视频的帖，工程方法论弱或版权主体不在她：

| 日期 (UTC+8) | 她的帖 | 说明 |
| --- | --- | --- |
| 2026-10-16 05:10 | https://x.com/poteto/status/2110840796954202186 | 介绍可提交 Grok Bot / Cursor 插件，附的是 [@ericzakariasson 的视频](https://x.com/ericzakariasson/status/2110492929920053441/video/1) |
| 2026-10-13 14:55 | https://x.com/poteto/status/2109900862978138370 | 「me vs the reset guy」，引用他人梗视频 |
| 2026-10-12 01:21 | https://x.com/poteto/status/2109333675271934296 | 「me getting ready to read my replies」，引用他人梗视频 |

另：她称赞过一条关于 pstack 的介绍（[2026-09-15 02:00](https://x.com/poteto/status/2099558917282181186) 引用 @robshocks）。该介绍视频属于对方账号，本版未下载。

## D. 直播（非单条 VOD 附件）

- Grok Bot Galaxy：https://x.ai/galaxy  
- 「三天只用 Grok Bot 速通开公司」预告：https://x.com/poteto/status/2099875666313527436 ，广播链 https://x.com/i/broadcasts/1AxRnZbVpjaxl  
本版未拉取直播回放文件。

- 2026-12-15 的一场直播，@0xaneri 于 2026-12-16 称为 4.5-hour stream。完整回放本次没有转写，也没有拉取回放文件。他剪的约 292 秒回顾见 B 节第 12 条。

## E. 本次监测：只索引、未观看

下面两条都不是她的口播。本版没有下载、没有看画面，也没有做转写。

| 日期 (UTC+8) | 她的帖 | 说明 |
| --- | --- | --- |
| 2026-12-07 01:13 | 转发 https://x.com/poteto/status/2129625326347284971 | 原帖是 [@theo 的 gardener 视频](https://x.com/theo/status/2129511998375555301)。仅索引。她在 2026-12-06 已经把 samwise 叫做 gardener，见 [tools-and-stack.md](./experience/tools-and-stack.md) 第 7 节；那条跟帖不是本视频的内容。 |
| 2026-12-06 16:53 | https://x.com/poteto/status/2129499522242146793 | 她只写了 “this is a really nice skill!”，引用 [@Ibelick 的 extract-taste 演示](https://x.com/Ibelick/status/2128766346716500384)。原帖带短视频。仅索引，未做内容分析。 |
| 2026-12-08 06:03 | https://x.com/poteto/status/2130060536603869441 | 她只写了 “ooooo must watch”，回复 [@dexhorthy 的直播预告](https://x.com/dexhorthy/status/2130050508668952936)。预告说 12 月 8 日 11am PT 谈 UI 的形式化验证 / 性质测试。口播不是她的。未观看，没有转写。 |
| 2026-12-08（原帖 05:58） | 她转发了 https://x.com/bot/status/2130059351486570836 | @bot 的 Pages 短片，时长约 48 秒。公告正文是 @bot 的，不是她的。未观看，没有下载。 |
| 2026-12-10 01:44 | https://x.com/poteto/status/2130720250438230217 | 她附了一段 [@drahirt 的视频](https://x.com/drahirt/status/2130495484896969158)（2026-12-09 10:51，约 118 秒）。该帖文字说是 xQc 第一次用 Claude Code 的 Ultra 计划做 Roblox 游戏。视频不是她的口播。未观看，没有转写。 |
| 2026-12-10 03:27 | 转发 https://x.com/poteto/status/2130746164744204491 | @superlinear_fm 的工程词汇节目，约 41 分钟，收集了 13 个术语，来自她、@swyx 等人。节目不是她主讲，口播不是她的。未观看，没有转写。 |
| 2026-12-14 08:51（原帖）；她于 09:00 附带 | https://x.com/poteto/status/2132279637657235527 | [@vishalvinjapuri 的约 15 秒剪辑](https://x.com/vishalvinjapuri/status/2132277240033583578)。帖文是 “XQC ASKED A GROK ENGINEER FOR PROMPT ENGINEERING TIPS AND GOT TOLD TO READ A DICTIONARY 😭”，不是她写的。她 09:00 的帖只写了 “learn more words”。未观看，没有转写。 |
| 2026-12-16 08:10 | https://x.com/poteto/status/2132991639727849748 | 帖末链接是 [FZDSCHOOL 的 YouTube](https://www.youtube.com/watch?v=QDPcSuLe73g)，oEmbed 标题 “Design Cinema – EP 54 - Chaos to Control”。视频不是她的口播。未下载，未观看，没有转写。 |

## 检索覆盖说明

对 `from:poteto has:videos -is:retweet` 从近期翻到 2026-10 月初附近；再以 `end_time=2026-11-06` 补到 2026-10-11。不能保证 546 条媒体里每一条视频都被枚举（大量是图片；更早视频可能仍在未翻完的页）。若后续监测到新视频，应补进本表并避免把未观看内容写成已分析。2026-12-05 监测补充了她在 12 月 4 日转发的上述两条视频。2026-12-07 监测在上面 E 节只加了两条索引：她转发的 @theo gardener 视频，以及她称赞的 extract-taste 短片。两条都未观看。2026-12-08 再索引两条：她称赞的 @dexhorthy 直播预告，以及她转发的 @bot Pages 短片。都未观看。2026-12-09 监测没有新视频，本页不新增条目。2026-12-10 监测在 E 节只索引两条：她附带的 @drahirt 视频，以及她转发的 @superlinear_fm 工程词汇节目。都未观看，没有转写。2026-12-12 在 B 节索引了与 Matt Palmer 的 software factories 对谈（YouTube 1:32:41）。口播依据是 YouTube 公开文字稿，不是观看画面；文字稿没有说话人标签。未把视频或完整转写提交进 git。2026-12-14 在 E 节索引 @vishalvinjapuri 约 15 秒剪辑（她 09:00 附带）。未观看，没有转写，没有下载。2026-12-16 在 B 节索引 @0xaneri 约 292 秒直播回顾（她 02:19 转发）。口播依据本地音频转写，不是观看画面。@0xaneri 称为 4.5-hour stream 的完整回放没有转写。未把视频、音频或完整转写提交进 git。E 节另索引 FZDSCHOOL “Design Cinema – EP 54 - Chaos to Control”，未观看。
