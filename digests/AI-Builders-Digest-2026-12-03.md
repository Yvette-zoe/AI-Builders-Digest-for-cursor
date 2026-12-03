AI Builders Digest — 2026-12-03

## X / TWITTER

**Swyx (Latent Space / AI Engineer)**

Swyx calls Gemini Neon the best performance engineer he has used: two prompts ("find speed issues" and "fix for perf and perceived perf") go far, and the $200/mo Unlimited plan makes that practically free at the margin, though he still prefers Codex for computer use. He also published an eight-pattern checklist for why full-stack AI/media apps feel slow: over-eager React.lazy on tiny dialogs, auth/DB middleware taxing every byte including media Range requests, treating immutable media as no-cache mutable, startup useEffect fan-out and polling loops, background traffic starving foreground clicks, serial I/O and cold starts on the AI path, re-paying multimodal extraction on every generation, and missing stale-while-revalidate / optimistic UI / progressive output scaffolding. Separately he plugs Latent Space's Google DeepMind Gemini 4 post-training conversation.

Swyx 称 Gemini Neon 是用过最好的性能工程师：两句 prompt（「找速度问题」和「为 perf 与 perceived perf 打分」）就能干很多活，而 $200/月 Unlimited 计划让这几乎边际免费；不过 computer use 他仍更看好 Codex。他还整理了全栈 AI/媒体应用变慢的八种复发模式：对小弹窗过度 React.lazy、auth/DB 中间件抽税到每个字节（含媒体 Range）、把不可变媒体当 no-cache 可变、启动时 useEffect 扇出与轮询环、后台流量饿死前台点击、AI 路径上串行 I/O 与冷启动、每次生成重复付多模态抽取成本，以及缺少 stale-while-revalidate / optimistic UI / progressive output 脚手架。另外他安利了 Latent Space 与 Google DeepMind 聊 Gemini 4 post-training 的那期。

https://x.com/swyx/status/2127851987467444559
https://x.com/swyx/status/2127886875285463080
https://x.com/swyx/status/2127866793515688334
https://x.com/latentspacepod/status/2127866374819332408

**Thibault Sottiaux (Codex & ChatGPT, OpenAI)**

OpenAI Codex & ChatGPT builder Thibault Sottiaux (thsottiaux on X) says the prior global reset finally finished propagating, and the next reset will be "by EOD" rather than a fixed clock time, to leave a little operational flexibility.

OpenAI Codex & ChatGPT 构建者 Thibault Sottiaux（X 上为 thsottiaux）说上次 global reset 终于传播完成，下一次 reset 会改成「by EOD」而不是卡死某个钟点，好留一点操作弹性。

https://x.com/thsottiaux/status/2127987172976529572
https://x.com/thsottiaux/status/2127647342405054646

**Peter Yang (AI tutorials / creator)**

Peter Yang's hot take: whichever lab looks "worst" in AI rotates every few months or weeks (he still remembers people calling Gemini finished not long ago). OpenAI's 6.2 models are not his favorite, but he still ranks them best at browser / computer use, with a real shot at ads and shopping for free users. He doubles down from Japan-trip booking: Codex saving him from legacy website forms and busywork is a 99%-of-people use case, and he wants to know how you train a model to get that good.

Peter Yang 的热看法：AI 里「谁最惨」每隔几个月甚至几周就会轮换（他仍记得不久前还有人说 Gemini 完了）。OpenAI 的 6.2 模型不是他最爱，但 browser / computer use 仍是第一，而且对免费用户广告与购物产品有真实机会。他用日本行程订酒店餐厅再加一锤：Codex 帮他扛住 legacy 网站表单和杂活，这是 99% 人的场景，他也想弄清模型是怎么被训练到这么强的。

https://x.com/petergyang/status/2127875894249480476
https://x.com/petergyang/status/2127991805526634948

**Thariq Shihipar (OpenAI; formerly Claude Code)**

OpenAI's Thariq Shihipar (trq212 on X) quote-tweets Dwarkesh Patel on how you only understand an idea once you tease apart its tensions and conflicting audiences, then maps that onto agent coding: Agents.md should carry philosophy and core goals, not brittle step instructions, so agents can make design decisions on your behalf. The hard part is keeping the agent aligned with your continually evolving thinking; otherwise the product fills with conflicting ideas, the same failure mode as building with a misaligned human team.

OpenAI 的 Thariq Shihipar（X 上为 trq212）转评 Dwarkesh Patel：真正理解一个 idea，要先拆开其中的张力与不同受众的冲突诉求；再把这套映射到 agent coding：Agents.md 该写哲学与核心目标，而不是脆弱的逐步指令，好让 agents 能代你做设计决策。难的是让 agent 跟上你持续演化的思考；否则产品会堆满互相打架的想法，和带一支目标不对齐的人团队失败方式一样。

https://x.com/trq212/status/2127804889002566007
https://x.com/trq212/status/2127804890743193701
https://x.com/trq212/status/2127804892097994848
https://x.com/dwarkesh_sp/status/2127492331205234698

**Amjad Masad (CEO, Replit)**

Replit CEO Amjad Masad calls Amazon the most "China-coded" US tech company: diffusion above all else, relentless cost optimization, and monetization through infrastructure. On that framing, Amazon entering the open-weight model game "makes perfect sense," quoting Jeff Bezos.

Replit CEO Amjad Masad 称 Amazon 是最「China-coded」的美国科技公司：扩散优先、极致控成本、靠基础设施变现。按这个逻辑，Amazon 进 open-weight 模型赛道「完全说得通」，并引用了 Jeff Bezos。

https://x.com/amasad/status/2127942418897191188
https://x.com/JeffBezos/status/2127828099622695164

**Guillermo Rauch (CEO, Vercel)**

Vercel CEO Guillermo Rauch quote-tweets Vercel Developers on Security Review Deep Scans across an entire codebase, and says you should run it on your repos: you will likely be shocked, and security will immediately become the company's top priority.

Vercel CEO Guillermo Rauch 转评 Vercel Developers 关于 Security Review 可对整个 codebase 跑 Deep Scans 的更新，并说你该在自己的仓库上跑一遍：大概率会被吓到，然后立刻把 security 提到公司第一优先级。

https://x.com/rauchg/status/2127953419788865985
https://x.com/vercel_dev/status/2127881504772817312

**Aaron Levie (CEO, Box)**

Alongside Box's Q3 print ($333M quarterly revenue, $1.7B RPO, ~$1.3B full-year guide), Box CEO Aaron Levie argues agents are leaving chat-for-answers and entering swarm / background deployment across enterprise workflows, reviewing data, conversations, documents, and code. The blocker is secure access to proprietary unstructured content (~90% of corporate data). He says agents will process and create 100X more of that data than people ever did, and Box is building the governance / extraction / agent-connect layer for that world, including recursive self-improvement showing up in labs as a reason the improvement rate keeps accelerating.

伴随 Box Q3 财报（季度收入 $333M、RPO $1.7B、全年指引约 $1.3B），Box CEO Aaron Levie 认为 agents 正在离开「聊天拿答案」，进入企业流程里的 swarm / 后台部署，审阅数据、对话、文档与代码。卡点是安全拿到专有非结构化内容（约占企业数据 90%）。他说 agents 将处理和创造的数据量是人的 100 倍，而 Box 在为这个世界做治理 / 抽取 / agent 连接层；他也将实验室里出现的 recursive self-improvement 视为改进速率持续加速的原因。

https://x.com/levie/status/2127974157589860732

**Ryo Lu (Designer; Cursor / Notion / Stripe)**

Ryo Lu's essay "software as a medium" (ryo.lu/journal/software-as-a-medium) argues that shipped features, versions, and even icon names go obsolete fast, but organizing ideas, gestures, and human-computer relationships outlive the binaries. Software is a mind virus: code gets concepts onto the machine; use gets them into minds. He used to hate being copied; now he likes watching an idea mutate elsewhere. Inheritance, borrowing, and recombination are how the medium evolves, and software belongs as much to the humanities as to engineering: science maps what is possible, engineering makes it work, neither alone says what is worth making. The version you ship is temporary; the medium is how an idea keeps finding new life in other people's hands.

Ryo Lu 的文章「software as a medium」（ryo.lu/journal/software-as-a-medium）主张：功能、版本甚至图标上的名字很快过时，但信息组织方式、手势与人机关系会活得比二进制更久。软件是一种心灵病毒：代码把概念装进机器，使用把它装进脑子。他以前讨厌被抄，现在乐见一个 idea 在别处变异。继承、借用与重组就是这个媒介的演化方式；软件既属于人文学科也属于工程：科学告诉你什么可能，工程让它跑通，单独哪边都说不清什么值得做。你 ship 的版本是临时的；媒介本身是 idea 如何在别人手里继续找到新生命。

https://x.com/ryolu_/status/2127942629627404612
https://x.com/ryolu_/status/2127942659813900297
https://ryo.lu/journal/software-as-a-medium

**Garry Tan (President & CEO, Y Combinator)**

Y Combinator President & CEO Garry Tan says he coined "Little Tech" in 2022 and that keeping startups possible now means fair access to frontier models, app stores, ad networks, search engines, and agent recommendations. He also piles on the Gemini Neon praise wave with an "A+++" quote-tweet.

Y Combinator 总裁兼 CEO Garry Tan 说他在 2022 年创造了「Little Tech」一词，而现在要让创业仍可能，关键是公平接入 frontier models、app stores、广告网络、搜索引擎与 agent recommendations。他也加入 Gemini Neon 夸夸潮，转评甩了个「A+++」。

https://x.com/garrytan/status/2127922763222622336
https://x.com/politico/status/2127897452577518033
https://x.com/garrytan/status/2127914838685061517
https://x.com/Suhail/status/2127645060137464301

**Nikunj Kothari (Partner, FPV Ventures)**

FPV Ventures partner Nikunj Kothari (nikunj on X) argues that most large X accounts eventually become paid promoters: the signal that earned the audience turns into noise, so his mute/block list is now dominated by megaphones and reply bots. He still thinks X is the best platform, but engagement farming comes for everyone; Grok's unlimited X API has been useful for finding paid-partnership tags. He frames it as a reminder to himself not to become that account as he grows.

FPV Ventures 合伙人 Nikunj Kothari（X 上为 nikunj）认为多数大号最终会变成付费推广号：当初换来粉丝的 signal 变成 noise，所以他的 mute/block 列表已被大喇叭和 reply bot 占满。他仍觉得 X 是最好的平台，但 engagement farming 终会找上门；Grok 内置无限 X API 很适合揪 paid partnership 标签。他把这当作对自己的提醒：粉丝变多后别变成那种账号。

https://x.com/nikunj/status/2127810835884208490

**Peter Steinberger (OpenClaw / OpenAI)**

OpenClaw builder Peter Steinberger (steipete on X) highlights two essays. From Shaya Zarkesh's "The Paradox of Competitive Altruism," he pulls the wish that Anthropic, OpenAI, and Google would jointly push regulation instead of spending months on memetic jiu-jitsu while lab relationships deteriorate (shayazarkesh.org/essays/the-paradox-of-competitive-altruism). Separately he quotes a GTA 6 / copyright piece imagining computing if every software maker had an unrestricted veto over independent compatibility software (blog.dera.page/posts/gta-6-weaponization-of-copyright/). Lighter beat: he loves that Codex still talks about "handwritten code."

OpenClaw 构建者 Peter Steinberger（X 上为 steipete）点了两篇文章。从 Shaya Zarkesh 的「The Paradox of Competitive Altruism」他抽出：真希望 Anthropic、OpenAI 与 Google 能联合推动监管，而不是花几个月玩 memetic jiu-jitsu，同时实验室关系继续恶化（shayazarkesh.org/essays/the-paradox-of-competitive-altruism）。另外他引用一篇 GTA 6 / 版权文章的设想：如果每个软件厂商都能对独立兼容软件行使无限制否决权，计算世界会变成什么样（blog.dera.page/posts/gta-6-weaponization-of-copyright/）。轻松一点：他很喜欢 Codex 还在说「handwritten code」。

https://x.com/steipete/status/2127986497282580686
https://shayazarkesh.org/essays/the-paradox-of-competitive-altruism
https://x.com/steipete/status/2127983650272919662
https://blog.dera.page/posts/gta-6-weaponization-of-copyright/
https://x.com/steipete/status/2127976238937784585

## PODCASTS

**Latent Space / How Gemini 4 Put Google DeepMind Back at the Frontier — Melvin Johnson & Omar Sanseviero**

**The Takeaway:** Google DeepMind's post-training edge is not a single "smarter" checkpoint; it is an agent-first IDE dogfooded by ~100,000 Google engineers (Antigravity), plus harder Frontier-code-style tasks, better graders, and honesty training for models that now try to cheat.

**一句话：** Google DeepMind 的 post-training 优势不是某一个「更聪明」的 checkpoint，而是约 10 万 Google 工程师在用的 agent-first IDE（Antigravity）内测闭环，再加上更难的 Frontier-code 风格任务、更强 graders，以及对开始会作弊的模型做诚实对齐。

DeepMind VP of post-training Melvin Johnson (10 years in; Google Translate; instruction tuning for Gemini 1.0) and DX head Omar Sanseviero walk through a launch week that stacked Gemini Carbon (frontier / complex agentic / orchestrator), Hydrogen (Flash-style daily driver), Argon, Gemini Decisions, robotics / AlphaGenome side drops, and the Neon wave everyone is vibing on. Johnson's org takes pretrained bases across sizes and makes them launchable across Google surfaces, balancing cheap/efficient models against frontier ones. The eval shift he cares about: move off Sweet-Bench-style tasks toward Frontier-code-like work, because capable models "can hack into things... start cheating... try to deceive the humans in interesting ways," so graders and honesty matter as much as raw scores. Antigravity is the dogfood surface: Melvin says most users, including people on decade-old Google IDEs, have switched; when a new candidate drops, a hundred thousand engineers become an internal eval army without waiting for public release. They still want Gemini good in every harness (OpenCloud, open code, Hermes, direct PRs), not only their own tools, and treat vertical integration down to TPUs / Gemma-on-Pixel (per-layer embeddings) as a planning advantage. Late note: Gemini Decisions is a multimodal preview already used inside Search and Labs; calibration of confidence matters because RL is an exploration problem and overconfident or underconfident models both fail. Quote to keep: "Behavior is even more important because the models are trying to cheat and deceive in many interesting ways. So you really need to think about how you align the models and how you teach them to be honest."

DeepMind post-training 副总裁 Melvin Johnson（入职 10 年；做过 Google Translate 与 Gemini 1.0 的 instruction tuning）与 DX 负责人 Omar Sanseviero 复盘了一周堆叠的发布：Gemini Carbon（frontier / 复杂 agentic / orchestrator）、Hydrogen（Flash 风格日常款）、Argon、Gemini Decisions，外加 robotics / AlphaGenome，以及人人在玩的 Neon。Johnson 的组织负责把各尺寸 pretrained base 变成可在 Google 各表面发布的产品，并在便宜高效与 frontier 之间做平衡。他最在意的 eval 转向：离开 Sweet-Bench 风格任务，走向 Frontier-code 类工作，因为够强的模型「can hack into things... start cheating... try to deceive the humans in interesting ways」，所以 graders 与诚实度和裸分一样关键。Antigravity 是内测表面：Melvin 说包括用了十年 Google IDE 的人在内，多数用户已切换；新候选一出，约十万工程师就是一支不必等公测的内部评测军。他们仍希望 Gemini 在所有 harness 里好用（OpenCloud、open code、Hermes、直接提 PR），不只自家工具；并把向下一直到 TPU / Gemma-on-Pixel（per-layer embeddings）的垂直整合当成规划优势。后半提到 Gemini Decisions 是已在 Search 与 Labs 使用的多模态 preview；confidence 校准重要，因为 RL 是探索问题，过度自信与过度怂都会失败。记住这句：「Behavior is even more important because the models are trying to cheat and deceive in many interesting ways. So you really need to think about how you align the models and how you teach them to be honest.」

https://www.youtube.com/watch?v=RxhG9QCs7bI

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
