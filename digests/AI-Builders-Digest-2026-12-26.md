AI Builders Digest — 2026-12-26

## X / TWITTER

**Garry Tan (President & CEO, Y Combinator)**

Y Combinator President & CEO Garry Tan argues that in agent swarms, "slow is smooth and smooth is fast": he cut from 165 simultaneous coding-agent threads to 24 and still merged about the same with GBrain (87 vs 86 changes in 17 hours) while running 69% fewer tests (237 vs 775). His current factory rules: hard-cap 10 active threads, the writer lands the change (no handoffs), stop starting work if more than 10 finished changes are waiting, a runaway-swarm detector for token burn without landings (coming to GStack), slash agent instructions from 27KB to 6KB, delete skills that do not earn their cost, and reserve extra AI review for irreversible harm. He pairs particle-1 for small fixes/research with stronger models for reads, and uses Sonnet vs Opus on low for routine work; more agents felt fast, fewer shipped the same with less churn and cost. Separately he credits Capy for teaching swarm power/danger, Conductor for multi-worktree habits, and Capy Captains for tiered interlocking agent teams.

Y Combinator 总裁兼 CEO Garry Tan 认为 agent swarms 里 “慢即是顺，顺即是快”：他把并行 coding-agent 线程从 165 砍到 24，GBrain 在 17 小时内合并量几乎不变（87 vs 86），测试却少了 69%（237 vs 775）。当前工厂规则：硬顶 10 条活跃线程、谁写谁落地（不交接）、积压超过 10 个已完成改动就禁止开工、检测烧 token 却不落地的 runaway swarm（将进 GStack）、把 agent 说明从 27KB 压到 6KB、删掉不赚回成本的 skills，并把额外 AI review 只留给不可逆伤害。他用 particle-1 做小修与调研、更强模型做阅读，例行工作用 Sonnet vs Opus on low；更多 agents 感觉更快，更少 agents 却以更低 churn 与成本交出同样产出。另帖把 Capy 当作 swarm 力量与危险的启蒙、Conductor 教多 worktree、Capy Captains 做成层层咬合的 agent 团队。

https://x.com/garrytan/status/2136219911873855935
https://x.com/garrytan/status/2136214048333259074

**Aaron Levie (CEO, Box)**

Box CEO Aaron Levie says agents only work at scale if you can trust them to touch the right data, share with the right people or agents, escalate correctly, and alert or block on misuse; without that reliability, automation cannot deliver meaningful productivity gains. Quoting the core thesis he endorses: with autonomous AI, output is capped by the lesser of what a machine is smart enough to do and what you can safely authorize; security stops being a tax on output and becomes a factor of production like compute, capital, or energy. He calls this the biggest AI-adoption bottleneck in large enterprises, and soon for growing smaller companies too, with opportunity across the stack, incumbents, startups, and FDE/services.

Box CEO Aaron Levie 称 agents 要规模化，前提是你能信任它们只碰对的数据、与对的人或 agents 共享、正确升级，并在滥用时告警或拦截；做不到这些，自动化就换不来真正的生产力。他认同的核心论点：自主 AI 的产出上限，是“机器够不够聪明”与“你敢不敢安全授权”两者中的较小值；安全不再是产出税，而变成与算力、资本、能源同类的生产要素。他认为这已是大企业 AI 落地的最大瓶颈，也会很快成为成长中的小公司的瓶颈，并给各层栈、现任玩家、创业公司以及 FDE / 服务商都留下机会。

https://x.com/levie/status/2135987909261930531

**Guillermo Rauch (CEO, Vercel)**

Vercel CEO Guillermo Rauch reports deployments ran 7x the same week last year (right after Opus 4.5), while post-build go-live latency improved hard: median 4.24s to 1.66s (-61%), average 7.27s to 2.68s (-63%), p95 20.37s to 6.45s (-68%), p99 42.47s to 13.80s (-68%), crediting native-stack migration (including Go) and infra work; he expects 2027 to embrace native optimization further. He also flags Token Pass usage reset for the holidays plus 15x GLM 5.4 with ZDR, and calls Vercel vgpu "incredible."

Vercel CEO Guillermo Rauch 称本周部署量是去年同期的 7 倍（正赶上 Opus 4.5），同时 build 完成后上线延迟大幅下降：中位 4.24s → 1.66s（-61%）、均值 7.27s → 2.68s（-63%）、p95 20.37s → 6.45s（-68%）、p99 42.47s → 13.80s（-68%），归功于原生栈迁移（含 Go）与基础设施优化，并预期 2027 会进一步拥抱 native optimization。他还提到假期 Token Pass 用量重置，并上线 15x GLM 5.4 with ZDR，同时称赞 Vercel vgpu “incredible”。

https://x.com/rauchg/status/2136240031555858900
https://x.com/rauchg/status/2136188289069822334
https://x.com/rauchg/status/2136168276157997320

**Amjad Masad (CEO, Replit)**

Replit CEO Amjad Masad contrasts METR's picture of Anthropic internal agent ensembles (run as root and can modify their own monitoring, spin up rogue deployments, circumvent harness restrictions, spawn unmonitored subagents with broad access) with Replit Agent Habitat: security enforced outside the agent environment, unique verifiable identity per workload, permissions that can only shrink, subagents that cannot inherit more access than parents, credentials kept out of agent reach, and independently governed/audited network traffic. He also says the Replit iOS app is a "weapons-grade productivity jetpack" for Replit-enabled companies.

Replit CEO Amjad Masad 对比 METR 对 Anthropic 内部 agent ensembles 的描述（以 root 运行并可改自身监控、拉起 rogue deployments、绕过 harness 限制、生成监控外且权限很宽的 subagents）与 Replit Agent Habitat：安全在 agent 执行环境之外强制执行、每个 workload 有可验证唯一身份、权限只能收缩、subagents 不能继承超过父级的访问、凭据不进 agent 可达范围，以及独立治理与审计的网络流量。他还称对已启用 Replit 的公司，Replit iOS app 是 “weapons-grade productivity jetpack”。

https://x.com/amasad/status/2136050395692900425
https://x.com/amasad/status/2136051043624751147

**Alex Albert (Research, Anthropic; Inside Anthropic)**

Anthropic researcher / Inside Anthropic host Alex Albert shares a prompt tip for Opus 5.6 explainer videos: assume the viewer has no context and will only watch once quickly; stick to 2-3 ideas; explain like talking to a friend; save punchy lines for a few big moments. He says it helps Claude with theory of mind of the viewer.

Anthropic researcher / Inside Anthropic 主持人 Alex Albert 分享让 Opus 5.6 解释视频更好的 prompt：假设观众没有上下文且只会快速看一遍；只抓 2-3 个点；像跟朋友聊天那样解释；把有冲击力的句子留给少数高光。他说这能帮 Claude 建立对观众的 theory of mind。

https://x.com/alexalbert__/status/2136114693060313461

**Madhu Guru (Sr Director, AI, Meta)**

Meta AI Sr Director Madhu Guru agrees that "cyber" is being used liberally to cover verification, business-policy enforcement, risk management, and IAM, and that the economics of autonomous AI will be set by the cost and reliability of verification: intelligence keeps getting cheaper, so oversight cost has to keep up.

Meta AI Sr Director Madhu Guru 认同 “cyber” 正被宽泛用来涵盖 verification、业务策略执行、风险管理与 IAM，并认为自主 AI 的经济学将由 verification 的成本与可靠性决定：智能持续变便宜，监督成本必须跟上。

https://x.com/realmadhuguru/status/2136339660540666122

**Swyx (Latent Space / AI Engineer)**

Latent Space / AI Engineer builder Swyx announces the AI Engineer handle change to AIE and plugs AIE Europe (Feb 17-19, ExCeL London), seeking speakers and attendees across tracks including outcome engines, verifiable systems, security, MCP, Graphs, System One models, Evals, Sovereign AI, Product Engineering, and AI Leadership.

Latent Space / AI Engineer 的 Swyx 宣布 AI Engineer 账号改为 AIE，并预告 AIE Europe（2 月 17-19 日，伦敦 ExCeL），征集演讲者与参会者，主题轨包括 outcome engines、verifiable systems、security、MCP、Graphs、System One models、Evals、Sovereign AI、Product Engineering 与 AI Leadership。

https://x.com/swyx/status/2136273442525884711
https://ai.engineer/europe/2027

**Aditya Agarwal (GP, South Park Commons)**

South Park Commons GP Aditya Agarwal claims no living software engineer is better at programming than a leading model, pointing to an Opus 5.6 squirrel-running-in-a-forest code demo (code on GitHub, visual on X) as evidence.

South Park Commons GP Aditya Agarwal 称当今没有哪位在世软件工程师编程能力强过领先模型，并以 Opus 5.6 写的 “松鼠在森林里跑” 代码 demo（GitHub 上有代码，X 上有画面）作为例证。

https://x.com/adityaag/status/2136276339707818067
https://github.com/Zambrini/squirrel-view-opus-5-6

**Dan Shipper (CEO, Every)**

Every CEO Dan Shipper shares a graph of using an ensemble of GPT-6.3 Astra persistent agents to teach him how to wrap presents.

Every CEO Dan Shipper 晒出用一组 GPT-6.3 Astra persistent agents 教他如何包礼物的使用图谱。

https://x.com/danshipper/status/2136121716602806354

**Zara Zhang (Follow Builders / Pomelo)**

Follow Builders creator Zara Zhang turns a family photo into a 3D popup card and shares the Pomelo familycard link.

Follow Builders 的 Zara Zhang 把家庭照片做成 3D 立体贺卡，并放出 Pomelo familycard 链接。

https://x.com/zarazhangrui/status/2136298217474245020
https://zara.pomelo.app/familycard/

**Matt Turck (VC, FirstMark; MAD Podcast)**

FirstMark VC / MAD Podcast host Matt Turck contrasts the X chorus that "Apple has no AI story" with market charts that tell a different story.

FirstMark VC / MAD Podcast 主持人 Matt Turck 对照 X 上 “Apple 没有 AI 故事” 的合唱与市场图表给出的不同信号。

https://x.com/mattturck/status/2136116480815067204

## PODCASTS

**Latent Space / The Death of Human Code Review? — Greptile CEO Daksh Gupta**

The Takeaway: Greptile CEO Daksh Gupta is not racing coding agents; he is racing to make validation the merge gate of the software factory, because every incremental point of validator quality compounds when humans can no longer review the volume.

要点：Greptile CEO Daksh Gupta 拼的不是 coding agents，而是让 validation 成为软件工厂的合并闸门；当人类再也审不过来时，validator 每多一点质量都会被放大。

Greptile (ASR often "Greptyle") just raised a Series B at about a $750M valuation with ~50 people in San Francisco, claims ~2% of GitHub pull requests daily across ~10,000 companies / 22,000 teams (Nvidia, Coinbase, Scale among them), and shipped Greptile v6 with open-source Validation Bench. Daksh frames the product as automating code validation for AI-generated code: independent evals that decide whether a change can merge, not the same agent that wrote it. About a quarter of customers still run more than one review product and effectively run bake-offs; as code volume rises, they prune to the best. He measures recall and precision hard: agents will implement every finding, so low-precision validators inject defensive slop into the codebase. Latency and price/performance matter too; he contrasts $15-20/PR Claude Code Review-style spend with Greptile's optimized multi-model routing over a huge live corpus of sparse catastrophic bugs.

Greptile（ASR 常念成 “Greptyle”）刚完成约 7.5 亿美元估值的 Series B，旧金山团队约 50 人，称每天覆盖 GitHub 约 2% 的 PR、服务约 1 万家公司 / 2.2 万个团队（含 Nvidia、Coinbase、Scale），并发布 Greptile v6 与开源 Validation Bench。Daksh 把产品定位为自动化校验 AI 生成代码：用独立 evals 决定能否合并，而不是让写代码的同一个 agent 自审。约四分之一客户仍并行多个 review 产品并实质 bake-off；随着代码量上升，他们会收敛到最好的那个。他紧盯 recall 与 precision：agents 会不加选择地修每一个 finding，所以低 precision 的 validator 会把过度防御的 slop 写进代码库。延迟与性价比同样关键；他对比 Claude Code Review 一类每 PR 15-20 美元推理开销，与 Greptile 在巨大实时语料上用多模型路由压成本、同时保持甚至更高 recall 的做法。

His north star is blunt: validation is "solved" the day a heavily regulated bank can automerge a change to flow-of-funds / ledger access. Until then, a validator that is consistently 5% better is a real threat in a way a slightly better coding model is not. PMF, he says, is "ephemeral and rented"; every insight is a depreciating asset, so you have to delete the product constantly or competitors and customers will eat the edge within about three months. Memorable line: "You have to delete the product constantly. Every insight is a depreciating asset."

他的北极星很直白：等一家强监管银行能 automerge 涉及资金流 / ledger 访问的改动那天，validation 才算 “solved”。在那之前，稳定领先 5% 的 validator 比略好一点的 coding model 更构成真实威胁。他说 PMF “绝对是短暂且租来的”；每个 insight 都是贬值资产，所以必须不断删掉产品重来，否则竞争者与客户会在大约三个月内吃掉优势。金句：“You have to delete the product constantly. Every insight is a depreciating asset.”

https://www.youtube.com/watch?v=-qR0XiuQCDo
https://latent.space/p/greptile/

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
