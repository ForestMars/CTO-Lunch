



“Let that sink in,” we said in August,  about a 27-billion-parameter model that fit on a gaming PC and outscored frontier releases. Qwen3.8-27B beat at least three frontier models, scoring 52 on Artificial Analysis’s Intelligence Index. It now scores 20.  (What changed? The exam.) On October 27, Artificial Analysis retired its old index and introduced a successor in which 60% of the score comes from tests with private questions or held-out answers. It turns out a test whose answers you can’t study for is a different test from one whose answers you can. (Every student, ever.) Thinking Machines’ Inkling, the flagship that, disappointingly, nobody wanted to talk about, went from 41 at its July launch to 12, which at least got people talking about it. RIP benchmaxing? (Or at least 60% of it.)

Under the old index, the best open-weights model trailed the leader by 3 points. Under the new one it trails by 18: Claude Fable 5.2 leads at 65 and Kimi K3.1 Pro, currently the best model you can download, follows at 46, followed by DeepSeek V4.1 Flash and GLM-5.3, each scoring 32. That’s 33 points back. Three was never the number. It’s 18 if you can handle a few trillion parameters and 33 if you can’t.



Fable 5.2 scores 54 at low effort and 65 at max, for $3.10 versus $26.54 per task. Roughly nine times the price for a 11 point difference. But the question was never who’s top of the board; it’s whether your workload needs those 11 points.

So was the gap ever as small as we thought? No. Does it matter? Less than you’d think, because every CTO adopting a model already faces a private, held-out test set whose answers nobody published. It’s called the workload. CTOs don’t need open models to win against the frontier, necessarily. We need them to win enough economically important workloads to have a credible alternative to buying every unit of intelligence from one proprietary provider. Whether that’s happening (spoiler: it is)  presents a different question from whether open models have finally “caught up.” 

Fall Harvest



“This is the best batch yet.” —Captain Beefheart, Doc at the Radar

Our summer edition argued that the open-weight ecosystem compounds faster than proprietary models reduce log-perplexity. Weights accumulate; the infrastructure, training recipes, quantization, fine-tuning and deployment tooling built around them compound. In the few short months since then, that proposition has acquired considerably more commercial significance. CTOs have spent much of the year caught between two dependencies:  proprietary frontier providers, with their pricing, access, lock-in, and compliance concerns, on one hand, and increasingly capable Chinese open-weight models, with their own questions of provenance, jurisdiction, security and supply-chain liability, and compliance concerns. (OTOH) This season brought a substantial change in available alternatives.

While Thinking Machines had already introduced Inkling in July, Reflection AI’s Beam (501B parameters, 23B active, Apache 2.0) released in early October, represents a new level of Western open-weight competition with the Qwen and GLM families. Built specifically for agentic coding and making  a strong showing on agentic benchmarks, it gives Western open-weight development its first serious contender in a field that, until recently, was dominated by Chinese releases only. Meta followed with Muse Spark Open, at 816B parameters and 42B active, multimodal and offering a million-token context window. That release opened the weights of Meta’s Muse Spark model to external developers, accompanied by serving support across the major inference stacks;  its license, however, carries limited commercial terms and manual access approval, so it’s open in roughly the way a velvet rope is open.



Inkling 2 Mini, by Thinking Machines’ account, scores 79.2 percent on 
SWE-Bench Verified, on a footprint that fits a Mac with 32 gigabytes. 

Thinking Machines bounced back with Inkling 2 Small (594B, 17B active) debuted in Tinker on November 5, released under Apache 2.0 a week later. Then on November 20, Inkling 2 Mini got the kind of reception that has been conspicuously absent around Thinking Machines since July: 26.4B parameters in about 20GB, a reported 79.2% on SWE-bench Verified, and a score level with Qwen3.8-27B at 20 on the new index for $0.59 per test task against $3.53.

The capability gap hasn’t disappeared, and the open models aren’t sweeping the frontier leaderboards. Obvi. But that’s not the rubicon the market needs them to cross. The real demand is for open models to perform well enough on economically important workloads that organizations have a credible alternative to buying every unit of intelligence from a proprietary provider. That threshold is becoming increasingly attainable, and moreover with Western models freed of the concerns of their Chinese counterparts. 

The resulting choice of models is also becoming a choice of deployment architectures. A checkpoint is one component of a production system. How much of its capability you can actually use depends on how you can run it, specialize it, evaluate it, connect it to tools and keep it alive at 3 a.m. Which is where all of these releases differ most, because they sit on wildly different hardware requirements and the model portfolio argument depends on understanding what it actually costs to run these systems.

The Economics of Memory and Compute



The datacenter has the space. The laptop has the time.

Muse Spark Open has 816B parameters, of which 42B are active. Its weights occupy approximately 1.64TB in BF16 and 530GB in NVFP4. Quantization alone reduces the memory requirement by roughly two thirds. Its sparse architecture makes computation per token manageable; the entire expert bank still has to reside in memory. Inkling 2 Small occupies the same general deployment category: 594B parameters, 17B active, with at least 500GB of aggregated GPU memory required for its NVFP4 configuration.

Inkling 2 Mini makes the opposite tradeoff.  Its looped transformer  reuses the middle twelve of its twenty-four layers three times per token. Rather than storing another set of weights for every pass, it spends additional computation reusing the same weights.  The design spends serial compute to save memory, and it suits a target where batch size is one and memory is scarce. The result is a 26.4B model with approximately 20GB of weights, (3.4GB active) designed to run on a single Apple Silicon machine with sufficient unified memory.

There’s no free lunch, and believe me, we know. Looping buys reasoning and leaves recall alone: knowledge mostly tracks total parameter count, so Mini leans on search and tools. It leads similar-size open models on BrowseComp, DeepSearchQA and MCP Atlas, and trails Qwen3.8-27B on multi-turn chat and instruction following. Excellent at looking things up, less excellent at holding a conversation. Thinking Machines reports 48.2% on DeepSWE v1.1 and says Mini leads open-weights models under 100 billion parameters on that benchmark and on Vals Index v2.2.  Those are vendor figures. Apply salt, particularly this month.

Looping also changes what an operator can see. Reasoning that happens across extra passes never shows up in a chain of thought, so a chain-of-thought monitor can’t catch it, which raised a reasonable worry that looped models would be harder to oversee. Instead of arguing about it, Thinking Machines measured it. On a variable-loop research model released alongside Mini, the no-chain-of-thought time horizon rose from 16 seconds at one pass to 37 at three, and the lab found no meaningful reduction in monitorability at this scale. They also gave Goodfire and the National Deep Inference Fabric access to the looped weights.  A model that thinks more internally [was] shipped with instruments for checking on that thinking, which is a rarer courtesy than it should be.

The respective memory requirements of these two designs is changed by quantisation. Memory sets the hardware bill for the first design, and latency sets the patience budget for the second. The open-weight ecosystem now ships at both ends of this spectrum, and that’s the real shift: not just that open models got better, but that they get to choose where to live and work and play. 



“Open weights” used to describe one thing. It now describes at least two, 
and they make opposite space/time bets:





The first bet: memory for arithmetic. A big mixture-of-experts model is a library that has to keep every book on the shelf even though you only read eight per visit. (Libraries do be like that.) Muse Spark Open routes each token to 8 of 256 experts, so a token costs about 42 billion parameters of math while all 816 billion sit in memory: about 1.64 TB in BF16, about 530 GB in NVFP4. (Quantization removes roughly 2/3 of the requirement, and Meta’s model card still asks for at least 700GB of accelerator memory at NVFP4.) At datacenter scale that’s a fine trade, since big batches, fast interconnects and high-bandwidth memory spread the weight bank across many concurrent requests. Inkling 2 Small lives in the same neighborhood, needing at least 500 GB of aggregate GPU memory in NVFP4. A large MoE is, fundamentally, a datacenter proposition.





The second bet: arithmetic for memory. Inkling-2-Mini stores 26.4B params in ~20GB (3.4B active per pass). Its 24 layers are arranged into four blocks of six, and the two middle blocks run 3× for every token:  48 layer applications from 24 stored layers, about 5.4B weight activations per token. Rather than storing a fresh set of weights for every pass, it rereads the same ones. Most of its weights were trained natively in NVFP4, so there’s no conversion loss to pay for later. The design spends serial compute to save memory, for a target where batch size is one and memory is scarce: a Mac with 32GB. Thinky took it offline on a MacBook Pro during a flight and had it build a playable flight simulator. (An impressive demo of an elaborate way to avoid in-flight Wi-Fi.)

A large Mixture-of-Experts model is fundamentally a datacenter proposition. Mixture-of-Experts models trade memory for computation. They maintain enormous collections of expert weights while activating only a small subset for each token. This makes them particularly attractive in datacenters, where GPU memory, high-bandwidth interconnects and large serving batches can amortize the weight footprint across concurrent requests. Its router activates a small subset of experts for each token, which trades memory for computation. Muse Spark Open picks eight of 256 experts, so a token costs about 42 billion parameters of arithmetic, while all 256 experts stay resident in memory. At datacenter scale, large batches, high-bandwidth memory, and fast interconnects make that trade attractive. 

Looped transformers go the other way. Where the MoE keeps every book on the shelf, Inkling 2 Mini keeps fewer books and rereads the middle chapters: it stores 24 layers and runs the middle twelve three times for every token, which yields 48 layer applications. Depth comes from repetition instead of storage, so the memory bill stays small and the time bill grows. RNN never died. It changed axes.

The two architectures make different compromises. Sparse MoE models reduce computation through selective activation but retain a large memory footprint.  Sparse routing buys capability through a large resident weight bank and relatively few active parameters per token. Looping reuses weights to increase computation without storing a separate set of parameters for every pass.  Looping buys depth through repeated computation on a small resident weight set. 

As noted, quantisation bends both curves: memory determines the hardware threshold for the first architecture, while latency and memory bandwidth become increasingly important for the second. One design favors a large GPU deployment; the other makes additional sequential computation practical on a machine with limited memory. A model optimized for high-throughput datacenter inference has different economics from one designed for batch-size-one execution on a developer’s laptop. Inkling 2 Mini makes sophisticated local inference practical; Muse Spark demonstrates how far open-weight models can scale across centralized GPU infrastructure.

Parameter counts alone tell you very little about deployment economics. Total weight memory, precision, context length, memory bandwidth, batch size, and sequential computation all contribute to the hardware and latency bills. (This is also why the Technical Specs box exists.) The available open-weight models now span from multi-GPU clusters to a developer’s laptop and the open-weight ecosystem is now producing models at both ends of that spectrum, which means the portfolio argument is no longer theoretical. It’s canon now. 

A Portfolio of Intelligence



Nobody ever got fired for buying the biggest model (yet.)

Freed from single-architecture constraints, CTOs are wiring together independently developed models, proprietary data, shared context, and task-specific agents into unified cognitive infrastructure. As platforms like Glean’s Enterprise Graph and Microsoft’s Work IQ construct unified representations of organizational knowledge, permissions, and relationships, CTOs can route different workloads across that shared context to different models.

A company does not need one model that beats Claude, GPT, and Gemini at everything; it needs models that perform well enough on particular workloads at acceptable cost, latency, reliability, and operational overhead. A coding model can own a coding workflow; a smaller model can handle document extraction and classification; A frontier model can stay on retainer for the genuinely hard cases.

Thomson Reuters demonstrated how far this can go in August when they introduced their Thomson model family. The $40 million proprietary Thomson-1 model started from an open-weight Qwen-derived foundation,  then combined decades of legal, tax, regulatory and Reuters content with expert-generated training data and specialized training. 

Their technical report describes fewer than three dozen people working over three months, with the final training run costing less than $450,000. They pointed the result first at high-volume, structured document review in CoCounsel Legal (while CoCounsel still relies mostly on Claude.) Thomson Reuters has effectively built its own specialized intelligence on top of an available foundation, using assets and expertise accumulated over decades. It doesn’t need to own the entire frontier to own the intelligence powering an important part of its business. Note what it didn’t do: reproduce a frontier lab. It brought what it already owned, the content and the experts, and borrowed the rest. As we said in the summer, the weights are the accumulated starting point. The compounding is in what you do with them.



Open-weight usage is not replacing proprietary models; it’s absorbing routine 
operational volume while frontier labs retain high-margin complexity.

Airbnb applies the same portfolio logic to high-volume customer support. Internal materials supplied to House committees identify Qwen 2.5, Qwen 3, and Qwen 3.5 across its customer-support portfolio, powering an AI assistant handling roughly 80,000 interactions daily and case and call summaries covering 250,000 items a day across six languages. (Mon Dieu.) Airbnb was resolving roughly 40% of customer-support issues without a human agent in Q3, driving support cost per booking down more than 17% year over year. an example of open weights carrying real operational load.

Industry usage data confirm that this portfolio shift is splitting the market between volume and spend. Vercel’s AI Gateway Production Index reported that open-weight models processed a somewhat astounding 71.5% of September token volume while accounting for just 23% of spend—even as overall gateway spending rose roughly thirteenfold between December and September—while average price per token fell 47%.  Menlo Ventures’ broader enterprise estimate put open-source models at 19% of tokens and 4% of spend in September 2026, while frontier models captured 69% of deployment dollars (up from 50% a year earlier) and 42% of tokens. The samples and methods differ, but both show the same separation: open models account for considerably more inference volume than their share of dollars would suggest.



Local inference is where computation happens. Distributed intelligence is who can possess, modify, specialize and exercise it. A model on your laptop can still answer to a server somewhere; a model in a GPU cluster can belong to a hundred companies at once, each running its own copy. The two intersect without being the same thing, and most of what follows is about the second.

Follow the Infrastructure



Deep Throat never said “follow the GPUs.” He probably would have today. 

Running a multi-model portfolio only works because releases no longer arrive as a do-it-yourself integration project. Beam shipped with tools for running and fine-tuning it, with hosted inference partners and deployment options running from hyperscalers to on-premises systems. Inkling 2 Small landed with support from existing training and inference frameworks. Muse Spark Open runs across seven runtimes. A developer can take a checkpoint, quantize or fine-tune it, serve it through a familiar runtime, test it against local tasks and ship it, and the same model can appear as a hosted API, a private cluster or a laptop workload. Licensing and service dependencies still vary (see: the Muse token and its revenue threshold), but the path from weights to work has shortened considerably since summer.

Much of the work lands on a single supply chain. Proprietary labs want to preserve differentiation through their models and APIs, open-model developers want capable alternatives to exist, and infrastructure companies want to sell the compute and software required to train and serve all of them. Which lets Nvidia, who play in all three markets without predicting which model wins (or even which layer) launch the Nemotron Coalition on March 16 with Reflection and Thinking Machines among its eight members, put $800 million into Reflection’s $2 billion Series B in October 2025, let Beam pre-train on 6,144 of its GB300 GPUs, and agree on September 2 to buy Hugging Face, the hub that hosts these checkpoints, for $12.93 billion, with a pledge to keep the platform open and working with other chip vendors.

Cheaper models have made the infrastructure under them more valuable. Nvidia's third-quarter revenue reached $115.8 billion, up 103% from a year earlier, with a 35-fold year-over-year rise in weekly token volume on OpenRouter, while token prices have fallen nearly 60% since May. Vercel's gateway shows the buyer's side: spend grew about thirteenfold between December and September while the average price per token fell 47%, and in September open-weight models processed 71.5% of tokens for 23% of estimated spend, with DeepSeek V4.1 Flash alone taking nearly half the tokens for 2.6% of the dollars. Cheaper tokens, bigger bill. (Jevons is laughing.) Even Nvidia is not exempt from paying this price: their supply commitments rose to $390 billion from $279 billion in a quarter, primarily for multi-year memory procurement.

Renting intelligence got cheaper this year while the memory that hosts it got dearer. Token prices fell nearly 60% between May and November, and a 32 GB DDR5 kit that cost $52 in June 2025 sold for $250 by September 2026. The two curves arc in opposing directions, not that either one settles anything for your workload. The path from weights to work has shortened, so the question has moved from whether you can run a model to whether running it pays, workload by workload. The break-even point moves every quarter, and the only way to know which side of it a workload falls on is to compute it.

ROI Calculation

Arithmetic on an immature layer yields a confident number about the wrong thing, so five questions come first.





License. Does it let you ship what you plan to ship? Beam and Inkling 2 carry Apache 2.0, and Muse Spark Open carries an attribution requirement plus a separate agreement for model-as-a-service businesses above $20 million in revenue.



Provenance. Can you document where the weights came from? Cursor's Composer 2 builds on Kimi K2.5 (a lineage that surfaced only when an outside developer identified it), the House report recommends a model provenance standard, and Nvidia's filing for the Hugging Face deal, as relayed by Unite.AI, lists restrictions on supporting models derived from any region, including China, as a material risk. Provenance also includes the downstream consequences of governance failure, as we just saw play out in real time. 



Runtime. Does your serving stack run the checkpoint without custom work? Muse Spark Open had day-zero SGLang support and Mini shipped with seven serving stacks, while the Apple memory configuration behind Meta’s two-Mac demonstration had not shipped when Meta announced it, and Meta published no measured token rate for it.



Private test set. Does your own evaluation separate two checkpoints on your workload? Artificial Analysis rebuilt its index around private questions, and Qwen3.8-27B went from 52 to 20.



Fallback. Have you exercised the way back? A central API suspended for nineteen days sets the length of one documented outage, and a self-hosted stack has off switches of its own in licensing, provenance, and hardware supply.

The answers need not be yes for every workload. A workload whose failure costs little and whose decision you can reverse in a week can tolerate risks that would disqualify a system on the direct revenue path. A license prohibiting the intended use or a model that misses the quality bar is a hard no, obvi. A runtime requiring custom engineering or an untested fallback may be acceptable for one workload and prohibitive for another. Maturity is relative to the consequences of deployment. Some answers can be no, though; the question is which ones the workload can afford which is a maturity question, not a computation. 

The calculator prices the remaining risk against what you pay to rent the capability. The gates decide whether taking maturity back is allowed. Start with the baseline: the cheapest model, hosted by anyone, that passes your private test set at your quality bar.  The comparison runs across six monthly terms: hosting (H), operator (O), evaluation (E), quality gap (Q), rework (R), and dependency (D). 

Each gate also sets a term in the math that follows. License and provenance feed R and D, because a bad lineage or a license change forces a rebuild. Runtime feeds O. The private test set feeds Q and E. Fallback feeds D. 





B, baseline: monthly bill for the cheapest passing model at your volume.



H, hosting: amortized hardware, power, and facilities, or the hosted-weights bill when someone else runs the checkpoint.



O, operator: loaded cost of the engineering time to serve, upgrade, and carry the pager.



E, evaluation: upkeep of your private test set, plus the cost of rerunning it on every new checkpoint.



Q, quality gap: (candidate error rate minus baseline error rate) × monthly volume × cost per error, all from your own test set.



R, rework: probability that the stack needs rebuilding within the horizon × the cost of the rebuild, spread monthly. Start from your own history of rework on infrastructure of this class, and raise it for every gate you passed narrowly.



D, dependency: probability-weighted cost of a disruption to the baseline, minus the same for the candidate. Use nineteen days as the outage length for a central API.

Self-hosting pays when B > H + O + E + Q + R − D.

No leaderboard score appears anywhere in that math. A score at most nominates candidates. Your private test set picks the baseline, sets Q, and calibrates R, and volume does the rest: Sama’s complaint about DRAM in personal computers “being used 5% of the time” states this inequality from the datacenter’s side, since fixed costs pay only at sustained load.



Example: 2B input / 500M output tokens per month





H = $1,400: Four 256 GB M5 Ultra Mac Studios ($43,196 list, amortized over 36 months at $1,200/mo) + $200 power and hosting



O = $3,000: One-fifth of an engineer



E = $500: Evaluation overhead



Q = $0: Test set shows parity



R = $400: 20% chance of a $24,000 rebuild over 12 months



D = $0: Full local custody

Self-hosted total: $5,300/month. The baseline decides everything else.





If GPT-6 Luna ($0.10 and $0.50 per million input and output tokens) passes your test set, B comes to $450 and self-hosting loses by $4,850 a month.



If only Claude Sonnet 5.5 ($2 and $10) passes, B comes to $9,000 and self-hosting saves $3,700 a month, provided Muse Spark Open passes too.



If only Claude Opus 5.5 ($4 and $20) passes, B comes to $18,000 and the saving reaches $12,700.

A third placement sits between: Together hosts Muse Spark Open at $1.25 and $4.25, a $4,625 bill here that undercuts self-hosting, keeps the weights portable, and hands O and R to someone else, until volume climbs about 15% and the fixed costs start to win.

One precondition comes ahead of the inequality: capacity. Measure the peak tokens per second your workload requires at its target context length, on the hardware you actually intend to use. (Thinking Machines gives Mini’s speed as a theoretical ceiling at batch size one; Meta published no measured token rate for its two-Mac demonstration.)

Even then, the calculation is a snapshot. The market it prices rebuilt its main benchmark in October and shipped a 26-billion-parameter model fifteen days after a 594-billion one. (NB. The calculator also leaves out the people a supply chain runs on, and what their decisions do to share prices.)

Rerun the calculator every quarter. NVIDIA’s board reran its vote in eleven days.

Every Ring Needs a Keeper 



A board can reverse course faster than an enterprise can replan.

Nvidia’s board, as you may have heard, coerced Jensen's resignation and, within a fortnight, after the interim CEO had announced that Jensen would most definitely not be returning, voted unanimously the other way, and he mos def returned. The market graded the second vote generously as it had punished the first. Artificial Analysis rebuilt their index, Thinking Machines answered complaints about a 594B model with a 26B a fortnight later, and the head of the most important company in the space was there one day, gone the next, and back before you could say “fiduciary duty.“

So the portfolio you assembled may still rest on foundations that somebody else’s regulator, or somebody else’s board, can complicate. Assuming they don’t crash the entire economy while they’re at it. A supplier’s stated intentions enter the D term as a probability, weighted like any other.

The calculator relocates the decision into its inputs. Q needs someone to say what a wrong answer costs, R needs a judgment about how long a layer survives next quarter’s releases, D needs someone to rehearse the way back, and the private test set needs someone to define passing. Each term hides a judgment, and each judgment has an owner who signs for it.

That’s why AI-native CTOs don’t make technical decisions from benchmark rankings. A benchmark supplies a comparator, and comparing scores can be automated. The decision requires an assessment of the technology’s maturity: its operating characteristics, failure modes, integration surface, security, observability, recoverability and the accountability arrangements surrounding its use. Technological maturity has always been the hidden basis of the best technical decisions. The score tells you what a model accomplished under evaluation; the ecosystem tells you what you can responsibly entrust to it.

A board asking for an AI strategy gets a debate between camps. Shown gates, a baseline, and a break-even volume, it asks for payback instead. Open season comes with a license, a bag limit, and a warden: the gates serve as the license, the break-even as the bag limit, and the warden, an auditor or a board that has already changed their mind once, and who eventually has accountability questions a CTO has to answer.

The old argument about intelligence, whether a ring this powerful can serve safely or needs destroying, reaches the same desk from both sides: using it safely requires a trustworthy keeper; destroying it distributes its power across workloads and every workload gets a ring of its own: thresholds, routing rules, and evaluation harnesses. Whoever controls those determines what the colony does when no one is watching.

A deployment decision gets revisited once a quarter. A distributed system makes allocation decisions at every request: which model answers, which tools it may invoke, how much authority it carries. The CTO remains accountable for all of them, but cannot personally make each one. Capability, we said in the summer, compounds; judgment merely accumulates. The challenge is getting that judgment into the system before it acts:  as intelligence becomes distributed across an organization’s models, agents and infrastructure, how do those capabilities get assigned and exercised? Who decides which model handles a request, which tools it may invoke, and how much authority it receives?

What’s the deciding factor?





The only way out is up.



Technical Specs





Qwen3.8-27B (Aug 14): 27B dense, Apache 2.0; 52 on Artificial Analysis Index v4 in August, 20 on v5.0.1



Ox Alpha (Aug 20): stealth model on OpenRouter; its listing now credits Z.ai, which released it as GLM-5.3-Flash



Nemotron 3 Ultra (Jun 4): 550B total / 55B active MoE; 1,121 GB in BF16, 352.3 GB in NVFP4; weights, data and recipes published



Beam (Oct 5; weights Oct 16): 501B / 23B active MoE, Apache 2.0; pretrained on 23.8T tokens on 6,144 GB300 NVL72 GPUs in under four weeks, then RL on 10.5K GB300 GPUs over four weeks; built for agentic coding



Muse Spark Open (Oct 15): 816B / 42B active, 1M context, Muse Model License (limited commercial terms, manual access approval); about 1.64 TB BF16, about 530 GB NVFP4



Inkling 2 Small (Nov 5 closed; Apache 2.0 weights about a week later): 594B / 17B active; 31 on Index v5.0.1



Inkling 2 Mini (Nov 20): 26.4B / 3.4B active looped transformer, 12 of 24 layers run three times per token; about 20 GB; Apache 2.0; 79.2% SWE-bench Verified and 48.2% DeepSWE v1.1 (vendor figures); 20 on Index v5.0.1





Notes 



https://ctolunchnyc.substack.com/i/211611094/enter-the-dragon



https://cellcog.ai/blog/artificial-analysis-intelligence-index-v5/



While Inkling was technically not the first Western frontier class model—following Meta's pivot away from open, there was Mistral Large (675B) & Nemotron 3 Ultra (550B)— but honestly Thinky should have gotten a lot more recogniton, and the timing was perfect, coming out at the height of clamor for open non-Chinese models.



Neon right behind Fable at 62 (Intelligence); Neon edges out Fable on Coding 58.6 to 58.5.



Kimi K3.1 Pro scales to 2.8 trillion parameters, whereas DeepSeek V4.1 Flash (552B) and GLM-5.3 remain down on the hundreds-of-billions tier.



https://developer.nvidia.com/blog/scale-agentic-coding-workflows-with-metas-muse-spark-open-on-nvidia-gb300-nvl72 (Read the Muse Model License itself before planning around it.)



https://thinkingmachines.ai/news/inkling-2-mini/ ; cost per task from Artificial Analysis



Looped Transformers as Programmable Computers



https://felloai.com/thinking-machines-inkling/



https://thinkingmachines.ai/news/inkling-2-mini/



Measured weights of 1,644.3 GB and 533.0 GB, and Meta’s “about 530 GB”: https://particula.tech/blog/muse-spark-open-vram-requirements ; serving details: https://lmsys.org/blog/2026-10-15-meta-muse-spark-open ; https://fireworks.ai/models/fireworks/muse-spark-open-nvfp4



The ambition to give an entire company access to a coherent body of institutional context is becoming a recognizable product category.



As CTO Joel Hron, related to Business Insider  Their Thomson-1.0-Small checkpoint is derived from Qwen3.6-35B-A3B, with additional value alignment, continual pre-training and post-training.



Measures traffic through production applications using Vercel’s gateway, not the entire enterprise market.



Cloud Security Alliance, "The Fable 5 Precedent" (July 1, 2026), documenting the nineteen-day global API suspension triggered by U.S. Department of Commerce export controls.