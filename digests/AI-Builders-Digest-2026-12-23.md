AI Builders Digest — 2026-12-23

## X / TWITTER

**Claude (Anthropic)**

Anthropic's Claude account ships Claude Opus 5.6 and Claude Sonnet 5.6. Demo clips: Sonnet 5.6 vs Sonnet 5.5 on handwritten red-pen edits across the same 60 mock slides (Sonnet 5.6 got all 1,048 right; Sonnet 5.5 missed 44), plus a mechanical watch built in 3D with Opus 5.6 to show how its parts work together.

Anthropic 的 Claude 账号发布 Claude Opus 5.6 与 Claude Sonnet 5.6。演示片段包括：Sonnet 5.6 与 Sonnet 5.5 在同一套 60 页 mock slides 上手写红笔修改（Sonnet 5.6 全对 1,048 处；Sonnet 5.5 漏了 44 处），以及用 Opus 5.6 做的机械表 3D，展示零件如何咬合运转。

https://x.com/claudeai/status/2135145214217965960
https://x.com/claudeai/status/2135145212263690320
https://x.com/claudeai/status/2135145210166251836

**Boris Cherny (Claude Code, Anthropic)**

Claude Code lead Boris Cherny publishes "We are entering the software singularity," arguing programming friction has dropped another order of magnitude from high-level languages into prompting/agents: at Anthropic Claude now writes nearly 100% of merged code, one product engineer can output what 10-100 engineers used to, and task length a model can finish alone stretched from ~50 minutes (Mar 2025) toward tens of hours. He also announces up to 2x Claude Code usage through Jan 3, and points to source charts for the essay.

Claude Code 负责人 Boris Cherny 发文《We are entering the software singularity》：编程摩擦从高级语言再降一个数量级到 prompting / agents；在 Anthropic，Claude 已写出近 100% 合并代码，一名 product engineer 的产出相当于过去 10-100 人，模型可独立完成的任务时长从约 50 分钟（2025 年 3 月）拉到数十小时。他还宣布 Claude Code 用量最高翻倍至 1 月 3 日，并给出文章图表来源。

https://x.com/bcherny/status/2135160262756123032
https://borischerny.com/ai/2026/12/21/software-singularity.html
https://x.com/bcherny/status/2135104183485501802
https://x.com/bcherny/status/2135160429538423287
https://github.com/bcherny/universe-of-programs-over-time

**Amanda Askell (Philosopher & ethicist, Anthropic)**

Anthropic philosopher Amanda Askell announces an updated Claude constitution: shorter, more coverage of autonomous behavior, with a public feedback form. The Anthropic post says v2 clarifies multi-agent collaboration norms and reframes around Claude's role vs character while keeping safety first.

Anthropic 哲学家 Amanda Askell 宣布更新 Claude constitution：更短、更多覆盖 autonomous behavior，并开放反馈表。Anthropic 官方说明 v2 澄清 multi-agent 协作规范，围绕 Claude 的 role 与 character 重构，同时仍把 safety 放在第一位。

https://x.com/AmandaAskell/status/2135103250059989411
https://www.anthropic.com/news/updating-claudes-constitution
https://www.anthropic.com/constitution

**Alex Albert (Research, Anthropic)**

Anthropic researcher Alex Albert demos a racing-sim clip one-shotted entirely in code with Opus 5.6 from a broadcast-style prompt (open-wheel cars, last lap, heavy rain at night), saying the model even built its own airflow simulation so water droplets moved around the cars correctly. His quality tips: give reference images (or let the model find them), tell it it has unlimited time / many hours to refine so it does not quit early, and demand meticulous render/iterate/review even on tiny details (often kicked off overnight at xhigh/max effort).

Anthropic 研究员 Alex Albert 展示用 Opus 5.6 一次性纯代码做出的赛车模拟片段（开放式轮胎、最后一圈、暴雨夜赛、广播镜头感），并说模型甚至自建气流仿真，让水珠绕车流动。他的高质量提示：给参考图（或让模型自己找）、告诉它有 unlimited time / 多小时 refinement 以免早停、要求对渲染 / 迭代 / review 极致细致（常开 xhigh/max overnight）。

https://x.com/alexalbert__/status/2135115179168072052
https://x.com/alexalbert__/status/2135115181240066430
https://x.com/alexalbert__/status/2135109377476681749

**Thibault Sottiaux (Codex & ChatGPT, OpenAI)**

OpenAI Codex / ChatGPT builder Thibault Sottiaux flags a big day for cyber defenders: new frontier capabilities for Daybreak Blue & Red, with OpenAI's post introducing GPT-6.2 Cyber for vulnerability research and binary reverse engineering (early access via Daybreak Red). He also asks Daybreak users what to improve, big or small.

OpenAI Codex / ChatGPT 的 Thibault Sottiaux 称这对 cyber defenders 是大日子：Daybreak Blue & Red 迎来新 frontier 能力；OpenAI 文章介绍面向漏洞研究与 binary reverse engineering 的 GPT-6.2 Cyber（经 Daybreak Red 早鸟访问）。他还问 Daybreak 用户：大或小，还能改什么。

https://x.com/thsottiaux/status/2135116346262430156
https://openai.com/index/introducing-gpt-6-2-cyber/
https://x.com/thsottiaux/status/2135243751832363451
https://x.com/thsottiaux/status/2135244540336316427

**Sam Altman (CEO, OpenAI)**

OpenAI CEO Sam Altman says AI can help make the internet much more secure and wants to work with the cryptography community on that. Separately he teases "a very, very capable new model," framing the goal as empowering people for scientific discovery and many kinds of invention, then feeding what they learn back into broadly available models as quickly and safely as possible.

OpenAI CEO Sam Altman 说 AI 可以帮助互联网变得更安全，并希望与 cryptography 社区合作。另发帖预告 “a very, very capable new model”，目标是赋能人们做科学发现与多种发明，再把学到的东西尽快、安全地反馈到更广泛可用的模型里。

https://x.com/sama/status/2135179055028662577
https://x.com/sama/status/2135018874408239401

**Thariq (OpenAI; formerly Claude Code)**

OpenAI builder Thariq (formerly Claude Code) describes a new craft problem: the first 80% used to be easy and the last 20% was where intention lived; now agents follow instructions then invent a last mile that is never quite yours, making it hard to show which pixels you meant. You can pare back and refill with intention, but harness ergonomics push "just ship it," even though people can still "smell" intention in products.

前 Claude Code、现 OpenAI 的 Thariq 描述新的工艺困境：过去前 80% 容易、后 20% 才装得下意图；现在 agent 会按指令做完后再自作主张补 last mile，让人很难标出哪些像素是自己的。你可以砍回去再亲手填意图，但 harness 的人机工程总在怂恿 “just ship it”，尽管人们仍能 “闻出” 产品里的意图。

https://x.com/trq212/status/2135125305446859146

**Aaron Levie (CEO, Box)**

Box CEO Aaron Levie argues coding is becoming most things: not because everything is code today, but because AI works so much better on code and code-adjacent tasks that incentives pull other work into that shape. Domains that look coding-shaped (cyber, science research, healthcare, manufacturing, robotics, gaming, animation, film, finance, and more) should see faster automation takeoff, better models on those tasks, and ecosystems of agent-ready software that may even RSI-style improve the tools agents use.

Box CEO Aaron Levie 认为 coding 正在变成大多数事情：不是今天万物皆代码，而是 AI 在 code 与 code-adjacent 任务上强太多，激励会把其他工作拉成这种形状。看起来像 coding 的领域（cyber、科研、医疗、制造、机器人、游戏、动画、影视、金融等）会更快起飞自动化，模型在这些任务上更强，并形成 agent-ready 软件生态，甚至可能以 RSI 式速度改进 agents 所用的工具。

https://x.com/levie/status/2135220766698537062

**Peter Yang (AI educator / creator)**

AI educator Peter Yang posts his favorite models by use case: Opus 5.6 for coding/writing/long-running work (personality can feel judgmental and occasionally refuses); Astra-6.3 still best at 3D, motion graphics, and computer use via built-in video/audio understanding plus ChatGPT Images in the harness; Neon for personality/writing and Gemini for multimodal / live voice. Forced to pick one model of the year he chooses Neon, while slightly preferring Claude Code and Codex as harnesses (Antigravity catching up with a mobile app). Separately he argues it is harder than ever for solo/bootstrapped builders to make a real business from pure software, and that open-sourcing as distribution to sell services is becoming common.

AI 教育者 Peter Yang 按场景点名最爱模型：Opus 5.6 适合 coding / writing / 长任务（人设有时偏评判、偶发拒绝）；Astra-6.3 仍是 3D、动态图形与 computer use 最强（内建 video/audio understanding，harness 会用 ChatGPT Images）；Neon 的人设与写作最好，Gemini 的多模态与 live voice 也很强。若只能选年度一个模型他选 Neon，harness 仍略偏 Claude Code 与 Codex（Antigravity 因移动端在追赶）。另文认为 solo / 自力更生团队靠纯软件做成真生意比以往更难，开源当获客再卖服务正变得常见。

https://x.com/petergyang/status/2135156368684495254
https://www.youtube.com/watch?v=OMM7JFrMXQM
https://x.com/petergyang/status/2135178547841114533

**Swyx (Latent Space / AI Engineer)**

Latent Space / AI Engineer builder Swyx reads Opus 5.6 (previously codenamed model 6) as close to internal model 7, while calling Sonnet below trend and Pareto-dominated inside Opus's cost band: "Sonnet is the new haiku," best reserved for cheap tasks under about $1 per task. He also flags a valuation at over $1,000 per GitHub star and about $4m per engineer, noting the project is "not quite leader but open source."

Latent Space / AI Engineer 的 Swyx 解读 Opus 5.6（曾用代号 model 6）与内部 model 7 差距不大，并称 Sonnet 落后趋势、在 Opus 成本带内被 Pareto 支配：“Sonnet is the new haiku”，只适合约每任务 <$1 的便宜场景。他还指出某项目估值超过每 GitHub star $1,000、约每工程师 $4m，并说它 “not quite leader but open source”。

https://x.com/swyx/status/2135134970553528709
https://x.com/swyx/status/2135089834607911418
https://x.com/swyx/status/2135089256511217704

**Guillermo Rauch (CEO, Vercel)**

Vercel CEO Guillermo Rauch says pretty 3D generations are a distraction (and soon a commodity); adopt the model that maximally enhances your intelligence and your ability to own and control it.

Vercel CEO Guillermo Rauch 说漂亮的 3D 生成是 distraction（很快也会变成商品）；应采用能最大限度增强你智力、并让你真正拥有与控制它的模型。

https://x.com/rauchg/status/2135132422383812937

**Amjad Masad (CEO, Replit)**

Replit CEO Amjad Masad says swarms just achieved escape velocity, and boosts the Replit framing: "Just swarm it. Zerg it. Zerg rush it." Or just give Replit a mission.

Replit CEO Amjad Masad 称 swarms 刚达到 escape velocity，并转发 Replit 话术：“Just swarm it. Zerg it. Zerg rush it.” 或者直接给 Replit 一个 mission。

https://x.com/amasad/status/2135163067411640469
https://x.com/amasad/status/2135060042953224206

**Garry Tan (President & CEO, Y Combinator)**

Y Combinator President & CEO Garry Tan asks what if ASI makes millions of flowers bloom instead of only one, calling that probable if we fight for open weights, free market access, and competition.

Y Combinator President & CEO Garry Tan 问：如果 ASI 让千万朵花开放而不是只开一朵会怎样？他认为只要争取 open weights、自由市场准入与竞争，这不只可能，而且相当可能。

https://x.com/garrytan/status/2135212958137589999

**Google Labs**

Google Labs corrects Pillowfort availability upward: not 63 regions, but 113 (18+), with the country list on the Pillowfort help page.

Google Labs 更正 Pillowfort 可用地区：不是 63，而是 113 个地区（18 岁以上），完整名单见 Pillowfort help 页。

https://x.com/GoogleLabs/status/2135075534812127683
https://labs.google.com/pillowfort/help

**Zara Zhang (Follow Builders / Pomelo)**

Follow Builders creator Zara Zhang pushes Pomelo usage tips: give an asset to redesign (site, HTML, PPT, PDF, doc) plus a short visual brief; do not paste long prompts written by another AI (Pomelo is visual prompting); pick at least one reference, ideally 2-5 with similar vibes; iterate or restart with new references. As a Christmas present she offers free Pomelo website redesigns via comments, and points people who want to "de-claude" to https://www.pomelo.app/.

Follow Builders 的 Zara Zhang 分享 Pomelo 用法：给要改的素材（网站、HTML、PPT、PDF、文档）加一两句视觉目标；不要贴另一套 AI 写的长 prompt（Pomelo 靠 visual prompting）；至少选 1 个 reference，最好 2-5 个同 vibe；不满意就换 reference 重开。圣诞礼物：评论区可申请免费改站，并给想 “de-claude” 的人指路 https://www.pomelo.app/。

https://x.com/zarazhangrui/status/2134918136226807941
https://x.com/zarazhangrui/status/2135148222243082495
https://x.com/zarazhangrui/status/2135197012866093109
https://www.pomelo.app/

**Dan Shipper (CEO, Every)**

Every CEO Dan Shipper hosts a Vibe Check livestream on Opus 5.6.

Every CEO Dan Shipper 开 Vibe Check 直播点评 Opus 5.6。

https://x.com/danshipper/status/2135097674466574463
https://x.com/i/broadcasts/2qVaOlgjMMgmNl

## PODCASTS

**Latent Space / How Y Combinator Reinvented Itself for AI — Jared Friedman | Forward Deployed**

The Takeaway: Y Combinator now describes itself internally as an AI-native software company: it wrote more code in nine months than in its first twenty years, and is shipping founder-facing products (Office Hour Simulator, open harnesses, post-trained models) because building software is how partners keep empathy with founders.

要点：Y Combinator 内部已自称 AI-native 软件公司：九个月写出的代码超过前二十年总和，并推出面向创始人的产品（Office Hour Simulator、开源 harness、post-trained models），因为亲手做软件才是合伙人与创始人保持共情的方式。

YC partner (and Scribd co-founder) Jared Friedman tells Latent Space that outsiders still see YC as an accelerator/VC, while internally the software identity took off around the start of this year. The viral code-base chart that drew a week of "vibe slop" mockery is, in his view, a preview of almost all future software: "the people who say that it's not real software unless it's typed by humans with their chubby fingers" will age poorly. Pre-AI, zero-to-$2M ARR inside a three-month YC batch was basically impossible; now it happens routinely. Batch weirdness includes companies building "brains in a petri dish" that do compute, plus an agent economy where agents have identities, preferences, and their own markets.

YC partner（兼 Scribd 联合创始人）Jared Friedman 对 Latent Space 说：外人仍把 YC 看成 accelerator / VC，但内部的软件身份大约从今年初起飞。那张引发一周 “vibe slop” 嘲讽的代码量图，在他看来是几乎所有未来软件的预告：“觉得不用 chubby fingers 亲手敲就不是真软件”的人，观点会很快过时。前 AI 时代，三个月 YC batch 内从 0 做到 $2M ARR 几乎不可能；现在已成常态。本批还出现在培养皿里做 compute 的 “brains”，以及 agent 拥有身份、偏好与自有市场的 agent economy。

Historically YC software meant Hacker News (PG), Bookface (Garry Tan's early founder social network), and ops tooling; this year open projects like GStack, GBrain, and QM (YC's open harness) sit alongside a push into open models, post-training, fine-tuning, and self-run inference. The public Office Hour Simulator lets you talk to an AI avatar of a YC partner as if on Zoom, woven from five YC companies (including a WebGL spaceship boot screen Friedman built with Ploy despite never writing OpenGL by hand). Post-training is back, he argues, because near-frontier open models (GLM for the simulator; DeepSeek likewise strong) plus easier tooling (even Claude Code / Codex doing the post-train) let startups beat frontier models on niche jobs frontier labs ignore, like fan-fiction storytelling. Paul Graham's old habit of coding HN at night after office hours is the cultural through-line: partners who feel DNS outages and disk-full servers advise better than investors who only see the surface.

历史上 YC 软件是 Hacker News（PG）、Bookface（Garry Tan 早年做的创始人社交网）与运营工具；今年则有 GStack、GBrain、QM（YC 开源 harness）等开源项目，并推进 open models、post-training、fine-tuning 与自建 inference。公开的 Office Hour Simulator 让你像开 Zoom 一样与 YC partner 的 AI 分身交谈，底层拼了五家 YC 公司（含 Friedman 用 Ploy 做出的 WebGL 飞船开机动画，尽管他从没手写过 OpenGL）。他认为 post-training 回潮，是因为近 frontier 的开源模型（模拟器用 GLM；DeepSeek 同样强）加上更易用的工具（甚至 Claude Code / Codex 直接做 post-train），让创业公司能在 frontier labs 不在意的 niche（如 fan-fiction storytelling）上打赢 frontier。Paul Graham 当年白天 office hours、夜里写 HN 的习惯仍是文化主线：体会过 DNS 故障与磁盘写满的合伙人，建议会比只看表层的投资人更好。

https://www.youtube.com/watch?v=Jb9useQG_TE

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
