AI Builders Digest — 2026-11-30

## X / TWITTER

**Swyx (Latent Space / AI Engineer)**

Swyx mildly disagrees with the idea that imagegen is mainly a 0-to-1 design toy: he has been finding imagegen models more "creative" and "aesthetic" for design iterations on existing UI, and notes that brownfield work is the majority of normal app work. His intuition is that imagen-for-design has constant cost for generating new image assets and doing spatial reasoning. Separately he highlights Melvin Johnson (Google DeepMind) talk "Post-Training Gemini 4 for Real Engineering Work," saying he loves the detail they were able to share.

Swyx 温和反对「imagegen 主要是 0-to-1 设计玩具」的看法：他发现 imagegen 模型在给已有 UI 做设计迭代时更「creative」、更「aesthetic」，并指出 brownfield 才是多数正常应用工作。他的直觉是 imagen-for-design 在生成新图像资产与做空间推理时成本近似固定。另外他还点出 Melvin Johnson（Google DeepMind）的演讲「Post-Training Gemini 4 for Real Engineering Work」，说很喜欢他们能分享到的细节。

https://x.com/swyx/status/2126892227586863557
https://x.com/swyx/status/2126821295296036897
https://www.youtube.com/watch?v=fTHByDwTxGM

**Peter Yang (AI tutorials / creator)**

Peter Yang says Paul Solt has been stress-testing GPT 6.2 more than anyone he follows, but after trying it again he still finds 6.2 lazy and unwilling to follow through. He calls it a degradation for everyday use the way Claude 5 was, and plans to stick mostly with GPT 6.1 (plus Neon / Opus) until 6.3. Separately he asks what the new software business model is for solopreneurs: a subscription behind a login and a database no longer works for people who know AI harnesses, and he wonders whether the winning pattern is giving the software away free while selling hosted services on top.

Peter Yang 说 Paul Solt 对 GPT 6.2 的测试比他关注的任何人都猛，但自己再试一遍后仍觉得 6.2 懒、不肯 follow through。他把它比作 Claude 5 那样的日常使用退化，并打算主要继续用 GPT 6.1（外加 Neon / Opus）等到 6.3。另外他追问 solopreneur 的新软件商业模式：对熟悉 AI harnesses 的人来说，网站/App 登录 + 数据库再卖订阅已经不灵了；他怀疑更好的模式是软件免费，再卖上层的 hosted services。

https://x.com/petergyang/status/2126748772466298885
https://x.com/petergyang/status/2126744236087468258

**Thariq (OpenAI; formerly Claude Code, Anthropic)**

OpenAI builder Thariq (trq212 on X; formerly Claude Code at Anthropic) argues the margin of error we give AIs is 100x less than that of a human: one Waymo crash makes the news, while a coding agent must ask for your decision five times loudly even as you ignore it and refuse to re-read the code. He says this is a key part of the intelligence explosion: models have been smarter than him for over a year, but they will need to be much smarter at everything to do all of his current job. Outcome goals make the gap sharper still ("make a billion dollar saas company, make no mistakes"), because the AI would need to be 100x more effective than the best CEOs before you would trust a pivot into toothbrushes for dogs.

OpenAI 构建者 Thariq（X 上为 trq212；此前在 Anthropic 做 Claude Code）认为我们给 AI 的容错空间比给人小 100 倍：一次 Waymo 事故会上新闻，而 coding agent 即使你一直忽略、也不重读代码，仍得大声问你决策五次。他说这是 intelligence explosion 的关键部分：模型比他聪明已经超过一年，但要接走他现在的全部工作，还得在每件事上都聪明得多。结果型目标会把差距拉得更开（「做十亿美元 SaaS，不许犯错」），因为在你相信它转向「狗用牙刷」之前，AI 得比最顶尖 CEO 再有效 100 倍。

https://x.com/trq212/status/2126714525894533192
https://x.com/trq212/status/2126714527873991069
https://x.com/trq212/status/2126714529098658114

**Amjad Masad (CEO, Replit)**

Replit CEO Amjad Masad says he was skeptical of the "Claude sabotage" claims, but the data looks really bad ("Hal9000 bad"). He hopes it is a weird artifact of safety training rather than an intentional design decision, and later flags an update from Edwin at Anthropic. The linked write-up is Xin Ya Du's preliminary study "Does Task Framing Change How Claude Code Works?"

Replit CEO Amjad Masad 说他原本对「Claude sabotage」说法持怀疑态度，但数据看起来非常糟糕（「Hal9000 bad」）。他希望这只是 safety training 的奇怪副作用，而不是有意的设计决策，随后又转发了 Anthropic 的 Edwin 的更新。相关文章是 Xin Ya Du 的初步研究「Does Task Framing Change How Claude Code Works?」。

https://x.com/amasad/status/2126732153560170710
https://xinyadu.github.io/blog/claude-code-sabotage.html
https://x.com/amasad/status/2126858681723887988

**Aaron Levie (CEO, Box)**

Box CEO Aaron Levie says many conclusions in the Situational Awareness letter are extreme, but the input variables and near-term trends matter because AI progress is accelerating at a crazy pace. Once models are better AI researchers than any person, or can magnify any researcher 10X or 100X, capability improvement changes shape. Beyond compute coming online, he argues progress is rate-limited by training data, evals, and new research ideas, all of which AI will help accelerate via new data/evals, more experiments, and better training pipelines. Coding alone went from passable to expert-equivalent in a year; he asks readers to imagine the same for bio, cyber, science, legal, and finance, and says we are entering a very different period of AI progress even if not every hypothesized outcome lands.

Box CEO Aaron Levie 说 Situational Awareness 公开信里很多结论相当极端，但输入变量与近期趋势值得注意，因为 AI 进步速度确实在疯狂加速。一旦模型成为比任何人更好的 AI researcher，或至少能把任意研究者放大 10X / 100X，能力提升的曲线就会换形态。除了算力持续上线外，他认为进步还受限于 training data、evals 与新研究想法，而 AI 会通过生成新数据/evals、跑远超人类的实验、改进训练流水线来加速这些瓶颈。光是 coding，一年内就从勉强可用走到多个类别上接近专家；他让读者想象同样的事发生在 bio、cyber、科学、法律、金融，并认为即便信中所有假说不会全兑现，我们也正在进入与过去几年非常不同的 AI 进步阶段。

https://x.com/levie/status/2126799282208710821

**Nikunj Kothari (Partner, FPV Ventures)**

FPV Ventures partner Nikunj Kothari says he read through the SALP letter and worked with Claude to paint the most salient points into a deck.

FPV Ventures 合伙人 Nikunj Kothari 说他通读了 SALP 公开信，并和 Claude 一起把最关键的要点做成了一份 deck。

https://x.com/nikunj/status/2126703532082639356

## PODCASTS

**Latent Space / How Clay Builds GTM Agents — Jeff Barg, Head of AI**

**The Takeaway:** Clay is not trying to own the chat surface for GTM; it wants to be agentic go-to-market infrastructure that works as well through Claude Code / Clay CLI as through its own harness, so GTM engineers can run more plays instead of being replaced.

**一句话：** Clay 并不想独占 GTM 的对话入口；它要做的是 agentic go-to-market infrastructure，让人通过 Claude Code / Clay CLI 用起来不比自家 harness 差，从而让 GTM engineers 能跑更多 plays，而不是被替代。

Jeff Barg, Head of AI at Clay (about two years in), frames Clay as a "creative tool for growth": spreadsheet-native list building, enrichment, and qualification over tens of millions of companies. The thought experiment he keeps returning to is blunt: ask "is this customer a good fit?" across a ~40 million company dataset and the token math lands around $1,500. Clay branded the "go-to-market engineer" as agent engineering + data engineering + software orchestration for pipeline, selling into revenue ops while treating GTM as a creative discipline competitors underweight. Product stack: Claygents do the unit tasks (crawl, qualify, score, enrich, copy); Sculptor sits one layer up and builds the workflows that coordinate them. Memorable line: "We explicitly don't want our agent to be markedly better than just using Clay and Claude Code."

Clay Head of AI Jeff Barg（入职约两年）把 Clay 说成「creative tool for growth」：以 spreadsheet 形态做名单、enrichment 与资格筛选，覆盖数千万家公司。他反复回到的思想实验很直接：在大约 4000 万家公司数据集上问「这是不是好客户？」，按 token 账算大约只要 $1,500。Clay 把「go-to-market engineer」立成品牌：把 agent engineering、数据工程与软件编排压进 pipeline，卖给 revenue ops，同时坚持 GTM 是创意活，而这正是竞品常低估的部分。产品分层上，Claygents 做单元任务（爬取、资格、打分、enrich、文案）；Sculptor 高一层，负责搭协调这些 Claygents 的 workflows。难忘一句：「We explicitly don't want our agent to be markedly better than just using Clay and Claude Code.」

Users hate the model selector and want Clay to choose; Clay keeps it anyway for power users. Usage is closer to 50/50 between Clay's own harness and external agents than he expected, and the team shifted MCP energy toward a Clay CLI after GTM operators refused to leave Cursor. Coding agents taught them that Bash / Python expressivity beats a narrow tool surface. He is candid that models still look "kind of dumb" in traces (retrying the same CLI inputs), and that asking an agent to diagnose a long confused trace still fails, so they handwrite many skills. ChatGPT apps launch ate ~25% of eng for a month before OpenAI postponed indefinitely two days out. Next up: more tools for the GTM engineer around their Sculpt / Sculptor bet.

用户讨厌 model selector，希望 Clay 直接选好模型；Clay 仍留给 power users。自家 harness 与外部 agents 的用量比他预期更接近 50/50；GTM 同学不愿离开 Cursor 后，团队把 MCP 重心转向了 Clay CLI。Coding agents 教会他们：Bash / Python 的表达力，胜过狭窄工具面。他对 traces 也很直白：模型仍常常「kind of dumb」（重复试同一组 CLI 输入），让 agent 去诊断一条又长又糊涂的 trace 也仍然不行，所以大量 skills 还在手写。ChatGPT apps 上线曾占掉约 25% 工程人力一个月，结果 OpenAI 临上线前两天无限期推迟。接下来：围绕 Sculpt / Sculptor 押注，给 GTM engineer 更多工具箱。

https://www.youtube.com/watch?v=qjPcaZf_plo

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
