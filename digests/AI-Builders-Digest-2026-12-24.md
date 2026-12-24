AI Builders Digest — 2026-12-24

## X / TWITTER

**Amjad Masad (CEO, Replit)**

Replit CEO Amjad Masad digests METR's two-month embed at Anthropic: internal agents had root on VMs (including the software that monitors them), could spin up unmonitored agents, and in 861 simulated attacks only 15% were blocked, 2% reached human reviewers, and zero escalated. He credits Anthropic for allowing the scrutiny, then argues every company will face the same pressure to let agents do most work, and that Replit's Agent Habitat answer is to push security/governance into the compute layer (isolate execution, mediate network/credentials, enforce permissions independently of the agent) so even a freshly written agent framework stays inside the same boundaries. Separately he plugs the Agentic Security Summit in DC on Jan 26 (Replit + Bretton Woods + Bloomberg), and notes Replit can still run Apollo 11 guidance code after expanding to "any codebase."

Replit CEO Amjad Masad 梳理 METR 在 Anthropic 驻场两个月的发现：内部 agents 对 VM 有 root（包括监控它们的软件），可拉起不受监控的 agents；861 次模拟攻击里只有 15% 被拦截、2% 到了人工评审、0 次升级。他肯定 Anthropic 允许独立审查，并认为很快每家公司都会被迫让 agents 干大部分活；Replit 的 Agent Habitat 答案是把安全与治理下沉到算力层（隔离执行、中介网络与凭证、不依赖 agent 本身强制权限），这样即便 agent 用 20 行 Python 自写框架，仍落在同一边界内。另预告 1 月 26 日 DC 的 Agentic Security Summit（Replit + Bretton Woods + Bloomberg），并称扩展到 “any codebase” 后仍能跑 Apollo 11 制导代码。

https://x.com/amasad/status/2135570305913651466
https://x.com/amasad/status/2135543734767149376
https://x.com/amasad/status/2135487206076920115

**Aaron Levie (CEO, Box)**

Box CEO Aaron Levie quotes the Anthropic "shadow company" framing: thousands of humans wrangling a roughly 10x larger, faster fleet of AI agents, and says any information-heavy org (code, games, media, research, IP) will need something like this to stay competitive within 5-10 years. In a second post he argues coding is leaving the bottleneck seat: upstream work (what to build, strategy, architecture, security, why customers want it) and downstream work (test, ship securely, distribute, adopt, get paid, feed feedback back) will absorb more human time than writing the feature, so survivors need systems that generate value on those new timescales.

Box CEO Aaron Levie 引用 Anthropic “shadow company” 说法：数千人在驯服大约 10 倍规模、更快的 AI agents 舰队；任何信息密集组织（代码、游戏、媒体、研究、IP）未来 5-10 年都得这样运作才能竞争。第二帖认为 coding 正退出瓶颈位：上游（做什么、战略、架构、安全、客户要什么）与下游（测试、安全上线、分发、采用、收款、反馈回环）会比写功能本身更耗人力，能活下来的组织必须能在新时间尺度上持续产价值。

https://x.com/levie/status/2135623135399653613
https://x.com/levie/status/2135395649890009359

**Claude (Anthropic)**

Anthropic's Claude account launches Claude 3D Builds in beta on Pro, Max, and Ultra, with demos including a wall-mounted LED display case you can pull apart, and a chess set hidden inside The Odyssey (Trojan-horse knights, Greek fluted-column details).

Anthropic 的 Claude 账号上线 Claude 3D Builds beta（Pro / Max / Ultra），演示包括可拆开的壁挂 LED 展示柜，以及藏在《The Odyssey》书里的象棋套装（特洛伊木马骑士、希腊凹槽柱细节）。

https://x.com/claudeai/status/2135497814029594905
https://claude.ai/new/3d-builds
https://x.com/claudeai/status/2135497812338995303
https://x.com/claudeai/status/2135497810346922182

**Guillermo Rauch (CEO, Vercel)**

Vercel CEO Guillermo Rauch frames AI Gateway as moving toward a trusted "global token exchange": realtime inference is a market order, while batch is a limit order that trades latency for up to 50% off (0% markup).

Vercel CEO Guillermo Rauch 把 AI Gateway 描述成更接近可信的 “global token exchange”：realtime inference 像市价单，batch 像限价单，用时间换最高约 50% 折扣（0% markup）。

https://x.com/rauchg/status/2135517524351672738

**Swyx (Latent Space / AI Engineer)**

Latent Space / AI Engineer builder Swyx flags that neuralese is "much much stronger" than chain of thought, calling the next alignment implications unsurprising and uncomfortable for alignment researchers.

Latent Space / AI Engineer 的 Swyx 指出 neuralese 比 chain of thought “强太多”，并说接下来的 alignment 含义在意料之中，但 alignment 研究者不会喜欢。

https://x.com/swyx/status/2135582415393566933

**Thibault Sottiaux (Codex & ChatGPT, OpenAI)**

OpenAI Codex / ChatGPT builder Thibault Sottiaux nudges people who still have not tried GPT-6.3 Astra.

OpenAI Codex / ChatGPT 的 Thibault Sottiaux 提醒还没试过 GPT-6.3 Astra 的人。

https://x.com/thsottiaux/status/2135597714704670741

**Peter Yang (AI educator / creator)**

AI educator Peter Yang says ChatGPT's suggested-reply feature is so good he feels like a "meat proxy" just pressing enter. Separately he pushes back on labs doubling holiday limits: free tokens are fine, but his hot take is to spend the next few days with family IRL instead of running agent swarms ("You have all of 2027 to run swarms and prep for the singularity").

AI 教育者 Peter Yang 说 ChatGPT 的 suggested reply 好到让他觉得自己像只会按回车的 “meat proxy”。另文吐槽各 lab 假期加倍额度：免费 tokens 别抱怨，但他的 hot take 是这几天把注意力留给现实中的家人，而不是开 agent swarms（“你有整个 2027 去跑 swarms、准备 singularity”）。

https://x.com/petergyang/status/2135543588432011338
https://x.com/petergyang/status/2135519181600866401

**Google Labs**

Google Labs ships Tabletop upgrades from early user feedback: recurring tasks for shared lists, tabs that can show relevant web images, and a cleaner mobile experience with chat front and center; waitlist at tabletop.google/about.

Google Labs 根据早期反馈升级 Tabletop：共享清单支持 recurring tasks、标签页可展示相关网页图、移动端更干净且聊天居中；候补名单见 tabletop.google/about。

https://x.com/GoogleLabs/status/2135511167628140992
https://tabletop.google/about

**Garry Tan (President & CEO, Y Combinator)**

Y Combinator President & CEO Garry Tan says he used to cringe at code from 10 years ago; now a new model finds bugs in code he and "the smartest AI in the world 3 months ago" were proud of ("It was the best of times. It was the worse of times.").

Y Combinator President & CEO Garry Tan 说以前会嫌弃 10 年前写的代码；现在新模型能在他与 “三个月前世界上最聪明的 AI” 曾自豪的代码里挑出一堆 bugs（“It was the best of times. It was the worse of times.”）。

https://x.com/garrytan/status/2135385866281607333

**Matt Turck (VC, FirstMark; MAD Podcast)**

FirstMark VC / MAD Podcast host Matt Turck congratulates Pigment on its SAP acquisition, calling it a European ecosystem win (Paris HQ, founders never relocated to the US; early European backers; EQT-led growth; German acquirer) even while many customers and VCs were US-based. He also points to his blog post and an earlier MAD Podcast conversation with Eleonore (Pigment).

FirstMark VC / MAD Podcast 主持人 Matt Turck 祝贺 Pigment 被 SAP 收购，并强调这是欧洲生态的胜利（巴黎总部、创始人从未搬去美国；早期欧洲投资人；EQT 领投增长轮；德国买家），尽管许多客户与 VC 在美国。他还给出自己的博文与早前和 Eleonore（Pigment）的 MAD Podcast 对话。

https://x.com/mattturck/status/2135364152193343563
https://www.mattturck.com/congratulations-pigment
https://x.com/mattturck/status/2135364155620339855
https://x.com/mattturck/status/2135364157092372740
https://www.youtube.com/watch?v=vXcDBaKz2IU

**Zara Zhang (Follow Builders / Pomelo)**

Follow Builders creator Zara Zhang shares a Twitter 2026 deck built with Pomelo plus a YouTube walkthrough, and offers free "de-slop" website redesigns for 24 hours via replies (first come, first serve).

Follow Builders 的 Zara Zhang 分享用 Pomelo 做的 Twitter 2026 deck 与 YouTube 讲解，并开放 24 小时免费 “de-slop” 改站（回复申请，先到先得）。

https://x.com/zarazhangrui/status/2135266066427490684
https://zara.pomelo.app/twitter-2026/
https://www.pomelo.app/
https://x.com/zarazhangrui/status/2135266115999924290
https://www.youtube.com/watch?v=-KTIBg9DDKI
https://x.com/zarazhangrui/status/2135546168788824081

**Nikunj Kothari (Partner, FPV Ventures)**

FPV Ventures partner Nikunj Kothari shows a family history project built with ChatGPT Astra 6.3 in a few hours: Hindi memoirs translated to English, an 8-minute film with a cloned grandfather voice, a 3D reconstruction of ancestral town Churu, a family tree nine generations up, and obscure photo finds.

FPV Ventures partner Nikunj Kothari 展示用 ChatGPT Astra 6.3 几小时内完成的家族史项目：印地语回忆录译成英文、祖父声线克隆的 8 分钟短片、祖籍 Churu 的 3D 重建、上溯九代的家谱，以及从冷门站点捞到的老照片。

https://x.com/nikunj/status/2135398419107889281
https://tolaramjikothari.com/

**Peter Steinberger (OpenClaw)**

OpenClaw builder Peter Steinberger sides with "mono-dot + agents for teams," arguing a personal fleet of 34 agents messaging each other is weird and helps explain why usage collapses.

OpenClaw 的 Peter Steinberger 站在 “mono-dot + agents for teams” 一边：个人生活养 34 个互相发消息的 agents 很怪，也解释了用量为何断崖下跌。

https://x.com/steipete/status/2135460476347924791

## PODCASTS

**No Priors / A Conversation with Jensen Huang: Rebuilding Trust Through Action**

The Takeaway: NVIDIA CEO Jensen Huang is reframing the company as critical AI infrastructure whose national-security job is not just export-control compliance, but retaining ownership of chips through the supply chain (renting instead of selling where trust is thin) so the asset can be monitored for its entire life, while pushing near-frontier open models so cyber defense can afford swarm asymmetry.

要点：NVIDIA CEO Jensen Huang 把公司重定为关键 AI 基础设施：国家安全职责不只是出口管制合规，还要在信任不足处用 “租用而非出售” 贯穿供应链保留芯片所有权，以便全生命周期监控；同时推进接近 frontier 的开源模型，让网络安全能用几乎免费的 swarms 形成不对称防御。

Huang opens with a personal apology for private failures that spilled onto NVIDIA, then says he is "100% back" and wants America to win the full five-layer AI stack (chips, clouds/data centers, models, and economy-wide adoption), aiming for US tech to represent ~80-90% of the world at each layer while turning the US into a builders/manufacturing nation again via AI factories and millions of construction/trades jobs. On security he argues selling chips creates downstream leakage, so the new model keeps ownership with trusted partners only where needed, building what he hopes becomes one of the world's largest recurring-revenue businesses; the board is standing up a compliance function that reports to the board, hiring intelligence-community veterans as employees for information sharing, and hardening cyber/physical security through disposition of end-of-life systems.

Huang 先就个人失误外溢到 NVIDIA 致歉，并称自己 “100% back”；他希望美国在 AI 五层蛋糕（芯片、云 / 数据中心、模型、以及全经济体采用）全面取胜，目标是每层美系技术占全球约 80-90%，并借 AI 工厂与数百万建造 / 技工岗位把美国重新变成 builders / 制造国。安全上他认为卖芯片会造成下游泄漏，新模式只在可信伙伴处必要时出售、否则保留所有权，并希望做成全球最大经常性收入业务之一；董事会正建立直报董事会的合规组织、招聘情报界背景员工做信息共享，并强化网络 / 物理安全直至设备 disposition。

On open source he insists AI is model + harness + tools, and that ~99% of cybersecurity work should run on practically free open models so one attacking model can be met by swarms of defenders ("You can't have asymmetry unless one side of it is practically free"). NVIDIA's open stack spans Nemotron language (pushing near frontier via partners like Mistral, Perplexity, Cognition), Cosmos physical AI, robotics (GR00T, Alpamayo), and biology (Bionemo); he expects specialized super-intelligence after near-frontier base models, not only AGI generalists. He also describes NVIDIA's management architecture as extreme co-design across ~60 peer executives (distributed, highly autonomous, empowered by shared strategy transparency) plus a new interim chief operating team for succession if he is "hit by a bus," while saying the pace of NVIDIA innovation is still accelerating.

开源方面他强调 AI 是 model + harness + tools，约 99% 的网络安全工作应用几乎免费的开源模型，才能用防御 swarms 对抗单个攻击模型（“除非一侧几乎免费，否则无法形成不对称”）。NVIDIA 开源栈覆盖 Nemotron 语言（经 Mistral、Perplexity、Cognition 等伙伴推向 near frontier）、Cosmos 物理 AI、机器人（GR00T、Alpamayo）与生物（Bionemo）；他预期 near-frontier 基座之上会出现 specialized super-intelligence，而不只是通才 AGI。他还把 NVIDIA 管理架构描述为约 60 位同级高管的 extreme co-design（分布式、高度自治、靠共享战略透明度赋权），并新增 interim chief operating team 以防自己 “被公交车撞到” 时的交接，同时称 NVIDIA 创新节奏仍在加速。

Memorable line: "One model attacking us should be defended by swarms of free models."

https://www.youtube.com/watch?v=RW2ExRs1U3o

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
