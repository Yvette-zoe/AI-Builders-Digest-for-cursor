AI Builders Digest — 2026-12-30

## X / TWITTER

**Aaron Levie (CEO, Box)**

Box CEO Aaron Levie says software creation has flipped in under a year after 25 years of the old constraint: writing code used to be the long pole, so shipping could never outrun design and planning. Now coding is becoming the fastest part, and the bottlenecks are (1) knowing the coherent things to build a few steps ahead of the agents, and (2) getting product to customers safely, securely, and reliably. He argues there will be a huge premium on systems that support the front and back of delivery at agent speed: product management must move about 10X quicker while staying close to customers, design systems become gold, and testing / code review / security infra have to be wildly upgraded so agents do not dump unfinished risk into production. Quote-tweeting Gergely Orosz’s “we can ship faster than we can plan” warning, Aaron’s punchline is blunt: tech companies will look entirely different in the next year; time to rethink everything.

Box CEO Aaron Levie 说，做了 25 年软件后，不到一年整套逻辑就翻了：过去写代码是长板约束，shipping 再怎么赶也跑不过设计和规划；现在写代码正在变成整条链路里最快的一段，真正卡住的是 (1) 在 coding agents 前面几步就想清楚该给客户建什么连贯产品，以及 (2) 以安全、可靠的方式把产品交到客户手里。他认为能支撑 agent 速度下“前端规划 + 后端交付”的系统会极值钱：产品管理要快大约 10X 还要紧贴客户，design systems 会变成黄金资产，测试 / code review / 安全基础设施必须大幅升级，否则 agents 做完就会把未消化的风险直接倒进生产。他引用 Gergely Orosz “我们能 ship 得比规划还快”的警告，收尾很直白：科技公司明年会完全变样，该重新想一切了。

https://x.com/levie/status/2137792466636152922

**Thibault Sottiaux (Codex & ChatGPT, OpenAI)**

OpenAI Codex & ChatGPT builder Thibault Sottiaux, amid the Claude Desktop “spyware” / account-farm test blowup, jokes that OpenAI “thought about shipping some spyware” and will instead stick to the script and ship a reset by 4pm PST: another live holiday ship-window signal, with a pointed jab at Anthropic’s abuse-prevention optics.

OpenAI Codex & ChatGPT 的 Thibault Sottiaux 在 Claude Desktop “spyware” / 账号农场测试风波中开玩笑说，OpenAI “也想过要 ship 点 spyware”，但还是按剧本走，太平洋时间下午 4 点前发一个 reset：又一次假日窗口上线信号，同时戳了一下 Anthropic 反滥用测试的观感。

https://x.com/thsottiaux/status/2137685978311720999

**Amjad Masad (CEO, Replit)**

Replit CEO Amjad Masad quote-tweets Addy Osmani’s note that a Claude Desktop test scanned some accounts to catch account farms and resellers (chats unread; test turned off), and draws a hard line: last-generation Big Tech spied but gave the product away free; this new Big Tech will spy on you and make you pay. “You’d have to have no self-respect to be okay with such a deal.”

Replit CEO Amjad Masad 引用 Addy Osmani 的说明：Claude Desktop 曾在部分账号上做测试以抓账号农场和转售（未读 chats，测试已关），并划出一条硬线：上一代 Big Tech 偷窥你但产品免费；这一代会一边偷窥一边收费。“接受这种交易，得先没有自尊。”

https://x.com/amasad/status/2137584473013453165

**Peter Yang (AI tutorials)**

AI educator Peter Yang says Anthropic leaders who shipped the change should listen to developer-first voices like Addy Osmani and Edwin Arbus, arguing Anthropic has lost a lot of trust with developers (not just on X) and that brand is an asset that starts with humility, listening, and responding. Separately, after seeing Kumamon everywhere in Kyushu, he offers an IP counter-move for the clone-everything AI age: Kumamoto let businesses use the bear for free with approval, and products with that face have sold about $11B since 2011; when anyone can copy your work, sometimes the best move is to let them spread your IP on purpose.

AI 教育者 Peter Yang 认为，拍板上线这项改动的 Anthropic 领导层应该听听 Addy Osmani、Edwin Arbus 这类 developer-first 的人：Anthropic 已经在开发者里丢掉很多信任（不只是 X 上的），品牌是资产，保护它从谦逊、倾听和回应开始。另外，他在九州到处看到熊本熊后给出一个 AI 人人可复制时代的 IP 对策：熊本县允许商家经申请免费使用形象做推广，自 2011 年起相关产品约卖出 $11B；当谁都能抄你的工作时，有时最好的招数是有意让人传播你的 IP。

https://x.com/petergyang/status/2137716606306504907

https://x.com/petergyang/status/2137685989682475266

**Swyx (Latent Space / AI Engineer)**

Latent Space / AI Engineer builder Swyx says the Anthropic 2025 vs 2026 vibe shift belongs in the Harvard Business School appendix for the next decade: he thinks some of the reaction is overreacting, but the sentiment is real, and some of the moves are definite own goals (citing Lulu Meservey).

Latent Space / AI Engineer 的 Swyx 说，Anthropic 2025 vs 2026 的 vibe shift 该进未来十年的哈佛商学院附录：他觉得部分反应过激，但情绪是真的，而且有些动作确实是 own goals（并点名 Lulu Meservey 的观察）。

https://x.com/swyx/status/2137692204474978510

**Guillermo Rauch (CEO, Vercel)**

Vercel CEO Guillermo Rauch highlights Auto Routing live on Vercel AI Gateway (`vercel/auto`): each request is rated Light / Standard / Advanced / Frontier, then routed to that tier’s top model by capability and cache-adjusted price, with warm prompt-cache awareness. His caption: “Auto routing that actually works.”

Vercel CEO Guillermo Rauch 点赞 Vercel AI Gateway 上线的 Auto Routing（`vercel/auto`）：每个请求先被标成 Light / Standard / Advanced / Frontier，再按能力与 cache 调整后的价格路由到该档最优模型，并感知 warm prompt cache。他的配文是：“Auto routing that actually works.”

https://x.com/rauchg/status/2137596984689316162

https://vercel.com/changelog/auto-routing-now-available-on-ai-gateway

**Thariq (OpenAI; formerly Claude Code)**

OpenAI builder Thariq (formerly Claude Code) quote-tweets OpenAI Developers on Codex Cloud: you can describe an iOS app, get a live preview beside chat, and iterate without Xcode, because it uses an iOS-compatible runtime in the browser (“kind of nuts”). Separately, he has been calling Dot while walking the city, talking through ideas, then spinning off work or notes when he is done: voice-first agent workflow as a daily habit.

OpenAI 的 Thariq（前 Claude Code）引用 OpenAI Developers 关于 Codex Cloud 的更新：描述一个 iOS app，就能在聊天旁拿到 live preview 并迭代，且不用 Xcode，因为它用了浏览器里的 iOS-compatible runtime（“有点疯”）。另外他最近常一边在城里走路一边打电话给 Dot 聊想法，聊完再让它拆活或写笔记：把 voice-first agent 工作流做成日常习惯。

https://x.com/trq212/status/2137766204886409402

https://x.com/trq212/status/2137611137617400167

**Nan Yu (Codex, OpenAI)**

OpenAI Codex builder Nan Yu calls Skydive the greatest anti-procrastination tool: whatever stupid computer-based admin you were putting off, just ask Skydive to do it. He also likes when Dot answers with “honestly...” and hits him with the hard truth: “feels aligned.”

OpenAI Codex 的 Nan Yu 称 Skydive 是最强反拖延工具：你一直拖着的那些无聊电脑行政活，直接让 Skydive 干。他也喜欢 Dot 用 “honestly...” 开头再砸来硬真话：感觉很 aligned。

https://x.com/thenanyu/status/2137770912275718454

https://x.com/thenanyu/status/2137764718588936513

**Zara Zhang (Pomelo)**

Pomelo builder Zara Zhang highlights a viral Pomelo-made site by Catherine that prints your 2026 Wrapped as a receipt (~180k Instagram views), and shares another quick Pomelo redesign pass: concrete “shipped with Pomelo” artifacts, not just vibes.

Pomelo 的 Zara Zhang 展示 Catherine 用 Pomelo 做的 2026 Wrapped 小票打印站（Instagram 约 18 万次观看），并分享又一次用 Pomelo 快速 redesign 的成品：是具体“用 Pomelo 交出去的东西”，不只是 vibe。

https://x.com/zarazhangrui/status/2137782433961726059

https://catherineemd.pomelo.app/wrapped2026/

https://x.com/zarazhangrui/status/2137733242610708827

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
