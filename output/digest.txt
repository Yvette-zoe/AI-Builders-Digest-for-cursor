AI Builders Digest — 2027-01-02

## X / TWITTER

**Thibault Sottiaux (Codex & ChatGPT, OpenAI)**

OpenAI Codex & ChatGPT builder Thibault Sottiaux responds to a public Codex Desktop issue (openai/codex#71902) about analytics: with training turned off in Codex, servers still do not use your data to train models, and that path was respected. The separate bug is Git diffs: since June, a Codex app path sent local code changes after a turn even when analytics was off, because that feature bypassed the usual analytics checks; the data reached servers and then went unused. He says the team disabled the feature, shipped a server-side discard, is refactoring settings so individual features cannot bypass them, and will audit remaining analytics plus publish the intended on-list. Separately, he marks a New Year full usage reset (5pm PST) for Europe/Asia first, then the rest of the world.

OpenAI Codex & ChatGPT 的 Thibault Sottiaux 回应公开的 Codex Desktop 问题（openai/codex#71902）里的 analytics 争议：若在 Codex 关闭 training，服务端仍不会用你的数据训练模型，且这条路径被遵守了。真正的独立 bug 是 Git diffs：自 6 月起，Codex app 有一条路径在关闭 analytics 时仍会在一轮结束后发送本地代码变更，因为该功能绕过了常规 analytics 检查；数据到达服务器后未被使用。他表示团队已禁用该功能、上线服务端丢弃、重构设置以防单个功能绕过，并将审计其余 analytics 且公布开启时应采集的列表。另外他宣布新年全量 usage reset（太平洋时间下午 5 点），先给欧洲/亚洲，再给世界其他地区。

https://x.com/thsottiaux/status/2138705110570336332

https://github.com/openai/codex/issues/71902

https://x.com/thsottiaux/status/2138805081932001443

https://x.com/thsottiaux/status/2138759663550452084

**Amjad Masad (CEO, Replit)**

Replit CEO Amjad Masad is bullish that it took only two weeks for the world to surface the compute multiples Anthropic was trying to hide, quote-tweeting his earlier read that AI is about to make pretraining much more efficient and lower barriers even while labs gatekeep (after Claude’s planned blocks on LLM-pretraining research). Separately he cheers “US open-weights FTW” on River AI’s River-1-Base: a 2.66T-parameter open-weight model (52.8B active, 1M context) pretrained from scratch by a four-person team in 60 days on 2,304 NVIDIA GB300s at 96:1 routed-expert sparsity and about 57% MFU.

Replit CEO Amjad Masad 对“世界只用了两周就挖出 Anthropic 试图藏住的 compute multiples”表示看多，并引用他更早的判断：AI 即将显著提高 pretraining 效率、降低门槛，即便实验室仍在 gatekeep（对应 Claude 计划屏蔽 LLM pretraining 研究）。另外他为“US open-weights FTW”鼓掌，指向 River AI 的 River-1-Base：2.66T 参数开源权重模型（52.8B active、1M context），4 人团队用 2,304 张 NVIDIA GB300、在约 57% MFU 与 96:1 routed-expert 稀疏度下从头预训练 60 天完成。

https://x.com/amasad/status/2138832658750939422

https://x.com/amasad/status/2134173987920113918

https://x.com/amasad/status/2138704288365101503

https://x.com/river_ai_inc/status/2138699333369495631

**Guillermo Rauch (CEO, Vercel)**

Vercel CEO Guillermo Rauch calls Grok 5 huge: the first model family with an explicit goal of helping you achieve RSI rather than blocking it, and “the thing that defines the AI race,” quote-tweeting Elon Musk on Grok 5 not being nerfed for AI/SI work plus frontier-rsi.org. He also flags an “Incredible” Grok 5 swarm racing visualization through San Francisco at https://sf-racing-sigma.vercel.app/, and notes the research stack behind that kind of WebGL/GLSL/audio visualization would otherwise take ten papers, a book, a technical note, a blog post, and deep graphics/audio programming.

Vercel CEO Guillermo Rauch 称 Grok 5 很重大：第一个明确以帮你实现 RSI、而不是挡住 RSI 为目标的模型家族，并说这感觉像定义 AI 竞赛的东西；他引用 Elon Musk 关于 Grok 5 未对 AI/SI 工作降智，以及 frontier-rsi.org。他还点赞“Incredible”的 Grok 5 旧金山 swarm 竞速可视化 https://sf-racing-sigma.vercel.app/，并指出支撑这类 WebGL/GLSL/音频可视化的研究栈，否则要啃十篇论文、一本书、一份技术说明、一篇博客，外加深度图形/音频编程。

https://x.com/rauchg/status/2138769433577611699

https://x.com/elonmusk/status/2138751939575746665

https://frontier-rsi.org

https://x.com/rauchg/status/2138801524147134531

https://sf-racing-sigma.vercel.app/

https://x.com/rauchg/status/2138762552817615127

**Aaron Levie (CEO, Box)**

Box CEO Aaron Levie maps enterprise AI diffusion in 2027: cybersecurity dominates both as new agent attack surface and as the prerequisite for giving agents data/tools safely; “chat to swarms” moves coding-style parallel agents from ~20-30% babysat gains toward 10-100X background leverage, with agents becoming the dominant users of enterprise data and tools; more work becomes “coding shaped” as computer use and agentic coding improve; evals become the real automation bottleneck for money-making workflows; fragmented context cleanup becomes a prime enterprise task; the applied/vertical and AI-native services layer stays strong even as the bitter lesson plays out; FDE work goes vertical because long-running agents need systems upgrades, process rewires, migrations, and change management that restart when models jump; and frontier teams that actually deploy agents will pull far further ahead of peers.

Box CEO Aaron Levie 梳理 2027 企业 AI 扩散：网络安全会同时成为第一议题（agents 带来的新攻击面）与给 agents 安全开放数据/工具的前提；“chat to swarms” 会把编码式并行 agents 从约 20-30% 的盯梢式增益，推向后台 10-100X 杠杆，agents 将成为企业数据与工具的主导用户；随着 computer use 与 agentic coding 进步，更多工作会变成“像写代码的形状”；对赚钱工作流而言，evals 会成为真正的自动化瓶颈；碎片化 context 的清理与可达会成为企业主任务；即便 bitter lesson 继续奏效，应用层/垂直与 AI-native 服务仍会很强；FDE 会继续走强，因为长跑 agents 需要系统升级、流程重做、迁移与变革管理，且模型一变往往整套重来；真正把 agents 部署落地的 frontier 团队，会与同行拉开更大差距。

https://x.com/levie/status/2138684821333537222

**Garry Tan (CEO, Y Combinator)**

Y Combinator CEO Garry Tan says he has cut GStack significantly over the last month and uses evals to keep only context that beats bare no-skill runs. His default software factory stack is Capy + OpenClaw plus GStack: paste to your agent and say “use garry’s software factory,” with the repo at https://github.com/garrytan/gstack.

Y Combinator CEO Garry Tan 说过去一个月大幅砍薄了 GStack，并用 evals 只保留相对“无 skill 裸跑”能提升模型结果的 context。他的默认 software factory 是 Capy + OpenClaw + GStack：粘给 agent 并说 “use garry’s software factory”，仓库在 https://github.com/garrytan/gstack。

https://x.com/garrytan/status/2138824894683271242

https://x.com/garrytan/status/2138825052661711159

https://github.com/garrytan/gstack

**Swyx (Latent Space / AI Engineer)**

Latent Space / AI Engineer builder Swyx demos Grok 5 one-shotting “explain how a car works,” calling out that Tristan Truell and Aman Sanger “cooked,” against Latent Space’s Grok 5 frontier writeup (early beta after a Dec 12 start, strong jumps vs Grok 4.7, and “not nerfed for AI work” as a launch feature).

Latent Space / AI Engineer 的 Swyx 演示 Grok 5 一发打出 “explain how a car works”，并点赞 Tristan Truell 与 Aman Sanger “cooked”；背景是 Latent Space 的 Grok 5 前沿报道（12 月 12 日开训后进入 early beta、相对 Grok 4.7 大幅跃升，以及 “not nerfed for AI work” 成为上线卖点）。

https://x.com/swyx/status/2138852796338524384

https://x.com/LatentSpace/status/2138821705309241763

https://latent.space/p/ainews-grok-5/

**Matt Turck (FirstMark / MAD Podcast)**

FirstMark VC and MAD Podcast host Matt Turck says Ivan Burazin got flak for last holiday’s brag, but the 2026/27 holidays prove he was onto something: Daytona’s 2026 wrapped cites 70x revenue, an $84M raise and unicorn status, declined acquisitions, a platform rebuild, f10 customers, and helping make sandboxes mainstream.

FirstMark VC、MAD Podcast 主持 Matt Turck 说 Ivan Burazin 去年假期晒成绩被喷，但 2026/27 假期证明他嗅到了真东西：Daytona 的 2026 wrapped 写到收入 70 倍、募资 $84M 并成独角兽、拒绝收购、重建平台、拿下 f10 客户，以及推动 sandboxes 主流化。

https://x.com/mattturck/status/2138712457728172170

https://x.com/ivanburazin/status/2138683605320679845

**Zara Zhang (Pomelo)**

Pomelo builder Zara Zhang highlights one of the best use cases she has seen for Muse, sharing a screenshot of the product in action.

Pomelo 的 Zara Zhang 展示她认为 Muse 最好的用例之一，并配上产品实操截图。

https://x.com/zarazhangrui/status/2138751899969245523

## PODCASTS

**Latent Space / Creating Luck and Latent Space ft Gergely Orosz and 2026 Greatest Hits (Year in Review)**

The Takeaway: Swyx’s career system is not “be lucky,” it is manufacturing luck on purpose: learn in public, widen surface area, get specifically prepared, then become magnetic enough that mentors and collaborators come to you, which is also the operating system behind Latent Space and AI Engineer.

要点：Swyx 的职业系统不是“运气好”，而是主动制造运气：公开学习、扩大表面积、针对性地准备，再变成足够有磁力、让导师与合作者主动找上门；这也是 Latent Space 与 AI Engineer 背后的操作系统。

In a year-end Latent Space special, Swyx first appears as guest on Pragmatic Engineer Gergely Orosz’s show, then returns to studio for a 2026 recap. Gergely anchors on the Learn in Public essay: most people lurk and consume; the habit that compounds is “creating learning exhaust” (blogs, talks, videos, newsletters) in public rather than in Slack/Discord walled gardens, making the thing you wish you had found while learning. From How to Create Luck, Swyx rejects fatalistic lucky/unlucky binaries and walks four levels: expand luck surface area by doing and telling more; specific preparation (the penicillin pattern: years looking for a bacteria-killing enzyme made the mold noticeable); and magnetic luck, where inbound brand pulls opportunity, as when a Concurrent React breakdown got Dan Abramov’s signal boost and more work followed. He frames AI Engineer as intentional pattern-copy of earlier forks (mobile, React, cloud native, data engineering), including explicitly copying Max Beauchemin’s “Rise of the Data Engineer” into “Rise of the AI Engineer,” and argues AI labs need a game-dev-like sharing culture so knowledge is not trapped only inside lab Dev Days.

在 Latent Space 年终特辑里，Swyx 先作为嘉宾出现在 Pragmatic Engineer 的 Gergely Orosz 节目中，再回到工作室做 2026 复盘。Gergely 锚定 Learn in Public：多数人潜水消费；真正复利的习惯是公开制造 “learning exhaust”（博客、演讲、视频、newsletter），而不是闷在 Slack/Discord 围墙花园，去做你学习时希望自己能找到的东西。从 How to Create Luck 出发，Swyx 拒绝“幸运/不幸运”的宿命二分，并走完四层：靠多做事、多告诉别人来扩大 luck surface area；specific preparation（青霉素模式：多年寻找杀菌酶，才让那块霉菌变得可见）；以及 magnetic luck，用 inbound 品牌把机会吸过来，就像 Concurrent React 拆解被 Dan Abramov 转发后带来更多工作。他把 AI Engineer 当成对更早分支（mobile、React、cloud native、data engineering）的有意复刻，包括明确把 Max Beauchemin 的 “Rise of the Data Engineer” 抄成 “Rise of the AI Engineer”，并主张 AI 实验室需要类似游戏开发的分享文化，别让知识只锁在 lab 的 Dev Day 里。

Part two is the numbers and editorial stance: 134 episodes / 153 hours in 2026 (up from 50 → 57 → 82 across prior years), about 565k YouTube subscribers, 7.5M lifetime views, 200k newsletter subscribers, presence in 48 countries, and a deliberate refusal to dumb down for YouTube growth (“we would be more popular if we were dumber”). Top episodes he calls out include Cerebras CTO Sean Li (CS-4/CS-5, Hawk/Jalapeño, OpenAI inference), the first Jev pod with Diogo, Richard Socher on recursive intelligence, Periodic Labs, Mark Chen’s OpenAI cooking episode, Claude Code and Grok bot, June of Simili, and OpenAI Dev Day. Closing north star: “news you can use,” sitting between Twitter cacophony and private lab Slack essays, exporting SF AI-engineering culture as anthropology as much as tech. Quote that sticks: “My entire worldview changed when I realized that luck can be created. More precisely, you can actively create optimal conditions for lucky things to happen to you.”

下半场是数据与编辑立场：2026 年 134 期 / 153 小时（前几年从 50 → 57 → 82），约 56.5 万 YouTube 订阅、750 万终身播放、20 万 newsletter 订阅、覆盖 48 个国家，并刻意拒绝为 YouTube 增长变蠢（“如果我们更蠢会更受欢迎”）。他点名的年度头部节目包括 Cerebras CTO Sean Li（CS-4/CS-5、Hawk/Jalapeño、OpenAI 推理）、与 Diogo 的第一期 Jev、Richard Socher 的 recursive intelligence、Periodic Labs、Mark Chen 的 OpenAI cooking 期、Claude Code 与 Grok bot、Simili 的 June，以及 OpenAI Dev Day。收束北极星是 “news you can use”：站在 Twitter 嘈杂与私密 lab Slack 长文之间，把旧金山 AI engineering 文化当人类学也当技术向外输出。难忘原话：“My entire worldview changed when I realized that luck can be created. More precisely, you can actively create optimal conditions for lucky things to happen to you.”

https://www.youtube.com/watch?v=yqnEXp6Zsi0

https://latent.space/p/2026-recap/

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
