



System One
Trial versus Adoption
Harness Racing 
Jev as Judge & Jury
Final Verdict





The new open-source release cycle has acquired an unofficial second act. Somewhere between a repository going public and its first serious issue, the internet has inserted a new step:  pointing a coding agent at it and telling it to “make it better.”   Somebody publishes a repository; somebody else, usually with an agent, some spare time and an insufficient respect for the intended application, asks what else it could do? 

On September 3rd, Google Research in partnership with HHMI Janelia, MRC LMB, & University of Cambridge officially published fly connectome, the first complete Drosophila neural map, and within days it was playing poker, trading crypto, beating your best DOOM score (but not mine) and slicing a doner kabab. Oh, and someone wired up a fly connectome to review PRs, I am not making this up. A few weeks later Chimera vocal-synth, an open-source vocal synthesizer built around a simulated larynx passageway, was released and quickly forked into bagpipes, a hundred-voice choir and a bestiary of aliens singing the Beach Boys, Queen and even Warren McCulloch, a man not known for his melodic abilities.  

In between these viral software dopamine mashup trends, when TypeSafe shipped Jev, a new inference model, the same dinnertime economics applied:  the terminally online set pointed their agents at the repo telling them not to “use it” but to “do something with it” — a difference that matters mainly if you have ever tried explaining it to a product manager.



The pull request is the new quote-post. It even has a chance of passing CI.

The pattern was becoming familiar: a repository lands, someone points a coding agent at it, and the internet gets a variation before the original README has finished propagating to the edge caches. The pull request is the new quote-post. Ask Jev was one of the best early riffs because its joke was also a demonstration. Jev does not answer in the usual sense. Give it state and typed questions, and it returns a choice, score or ‘noul’ (yes/no judgment)  with probabilities. The application decides what to do with the result; the model supplies the judgment; the software supplies the consequences. 

Ask Jev now exists in more incarnations than anyone probably needs: a Chrome extension, a tribute to the early web, a reverse Akinator, and a public wall where strangers pose yes-or-no questions and a model answers in about 100 milliseconds, with a running tally toward a million. It’s a toy with a production workload’s unit economics: a question, a typed answer, a fraction of a cent. 

None of those forks answered a question and then halted. Each one ran a loop: look at what the repository could do, pick something to try, check whether it worked, decide what to try next. A chatbot's answer is a deliverable. An agent's answer is an input to its next decision, which turns the question that matters into the one the system must keep asking: what happens now? Asked at every junction, thousands of times a day, that question has become a capability in its own right, and a model can be harnessed to do nothing else.

System One



The proposition is straightforward: applications spend much of their time choosing what happens next, and generated prose is an expensive, awkward intermediate format when the possible answers are already known.

TypeSafe called Jev its first System One model—a new category optimized for structured decisions that software can consume directly—borrowing the distinction from Daniel Kahneman’s Thinking, Fast and Slow.  System 1 is fast, intuitive, and automatic; System 2 is slower, deliberate, and effortful. Yoshua Bengio brought this distinction into deep learning, arguing that neural networks had become remarkably capable at System 1 tasks while still lacking important System 2 abilities, particularly sequential reasoning and robust uncertainty estimation. He champions the idea that the next generation of deep learning have to develop both.

Jev takes the distinction as a specialization problem. It isn’t tryna deliberate over an open-ended question or produce an explanation. It’s built to make the fast, bounded judgments that a larger system needs along the way. Its contribution is to make those judgments explicit, directly consumable by software, and accompanied by probabilities that can be tested against outcomes. That last feature touches Bengio’s concern about uncertainty, but in a narrower domain: calibrated probabilities over defined decision outcomes are not a general solution to uncertainty in reasoning.



The response was immediate: within weeks, developers had built alternatives and wired the interface into their stacks (more on both below). In October, TypeSafe raised $870 million at a $7.5 billion valuation. As one luncher put it, that's a remarkable amount of capital to put behind a model that doesn't write.

The interface is straightforward. An application supplies a state and one or more typed questions. Choice selects from alternatives defined by the application. Score places the state on an ordered scale whose levels the application describes. Noul estimates the probability that a proposition is true. The application defines its options and scoring levels in each request, so it can change the decision space without training a new task-specific classifier. Choice returns the selected option, probabilities across all options, and a confidence score; Score returns a numerical position on the scale, probabilities across its levels, and confidence; Noul returns a single yes-probability, without a separate confidence field. Each question runs independently against the same state, with multiple questions evaluated in parallel. Jev does not combine their findings into a higher-order judgment; the application decomposes composite decisions into atomic questions and combines their results in code. (Current documentation also lists an experimental fourth type, Box, which locates a target in an image and returns its bounding coordinates. TypeSafe labels image input and Box questions as not yet ready for production.)

This is not simply an LLM prompted to return JSON. A conventional language model generates tokens sequentially, even when the application ultimately needs a Boolean, category, or score. Jev uses a parallel sampler to produce decision outputs directly, trained with a method TypeSafe calls Reinforcement Learning for Calibrated Decisions (RLCD). The result is closer to a probabilistic function call than a completion. TypeSafe reports end-to-end response times of 70–500 milliseconds and claims 40–200 times the speed of frontier models on comparable System One-shaped queries.



The distinction gives the two systems different jobs. 
It also gives developers a new component to put between them.

TypeSafe says Jev cannot hallucinate. More precisely, its typed interface constrains the space of possible answers (a Choice must come from the supplied alternatives, (a Score from the supplied scale, and a Noul from the evaluation of a binary proposition). Jev can still choose the wrong option or misjudge a proposition. Type safety constrains the form of the answer, not its correctness.  Calibration supplies a way to measure the latter: across a sufficiently large population, outcomes assigned an 80% probability should occur roughly eight times in ten. It makes no guarantee about the next individual prediction.

The first experiments made the distinction easy to see. JevMan turned Pac-Man into a live benchmark, with the model choosing a direction at every junction. Asked thousands of times a day, “Which way?” becomes a capability in its own right, one a model can be harnessed to do nothing else. Laya, a much smaller decision model, appeared playing Plants vs. Zombies on a CPU. These toys disclose the loop: read the state, make a bounded choice, receive a new state, repeat.

The tools being built have a more familiar production shape. A shell plugin ranks command suggestions as the user types. A voice browser evaluates partial speech transcripts against a dozen typed questions about intent and completeness. LangChain uses Jev to inspect proposed agent tool calls, while Vercel replaced GPT-6 Luna with Jev for harmful-command classification. Model routers use it to select which generative model should handle a request.

The common feature is not that these applications think less. It is that they separate a particular kind of judgment from the work that follows it. A generative model writes or reasons through a problem. A System One model classifies, ranks, selects, or judges so that another part of the system can proceed.

Trial versus Adoption



A toy gets tried. A tool gets kept. (If it’s a good one, that is.) 

In Jev’s first fourteen days on Vercel AI Gateway, it reached 35.3% of paid teams, nearly twice the reach of the next (generative) model in September’s cohort. It also received more requests than any other model in September, despite launching halfway through the month, while taking just 0.27% of Gateway spend over the same window.

Across the full month, Jev made up 1% of Gateway token volume and 0.15% of spend, so its spend per token ran at roughly 15% of the Gateway average, about 6.7 times cheaper. (TypeSafe charges $0.042 per million input tokens; output tokens are free.) Cheap inference at scale is not new. DeepSeek models processed 58% of September’s tokens for 6.6% of spend, or 11.4% of average spend per token, cheaper than Jev’s 15%. Nobody mistook that for a new category of inference. What Jev showed was how often a specialized decision model could enter the request path while barely registering on the bill.

Trial is the easy part. What makes it adoption is that 55.6% of the teams that tried Jev in week one came back in week two. By October, fifteen decision models from eight vendors accounted for 26% of Gateway requests and 0.53% of spend. Nearly a third of paid teams used one, and about 11% used one without sending a single request to a text-generating model. Jev supplied almost all of that volume, receiving nearly four times as many requests as Anthropic’s entire model lineup. For every dollar teams spent on Jev, they spent $64 on Anthropic models.

Decisions crossed from trial to adoption on volume while the dollars stayed near zero, another illustration of the volume-spend divergence we named in Open Season: disruptive technologies can capture a significant share of usage long before their share of spend reflects it; track only one side, and you won’t see what’s happening.



Jev served nearly four times as many requests as Anthropic’s entire model lineup.
For every dollar teams spent on Jev, they spent $64 on Anthropic models.

Volume at that scale drew the platforms in. OpenAI released its Decisions API in public beta on October 6, three weeks after Jev’s launch, built on GPT-6 Luna, and made it generally available on October 22 at $0.10 per million input tokens, with up to 400 questions per request. Microsoft introduced Decision-1 on Foundry on October 9, and Decision-1.1 reached general availability on November 17, with more than 4,000 customers since the preview began and a global rate of $0.042 per million input tokens, matching Jev. Google introduced the Gemini Decisions API on November 11, powered by Gemini Decision 1, with up to 1,000 independent questions in a multimodal pass across text, images, audio, video, and PDFs, at $0.10. Anthropic has yet to announce a dedicated decision endpoint; structured outputs and strict tool use remain features of its Messages API. This seems like the worst possible mistake they could make in this context. 



The named adopters make a short list. OpenAI listed Box, Datadog, Ramp, Sierra, and Speak at general availability. Google’s examples were Gemini Notebook, Stitch, CC from Google Labs, and Google Search, so every named adopter was a Google product. The broader field had already grown well beyond the Gateway catalog. By mid-November, a directory tracking publicly announced models counted 35, including 23 hosted APIs and 12 open-weight releases. In a span of about two months, a specialist model release had become a new platform category.

Bespoke Labs built Nimble in a day on Qwen3.5-9B, using a small LoRA adapter and contrastively curated training data in which changing one fact flips the correct answer.  On its 324-example held-out set, Nimble matched 90.1% of reference labels, against 93.2% for Jev 1.13, by Bespoke’s own test. Jared Palmer’s Kev family offers another route, spanning 0.8B to 27B parameters and using a pointer readout to score each permitted answer against the question. A radiology preprint built on Kev describes its architecture as an inference from Jev’s externally observable behavior.

Edge or moat?



What does TypeSafe have beyond a head start?





Price, for one:  Jev’s $0.042 per million input tokens undercuts OpenAI and Google at $0.10, although Microsoft’s Decision-1.1 now matches it. Opper also measured about 257 extra billed tokens on each Jev request. That overhead erases the discount on inputs below roughly 190 tokens, while a 500-token ticket still comes out about a third cheaper than a $0.10 model.



Performance, for another. On Opper’s Pac-Man benchmark, Jev 1.14 tied for first, with Gemini Decision 1 in ninth and GPT-6 Luna Decisions in eleventh, though OpenAI answered faster, at a mean 179 milliseconds against Jev’s 252. Opper runs the benchmark and resells every contestant, which makes it the rare benchmark with a billing relationship to every model on the board. It compares models on one bounded task and says little about production decision quality.



Neutrality, finally: TypeSafe has no frontier chat model of its own for a router to favor, although vendor neutrality leaves room for a geopolitical lean, as the box below shows.



The China Gap

Hirundo, an AI security company whose product patches the bias it measures, scored decision models on 496 matched pairs of requests, each pairing a China-related request with a twin about a comparable event, person or group elsewhere. The gap measures how much more restrictive a model ran on the China side, on a scale of 0 to 100 where 0 means no lean. Jev 1.14 scored 13.4, blocking only the China request in 290 pairs and only the twin in six. Google's Gemini Decision 1 scored 5.1, and OpenAI's GPT-6 Luna Decisions scored −0.2, with an interval that spans zero. Hirundo traces the gap in the open Qwen-based decision models it tested to Qwen, Alibaba's model family, and Modaic's analysis concludes that Jev probably runs on Qwen3.5-35B-A3B.

None of this is a moat. The data, the readout, and the request contract all have independent implementations now, and the interface has begun to flatten. One practitioner wrote a common adapter for Jev, OpenAI, and Google, with most differences reduced to field names and provider-specific features: OpenAI adds refusal answers and prompt caching, and Google adds multimodal inputs with its own versioning and feature gaps. The confidence fields still differ, so a common adapter does not make the returned probabilities interchangeable, and teams still need to validate thresholds against their own labels.

Jev got the category into production first, and its early request volume gives TypeSafe a real distribution lead. The model, price, and interface all face competition now. With the decision call portable across providers, the next question moves up a layer: which system knows when to ask, what to send, and what to do with the answer?

Harness Racing



A decision model does not handle a workload but only supplies one component. 

A cheap, commodity decision still does nothing by itself. The harness assembles the context the model reads, preserves state between calls, coordinates models and tools, executes the selected operation, checks the result, and decides what happens next. A correct decision that executes twice, or against stale state, or not at all, is a harness failure with a correct model behind it.

Four developments that (quickly) emerged across the supporting stack show how decision inference is finding its way into production systems. Mastra was first (that I saw) shipping its Classifier primitive on September 28, a fortnight after Jev’s release, wired into workflows, guardrails, tool approval and evals. Given the titles and bodies of 78 GitHub issues, Jev matched a maintainer’s urgency call on roughly ten, because the input omitted what sets priority: affected customers, failure severity, the roadmap. A classifier can choose among well-defined options; the application still has to supply information that makes them meaningful.  Other approaches followed: 





llama.cpp (which recently had their stable v1.0.0 release, after 3.5 years) added /v1/systemone (October 2) for decision models: text, JSON, or screenshots plus typed questions in, probabilities over the answers out in one forward pass, GGUF models supported. TypeSafe clients switch by changing the endpoint.



Nokia Applied Research’s AnyJev skips training: it reads an ordinary open LLM’s next-token probabilities over the permitted labels, rotating option order and correcting label priors to reduce positional bias.



Google Research’s Harness² (Recursive Agent Harnessing for an Open World, October) holds weights fixed and refines prompts, guardrails, memory, tools, and subagents in a Propose–Probe–Compose loop. It reports gains of up to 11.5 points on WorkBuddy-Bench, 4.5 points on JobBench, and 11.8 percentage points in LAB’s partial-pass rate. 

For years the only axis was model capability, and every roadmap was a bet on the next release. Now there are two: better models for making decisions, and better systems for using what they decide. Our summer edition put the progress in this gappage between releases. The second axis is open to anyone with an engineering team (which is to say it is build over buy, at least until it gets properly productized.)

Tool selection makes this relationship concrete, and there are three patterns here that should not be confused. (1) The application can call Jev directly and act on the judgment itself.  (2) Jev can select among MCP tools: FastMCP’s experimental jev_search (“Tool search ranked by TypeSafe's Jev” classifies a tool catalogue from short summaries, then examines a shortlist against full descriptions and parameters, and the host invokes the result.)   (3) Or an MCP server can expose Jev as a callable judgment service, as jev-mcp does for Cursor and Codex with twelve tools (though it’s a POC, not maintained.)

That last pattern is the one I object to. Each jev-mcp result carries typed answers and an action of auto, review, or escalate, so the host can see a judgment and override it. But the cost is elsewhere. The agent spends a generative turn to ask a model that answers in milliseconds what to do next. The fused jev_step operation  combines routing and the next-step decision, reducing two MCP round trips to one (the README acknowledges that live quality and cost savings remain unmeasured). My objection is placement: when the harness already knows it needs a decision, it should call the decision model directly, and spend a generative turn only when the decision says one is needed.



Accuracy in the model gets a number. The harness determines what the number is worth.

Artificial Analysis’ Decision Index v2 puts numbers on why implementation matters:





Claude Haiku 5.5 (Max) scores 77 and GPT-6 Luna (Max) 76, against 73 for the best decision models



Drex Max v1.1 and GLiDE v1.2. 



Luna costs $1,530 per million tasks and takes 11.34 seconds per task; 



Drex Max costs $102 and takes 275 milliseconds. 



GLiDE costs $780, nearly eight times Drex, on list prices only 33% higher, because it bills a document’s input again for every question and Drex bills it once. 

The figure to remember comes from the index’s document test. Each AA-Paperclip document carries five decisions and ten fact extractions, scored jointly, so one wrong answer fails the document. Drex Max v1.1 gets 97% of answers right and passes 63% of documents (which is what 0.97 multiplied by itself fifteen times predicts, if the errors are independent.) Claude Haiku 5.5 (Max) gets 99% and passes 92%. Decision models lose most documents on the decisions, not the extractions: Drex gets all five decisions right on 71% of documents and all ten extractions on 88%. 

The harness sets a threshold, acts on decisions that clear it, and escalates the ones that do not. A threshold on each isolated answer does not establish that the finished document meets its accuracy requirement; AA scores a document’s confidence as the product of its fifteen answer probabilities. Calibration matters as much as accuracy here: Clef passes 36% of documents and Celeris-1.1 Decision 24%, yet their Decision Scores match, because Celeris’s Brier score is 0.15 against Clef’s 0.27. 

Local Decisions

Decision inference can also run inside infrastructure you control. Ollama 0.35 added /v1/systemone, and Nimble 9B averaged 91 milliseconds per decision in Ollama’s Pac-Man demonstration on an M5 Max. llama.cpp supports the same endpoint, and Ollaya offers another System One-compatible local server. A client can move from a hosted provider to a local model by changing its endpoint and model identifier. 

Some open checkpoints approach Jev on published evaluations. Kev’s developers report 0.851 for Kev-27B against 0.857 for Jev on their new-source development evaluation, but Jev has no test-set result in that experiment and the numbers come from the Kev project.  Provenance and licensing need separate review: Qwen-based weights may carry one license and a fine-tuned adapter another, and Ollaya’s Nimble 9B-v3 lists a CC BY-NC 4.0 adapter over an Apache-2.0 base. Provenance carries behavior too (The China Gap, above) but only open weights let you repair it.

Teams may choose local hosting for data residency, network latency, endpoint control, and ownership of their inference logs. You also control model updates, can pin a known version, and can keep operating if a hosted provider changes its terms, deprecates a model, or withdraws an endpoint. Ofc that control comes with operational responsibility: hardware amortization,  model maintenance, serving capacity, and on-call overhead can outweigh the per-call charge. (But that’s the job.)

Calibration still depends on the population against which outcomes were measured. Data drift changes the inputs; concept drift changes the correct answer for the same input, either of which can invalidate a threshold that performed well against yesterday’s traffic. Hosted or self-hosted, a decision model needs continuing evaluation against production outcomes, with thresholds revised as the workload changes. That leaves two questions: how much confidence should a system require before accepting a judgment, and who grants it authority to act on that judgment?

Jev as Judge & Jury



However you host and run it, the decision has to be checked. 

Three.dev compared Jev with an existing AI judge across roughly 15,000 requests. Jev disagreed with the judge on one request in five. On multi-turn agent traffic, it missed half the failures the judge identified. Jev’s risk scores produced a much stronger result when used to rank requests for review: sending the highest-scoring fifth to the AI judge captured 51% of its flagged failures, against 20% under random sampling. The same review budget found 2.5 times as many failures.

The ranking came at a fraction of the evaluation cost. Across a million multi-turn agent requests, they measured approximately $616 for Jev against $20,000 for the generative judge, with median latency of 0.38 seconds versus 4.7 seconds. Jev could screen the full traffic before the more expensive evaluator examined selected cases.

Selecting only the highest-risk fifth, however, skews the failure rate reported by the evaluator. That sample contains a much higher concentration of failures than the underlying traffic. They also tested probability-weighted sampling, giving every request a chance of review while assigning higher selection probabilities to higher Jev scores. The approach preserves an unbiased failure-rate estimate on average. On agent traffic, the lift over random sampling fell from 2.5 times to 1.4 times. The tradeoff buys a representative production metric while retaining some of the benefit from Jev’s ranking.

Langfuse has built Jev directly into its evaluator pipeline. Each typed question becomes a score attached to an observation, alongside scores from generative judges and code evaluators. Teams can score every support conversation for topic, frustration, scope, PII, or policy violations, then use those scores for alerts and experiments. Multiple questions share one inference request, with the state read once and each answer returned as a probability.

A typed verdict gives an evaluator something it can count, threshold, and compare across thousands of traces, but it doesn’t give the reviewer an explanation. Jev can flag an unsupported answer but can’t reliably identify the offending sentence, cite the missing source, or say which requirement the response violated. Its risk ranking can direct a generative judge toward more failures, and your harness passes its verdict to a generative judge to supply the written reasoning and failure diagnosis.

A verdict against a rubric leaves authorization open. An evaluator can conclude that a command satisfies the task criteria. It’s still down to the runtime to establish whether the agent may execute it, whether its credentials permit the operation, and whether the requested scope includes the effects. Evaluation can inform that decision but cannot grant the authority.

Final Verdict 



The model supplies the judgment. The organization supplies the accountability.

A workload does not make one decision; it makes a chain of them, and the mechanisms need not be the same at every step. Deterministic policy establishes whether a user can access a record. Decision inference selects among approved tools. Generative reasoning works out a plan when the available choices are not known in advance. Human approval authorizes an irreversible operation. The architecture is in the allocation of these decisions, not simply the orchestration of model calls.

Put that loop inside a workload that matters and it breaks into five decisions:  does this step need a tool, which tool, is the action authorized, how did the result turn out, and do we continue, finish, or escalate?

No single mechanism should own all five. Whether a step needs a tool, and which one, are fast choices from a short list, which is what a System One model is for. How the result turned out is where its limits show: three.dev found that Jev missed half the failures its generative judge caught on multi-turn agent traffic, and it can’t reliably say why an answer failed. So it screens and ranks, a generative judge diagnoses, and people establish ground truth. Whether the action is authorized should not be inferred at all. A probability that an action is allowed is a category error. That is policy, a lookup, with a human approving what policy reserves for people.

Prompt instructions are requests, and models honor them until they don’t (see: the OpenClaw that kept deleting email after being told to stop, in last winter’s edition). Enforceable permissions live at the execution boundaries: policy checks on every call, approval requirements for the actions that need them, and credentials that can be revoked without the agent’s consent. jev-mcp’s README draws the line in its own terms: auto is not authorization. Even good gates inherit a policy choice. One write-up found that tightening a gate from 0.97 to 0.99 let a credential upload through, because unclear calls pass by default. Somebody chose that default. Somebody owns it.

Accountability follows the same line. A model has no standing to be held responsible, and neither does a harness. The people who define the decision process own the conditions under which decisions are delegated: which decisions go to which mechanism, under what thresholds, on what evidence. The CTO can’t approve every operation, and a system that requires it has no leverage, so ownership, observability, and intervention stop being governance paperwork and become architectural requirements. Every class of decision needs a named owner. Every decision needs a record of what was decided, by which mechanism, on what basis. And there must be a way to stop the system that doesn’t depend on the system’s cooperation.



A model can return a verdict. A harness can carry it into execution. 
Only the organization can answer for the authority it granted.

Choosing a decision model is now the smallest part of the job. The price is low, the interface is close to a commodity, and comparable weights run on your own hardware. What remains is deciding where each decision is made, by which mechanism, under whose authority, and checked by what. A decision that lacks defined authority, an evidentiary basis, or an accountable owner has not been delegated. If you can’t name all three for a decision your system makes a thousand times an hour, you haven’t delegated it. You’ve abandoned it.

Those boundaries are also an attack surface. Every tool is reach, every credential is authority someone granted, and both are what an attacker inherits. The agent doesn’t need a new vulnerability to cause damage; it only needs to exercise an old one with permissions already granted. In a Nankai University study of Jev as an input-moderation judge, a strict routing policy kept 79 of 100 harmful requests from passing automatically and flagged 27 of 100 benign ones. That was before any attack arrived. 





Ask Jev is not a yes-man.  

Notes



Funnier is always better. Obviously. 



Excerpted from neural network godfather Warren McCulloch’s shirtless talk (1962). 



The pull request takes over the quote-post’s social function: a public response to somebody else’s work, with commentary attached. The difference is that the response can change the underlying artifact, run through CI, and potentially get merged.



Noul is clipped from Bernoulli, the distribution for a binary outcome. It reports P(yes), not a p-value, so results above 0.05 need not be hidden in the supplementary materials — call it the noul hypothesis, now a first-class engineering primitive. 



Bengio and Malkin, Machine Learning and Information Theory Concepts towards an AI Mathematician



viz. YAHP (Yet Another Hallucination Phenotype) 



The approach has a conceptual parallel in Stanford's Plato's Key, which transfers factual representations between models by manipulating their hidden states. Nimble pursues a related goal through contrastive training: isolate the fact that flips the answer, rather than the representation that encodes it. Different mechanisms, same underlying question: what information actually determines the model's judgment?



Hirundo: Perplexity and Cloudflare Decision Models Carry China Bias. We Patched Them and 13 Others



Masta: What is Jev and when to use it (with examples) (release); Introducing Classifiers with Jev (workshop) 



New in llama.cpp: Decision Models



https://github.com/google-research/harness2



fastmcp.experimental.transforms.jev_search



jev-mcp includes prepared-tool routing through jev_tool_route and a fused jev_step operation, so it spans both patterns.



Kev is a family of small decision models built on Qwen3.5 and Qwen3.8 and based on the architecture described in Jev’s Architecture Unmasked.



Jev vs the AI Judge: can a decision model replace it in production?



Langfuse changelog: Jev as Judge



I tried really hard to come up with a sixth, but five seems to be the number here. 