AI Builders Digest — 2026-12-29

## X / TWITTER

**Aaron Levie (CEO, Box)**

Box CEO Aaron Levie says the agent bitter lesson is real: scaffolding you build to make agents effective has a half-life unlike anything else in tech, and agent architectures get rewritten in fundamental ways every 3-6 months as new model capabilities erase the crutches. Two years ago the job was constraining agents to do precisely what you wanted; now the project is expanding what an agent can do safely. The fix is a highly flexible architecture with zero sentimentality: drop quarters or years of work the moment a model makes it unnecessary, or the old scaffolding will hinder performance.

Box CEO Aaron Levie 称 agent bitter lesson 是真的：为让 agents 有效而搭的 scaffolding，半衰期之短在科技里前所未见；模型新能力每隔 3-6 个月就会从根上改写 agent 架构、抹掉那些拐杖。两年前的工作是把 agents 约束到精确做你想要的事；现在的课题是安全地扩大 agent 能做的范围。解法是高度灵活的架构加零感伤：模型一让旧方案多余，就立刻丢掉花了几个季度甚至几年搭的东西，否则旧 scaffolding 只会拖累表现。

https://x.com/levie/status/2137398295471509893

**Guillermo Rauch (CEO, Vercel)**

Vercel CEO Guillermo Rauch teases that Vercel’s 2027 product lineup is “mouth-watering”: some long-requested pieces, some surprises, and a clear “let’s ship” posture into the new year.

Vercel CEO Guillermo Rauch 预告 Vercel 的 2027 产品线 “mouth-watering”：有人期待已久的功能，也有会让人意外的部分，并以明确的 “let’s ship” 姿态进入新年。

https://x.com/rauchg/status/2137429404385182045

**Peter Yang (AI tutorials)**

AI educator Peter Yang finds Claude Projects great for coding apps and games because you can push multiple features in parallel, but is less sure about it for knowledge work, where he often wants to go deep on a single thread.

AI 教育者 Peter Yang 觉得 Claude Projects 很适合写 app 和游戏，因为可以并行推进多个功能；但对 knowledge work 不太确定是否合适，因为他经常想在单条线程里挖深。

https://x.com/petergyang/status/2137393998381953215

**Thibault Sottiaux (Codex & ChatGPT, OpenAI)**

OpenAI Codex & ChatGPT builder Thibault Sottiaux crypticly notes that at 4pm PST “something was pressed,” and that it takes 10-15 minutes for the world to notice: another live ship / config flip signal from the OpenAI surface.

OpenAI Codex & ChatGPT 的 Thibault Sottiaux 用暗号式口吻说，太平洋时间下午 4 点 “有东西被按下了”，世界要 10-15 分钟才会察觉：又一次来自 OpenAI 产品面的上线 / 配置切换信号。

https://x.com/thsottiaux/status/2137338978378641753

**Amjad Masad (CEO, Replit)**

Replit CEO Amjad Masad quote-tweets a clip of streamer xQc running a virtual office that shows what each AI agent is working on across vibe-coded games, joking that someone “created a virtual H1-B body shop”: a blunt read on multi-agent work as visible staffing you can watch on a floor plan.

Replit CEO Amjad Masad 引用 streamer xQc 的虚拟办公室画面：能看到每个 AI agent 在 vibe-coded 游戏里各自在干什么，并调侃有人 “造了个虚拟 H1-B body shop”：把 multi-agent 工作直接读成可在平面图上盯着看的人力编制。

https://x.com/amasad/status/2137255081410220336

**Swyx (Latent Space / AI Engineer)**

Latent Space / AI Engineer builder Swyx highlights that Hacker News’s single-box architecture is unchanged for a decade while now serving about 70M visits/day from humans and agents: an old FreeBSD box (Xeon E5-2637 v4, mirrored SSDs for data / magnetic for logs) still carrying mixed human + agent traffic at internet scale.

Latent Space / AI Engineer 的 Swyx 指出，Hacker News 的单机架构十年未改，如今却要扛约每天 7000 万次来自人类与 agents 的访问：一台老 FreeBSD 机器（Xeon E5-2637 v4，数据盘镜像 SSD / 日志盘镜像机械盘）仍在互联网规模上同时服务人类与 agent 流量。

https://x.com/swyx/status/2137315027711643712

## PODCASTS

**Unsupervised Learning / Ep 100: The State of Compute With Sail CEO Neil Movva**

The Takeaway: Sail CEO Neil Movva refuses to chase Anthropic-level revenue per megawatt through enterprise stickiness features; he wants Sail to be the token factory for the world, while NVIDIA deliberately keeps a long-tail neocloud buyer base so hyperscalers cannot vacuum all the chips.

要点：Sail CEO Neil Movva 不追 Anthropic 那种靠企业粘性打出来的每兆瓦收入；他要让 Sail 做世界的 token factory，而 NVIDIA 故意给长尾 neocloud 买家留算力，避免 hyperscalers 吸走全部芯片。

Neil (Sail; ASR often “Sale Research”), with Redpoint’s Jacob Effron and Renee Shah, reads a compute market that looks shaken but has not cracked on price: even with whispers of overnight distressed GB300s and a class of demand vanishing, three-year data-center asking rates have not fallen, and prices are still climbing. Political friction against hulking facilities near people is pushing the industry toward modular data centers on the fringe, trading power and networking pain for approval speed. NVIDIA’s longer game, in his telling, is allocating maybe only half of compute to concentrated giants so thousands-of-chip neoclouds keep existing.

Neil（Sail；ASR 常念成 Sale Research）与 Redpoint 的 Jacob Effron、Renee Shah 一起看当下算力市场：表面上震荡，价格却没垮。即便有隔夜抛售 GB300、某类需求蒸发的传闻，三年期数据中心询价仍未下行，价格还在涨。靠近人口中心的巨型机房越来越难批，行业转向边缘的 modular data centers，用电力与网络的麻烦换审批速度。在他的叙事里，NVIDIA 打的是更长周期：大约只把一半算力分给集中巨头，好让上千卡规模的 neocloud 还能活着。

On chips, he is blunt that the block diagrams have converged (systolic array, memory movers, vector cores) and that the scarce IP is tape-out correctness, a sane programming model, rack-scale networking, and financing. OpenAI’s Jalapeno story, with Broadcom deep in the design, is less “magic chip” and more a rack-scale network that can rival NVLink for fast inference; chip startups that start from a polite 2x paper win will often ship at half of NVIDIA by the time they tape out, so they need a radical 10x on paper to land at a real 2x. TSMC, he says, acts almost like a central bank by keeping wafer starts tight, while capital-rich buyers corner HBM. Memorable line: “I will let them do that hard work, and I will focus on being the token factory for the world.”

谈芯片时他很直白：框图已经收敛（systolic array、memory movers、vector cores），真正稀缺的 IP 是 tape-out 正确性、好用的编程模型、机架级网络，以及融资能力。OpenAI 的 Jalapeno（Broadcom 深度参与）与其说是魔法芯片，不如说是一套能和 NVLink 拼快速推理的 rack-scale network；芯片创业公司若只从纸面 2x 起步，等到 tape out 往往只剩 NVIDIA 一半性能，所以纸面上要敢打 10x，落地才可能剩真 2x。他说 TSMC 几乎像中央银行一样把 wafer starts 收得很紧，而资本充裕的买家则在抢 HBM。金句：“I will let them do that hard work, and I will focus on being the token factory for the world.”

https://www.youtube.com/watch?v=1MBBvIXVrUQ

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
