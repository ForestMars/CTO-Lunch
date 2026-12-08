

Black October
No Shade No Shine
Asymmetric Warfare
Fail Open Defences
The Omega Protocol
Accountability Management
CTO Playbook





On November 27, Reuters reported that hackers had breached Cloud One, the U.S. Air Force's flagship cloud computing platform, a multi-tenant control environment (whose control plane hosts 189 production systems from air-defense radar networks to munitions tracking),  presumably protected by the most impregnable cyber defense known to man, with the possible exception of our office’s stationery cupboard, where one box of staples is guarded by keycard access, two video cameras, something that looks like a retinal scanner and a woman called Brenda.

By Saturday, the Associated Press had supplied a rather important update: the intrusion actually occurred earlier this year, was described by a source as a minor nuisance, and did not affect mission-critical or classified systems. The Pentagon’s Cyber Defense Command had already mitigated the threat and strengthened the platform’s defenses.  

TSMC’s fabs are guarded like national assets. Its employee files lived in a cloud provider’s backend. (Sad trombone.) On November 8, a threat actor posted a 499-row sample to a dark web forum: names, bank account numbers, emergency contacts, job titles, dates of birth. The full dataset, they said, covered 46,000 current and former TSMC employees and was available for three bitcoin. Four days later the company told the SEC that staff records had surfaced online and matched what the provider held, but its own systems showed no sign of compromise, and that neither production nor customers were affected. Still, if you consider the attack vector of October’s Binance hack—the largest theft in the history of human civilization—which relied on employee spear phishing, this is the kind of thing that might keep you up at night. 

Black October 

A stolen build variable can be turned into an attacker-funded inference account. As we saw in the attack on Railway's shared build infrastructure, where a perpetrator escaped filesystem isolation, used a build credential to reach an orchestration host with KMS access, decrypting customer variables across roughly 100,000 workspaces. Unauthorized inference charges reached $740,000. Big yikes. Railway was just one of nine AI developer platforms to disclose breaches in October, exposing environment variables, provider keys, agent telemetry and build infrastructure. The risk is even greater on unhardened neoclouds, which rent GPU capacity without the decade of identity and egress security operations hyperscalers have built. (So much for compounding.)  Stolen inference credentials can finance $100,000-a-day LLMJacking runs on your balance sheet before the next billing cycle closes. And you thought your software engineers just had an increased appetite for more tokens. 

The attacker in these cases needed neither the data nor the infrastructure. The victim had already provisioned the computational authority, and the attacker borrowed it. That changes what compromise costs. An intrusion that once required exfiltration to pay now pays on inference alone, and you’re the one paying, or at least accountable. Someone authorized that credential to provision additional services, reach premium models, route inference across regions and incur open-ended spend. A valid API key proves only that the attacker held it, its lack of authority notwithstanding.  Moreover, it tells you zilch about who’s accountable for the authority being used. (Spoiler: you.) 



The new infra brought about by AI earns its commercial value by concentrating capabilities. Which also concentrates authority, credentials and the consequences of getting security wrong.

By Friday, October 23, the prospect of a very bad weekend was hardly the product of an overexcited security Twitter. AI-assisted researchers had uncovered critical flaws in foundational web infrastructure and produced working demonstrations of exploitation. The affected software had an enormous installed base:  Censys counted nearly 40 million internet-accessible services reporting affected versions, although that version-based estimate did not establish that every service was actually vulnerable. Attack traffic had already begun before public disclosure. Cloudflare recorded thousands of attempts in the preceding ten hours, hundreds of thousands within two hours of disclosure, and millions altogether. Attackers were modifying their requests to evade defensive rules. Cisco Talos observed attempts within hours; Arctic Wolf found attempts to make targeted servers download additional software. Federal agencies were urging organizations to install emergency fixes or disconnect systems they could not secure promptly. The concern wasn’t simply that AI can find vulnerabilities faster but that the vulnerabilities were already out, the targets were everywhere, the attackers active. Cancel your weekend plans, it’s the Bugpocalypse. 

Then the weekend passed. The anticipated wave of mass compromise never arrived. The attacks were real, but the early activity consisted largely of scanning for vulnerable systems and scattered attempts to deliver additional malware. Investigators found little evidence of reliable exploitation at scale. The vulnerabilities proved unusually difficult to exploit consistently, while emergency patching and defensive measures were already underway. Cloudflare had deployed protections for its customers before public disclosure, and organizations began moving affected systems to fixed releases. By October 28, Axios was reporting that millions of attempts had yielded few successful attacks, crediting both the difficulty of exploitation and the work defenders had done. The danger had been real; the defenses had held. For the moment. 



A vulnerability is disclosed. Someone develops a working exploit. Someone uses it against a real target. The exploitation produces consequential damage at scale. Those stages can follow one another quickly, but they’re not interchangeable. A proof of concept is not a mass compromise, and a successful intrusion into one environment does not mean every exposed system is about to fall, let alone the entire Internet. (But always non-zero.)

A run of disclosures convinced much of the industry that the internet would end by Monday, which it declined to do, which should not be taken as proof that the vulnerabilities were harmless, though it did offer a glimpse into the fickleness of online attention, which had already moved on to the latest AI dance craze, albeit with the threat of Bugpocalypse still looming over a more general sense of panic fatigue. 

No Shade No Shine 

November seemed to deliver the outages October had threatened. In the space of five days, Microsoft 365 lost email and collaboration services for nearly 24 hours; the FAA halted departures nationwide (contributing to more than 18,000 flight cancellations over three days); United suspended departures; and a software bug at JPMorgan Chase slowed transactions across the banking system. After a month of stolen credentials and compromised infrastructure, it was getting harder to dismiss the possibility that the attacks were moving from access to disruption. The pattern certainly looked familiar.

Except that it wasn’t an attack. The FAA was in the middle of replacing aging copper connections with fiber when a newly installed router in Arkansas overwhelmed older network equipment. Microsoft’s outage traced to a latent defect in a July gateway update, exposed when failover traffic hit a system already operating with reduced capacity. Chase’s transaction delays came from a bug in its own on-prem hardware. Different systems, different failures, no common adversary, per se. But together, the outages exposed an increasingly visible operational risk: maintaining, upgrading and changing complex infrastructure while it is still carrying production workloads, an increasingly visible consequence of the very work intended to make these systems more secure by replacing legacy infrastructure, applying updates and closing vulnerabilities before someone can exploit them.



October exposed the cost of leaving the infrastructure alone. 
November exposed the cost of trying to fix it while everything was still running. 

Google’s November 16 Threat Intelligence report found exploit_agent on an exposed staging server, alongside evidence of stolen data and scripts for internal reconnaissance, brute-forcing and webshell installation. The multi-agent framework compares patched and unpatched software, identifies candidate vulnerabilities, generates exploits and attempts to execute them without human intervention. Google’s September report had not yet observed a fully autonomous exploitation pipeline operating against real targets; the November finding thus marks a change in what Google has observed, but not necessarily when the capability emerged; the operator labeled the deployment a pilot, and Google published no success rate. Nothing confines that capability to patches. Give an agent a finished product and ask it to work backward from the interface and behavior toward the specification, at increasingly negligible marginal cost.

GreyNoise uncovered an intrusion campaign that turned Check Point's own firewall-management infrastructure against its customers. Tracked as GT13,  the campaign compromised 24 Security Management Servers across at least 22 organizations in 17 countries. The attackers obtained firewall databases, credentials and internal certificate-authority material, issued administrative commands and altered security policies, in some cases effectively disabling the protections those systems were supposed to enforce. They were not simply inside the network. They had gained control of the machinery governing its defenses. When other threat actors began probing one of their compromised relays, they even took steps to protect their own infrastructure. GreyNoise suspects sophisticated automated tooling, potentially AI-assisted, although neither AI involvement nor attribution has been established.

Then came OPTIMJACK, a reminder that you don’t even have to breach a company’s servers to own its users. Attackers compromised Optimizely’s Web Experimentation platform and injected malicious JavaScript directly into customer-hosted CDN scripts across 178 organizations (including Zoom, GitLab, Salesforce, CNN, & Fox) delivering credit card skimmers, crypto wallet clippers, and iOS exploit kits straight into visitors’ browsers. Marketing teams routinely wire client-side A/B testing tools and tag managers into production with blanket Content Security Policy exceptions, effectively handing an external vendor arbitrary code-execution authority on the main thread. For those of you still asking, ok but how did they do it, Optimizely’s signup flow was broken so an admin could be impersonated with out their credentials. 

The absence of an internet-wide catastrophe does not make October’s incidents harmless, any more than it provides future guarantees. It means that the distance between a viable attack and widespread damage still depends on what defenders do: patching, isolating systems, rotating credentials, changing trust relationships and shutting down exposed paths. The defensive response is part of the incident, even when it is less exciting to post about.

Asymmetric Warfare

The attacker-defender asymmetry law as classically stated observes that attackers need one viable path while defenders need every path covered, every intrusion detected, and the damage contained, at machine speed, in a stack whose patch window is now measured against the time it takes for an agent to read the patch. Like the oft-abused Pareto principle, it is first and foremost a law of resource allocation. 

The attacker can distribute the search across agents, discard failures and concentrate on whichever opening works. The defender has to understand the consequences of changing any one component while preserving everything that depends on it.  A vulnerability can be identified in minutes; safely remediating it may take days. A rushed fix can create an outage, while a delayed one leaves the vulnerability exposed. Even the work of catching up can be another source of failure.

Attackers can externalize the cost of failure onto their targets. Defenders cannot: they own the systems, the interruptions and the recovery. Giving automated systems more authority without making that authority accountable simply transfers the defender’s operational risk to a faster, less supervised decision-maker. 



Giving automated systems more authority without making that authority accountable simply transfers the defender’s operational risk to a faster, less supervised decision-maker.

The vulnerabilities themselves are not particularly exotic. The UK’s NCSC (National Cyber Security Centre) notes that agentic attacks exploit the usual suspects:  secrets committed to repositories, misconfigured infrastructure-as-code, default credentials, inadequate API protections and excessive permissions. (IOW, bush-league mistakes.) What has changed is the economics of finding and exploiting them: how quickly, persistently and cheaply those tools can be deployed. An agent can enumerate endpoints, test credentials, parallelize reconnaissance, interpret error messages and adapt its next attempt continuously, at negligible marginal cost. It does not need to discover a spectacular new vulnerability or zero-day when it can try every door on your entire campus.

Attackers now move in minutes, defenders in hours. (At best.) Amazon CSO Steve Schmidt caught an AI agent in a honeypot running 94 steps, from reconnaissance through payload delivery, in 12.7 minutes with no human involved. TrustedSec founder David Kennedy, a former NSA operator, watched a client get hit by more than 30 types of agents that probed the infrastructure, got in with valid credentials, exploited a flaw in two-factor handling, exfiltrated data and ransomwared the file system in 14 minutes. The company took about four and a half hours to realize it had been compromised.  A four-and-a-half-hour detection window is of little comfort when the attack takes fourteen minutes.

But wait, it gets worse. 

Fail Open Defences 



The AI tools a defender reaches for to defend against an asymmetric attacker are asymmetric in their own way.

The platform is the new trap. Frontier labs trained cyber refusal into their models, and that restriction sits at a central choke point: it hamstrings only the models those labs serve. A defender’s assistant may decline to analyze a malware sample, while an attacker using open weights can fine-tune the refusal away. 

Cyber refusal is one problem; relying on an external (or attacker-touched) cloud model in the middle of a breach is another: leaking your forensic context to a third party and blurring the line between analyst and intruder, a distinction the provider’s classifier cannot reliably make. Your attackers may also be watching you watch them. The incident data that explains what happened to you—and how you responded—is the last thing that should be leaking. 

The asymmetry doesn’t go away as you add defenses, because each new instrument, agent and credential reproduces it at a smaller scale. A refusal that a clever paragraph can talk around is not a security boundary: a model that cannot reliably refuse cannot safely authorize. A stolen key reproduces the same failure in financial terms: the victim provisions the authority, the attacker exercises it, and the credential holder gets billed. Each additional instrument, agent or credential adds another vector.

Every layer has the same structure and the institutions most associated with AI safety are not ahead of this either. METR, which evaluates frontier models for dangerous capabilities, disclosed two security incidents in August: in one, attackers found a fail-open authentication bug in a researcher’s publicly exposed agent orchestration dashboard, extracted an API key, and burned roughly $600,000 in model credits over three weeks before anyone there noticed; in another, attackers systematically probed METR’s public infrastructure for internal evaluation data. These are incidents that METR disclosed; there’s no way of knowing how many incidents they have had and not disclosed yet.  

A defensive architecture assumes this. Inference is pre-built and local. (Build-or-buy solutions exist, cough cough.)  Zero egress execution. Context persisting past the session, append-only records so the story can’t be quietly edited. And detection, judgment, authorization and execution all run as separate controls with separate credentials, so a defensive agent cannot unilaterally brick production. The November outages are the argument for that last item: a well-intended patching machine with unbounded authority is a perfectly good way to take yourself offline.

Where Will It End? 

It stops where authority stops living in the agent. The agent proposes a tool call. A gateway that every call passes through evaluates the proposal as a principal, action, resource and context, default-deny, and only the gateway (only) forwards authorized calls using credentials it controls.. The agent holds a request and no authority, so a prompt injection can change what the agent asks for but cannot change what it is allowed to get. AWS shipped this as a managed service in March, when AgentCore Policy went generally available, evaluating Cedar policies at the gateway on every agent-to-tool call. The engine matters less than where the enforcement point sits: OPA holds the installed base, Cedar's default-deny and order-independent evaluation make policy sets analyzable, and AuthZEN 1.0 standardizes the interface between the enforcement point and whichever decision engine it uses.

Credential custody extends the same boundary to spending. A key valid for everything it can reach turns a stolen environment variable into somebody else’s inference budget. Where the gateway holds the credential, each action carries parameter bounds and a spend reservation, and a threat actor inherits a token that works once, inside limits set in advance. The IETF’s Internet-draft Agent Action Decision Protocol proposes a contract for this: obligations that fail closed, atomic budget reservation, evidence sufficient to re-derive every verdict, and no autonomous execution of irreversible actions. Mandiant’s LLMjacking investigations show the cost of skipping it: stolen cloud identities used to enable unused model services, create API keys, provision GPUs and route inference through underground marketplaces. 



Other layers address adjacent authorization problems. Relationship-based authorization (ReBAC), exemplified by Google's Zanzibar and OpenFGA, derives permissions from relationships such as ownership, organizational membership and delegation, rather than roles or attributes alone. Microsoft's Agent Governance Toolkit (AGT) introduces an enforcement layer between MCP clients and tool servers. At the identity layer, the IETF's WIMSE working group is developing an AI Identity Management System draft, while RFC 8693's OAuth Token Exchange distinguishes the subject on whose behalf a request is made (sub) from the actor ultimately exercising that authority (act).

 To make these controls operational, maintain three maps that tell you where to apply them: (1) the real external attack surface, with a named owner and a reason for every exposed service;  (2) an inventory of authority rather than credentials, covering what each key, runner and integration can reach, create, assume and spend; and  (3) the dependencies, with small fault domains, canaries and rehearsed rollback paths, because a team that can ship a fix in minutes but can’t reverse it has swapped one vulnerability for another. Containment decisions get made in advance: a compromised build identity revocable without taking down deployment, an anomalous model key throttled without touching unrelated workloads.



Accountability must attach to consequential decisions, not merely appear on an org chart.

The last layer of the recursion is organizational, and it’s the one CTOs own.  Every consequential identity and critical service needs an accountable owner, and every exception needs someone willing to accept the risk, with an expiry date. A CTO cannot guarantee that nobody finds a way in. They can ensure that a stolen credential doesn’t inherit authority over the entire estate, that a compromised component doesn’t become a universal point of failure, and that the people responsible for fixing a system have the authority to do so safely.

The Omega Protocol

This changes what a CTO needs to know about the infrastructure they are responsible for. Most organizations have an asset inventory, some form of identity management and a collection of architecture diagrams. Significantly fewer have a reliable picture of how those three relate: which externally reachable services lead to which identities, what those identities can subsequently access, and which other systems depend on the services being modified. The connections are where the interesting risks live.

Our starting point is to insist on three maps, maintained together:





External attack surface: Partner portals, forgotten staging environments, employee apps, supplier integrations, and legacy services. Every exposed service needs a named owner and a clear reason to be public; otherwise put it behind authentication or take it off the internet. The NCSC warns these peripheral systems are where agentic frameworks enter.



Authority graph: Not a credential list, but what every key, service account, OAuth app, build runner, and integration can read, assume, decrypt, provision, or spend, and who can revoke it. Railway’s build runner reached KMS and customer secrets far beyond build duties; Mandiant’s LLMJacking cases show stolen cloud identities enabling model services, minting keys, provisioning GPUs. Enforce short-lived identities, separation of duties, tight scopes, and hard spend caps, not post-mortem billing alerts.



Operational blast radius: Service dependencies, owners, and failure/rollback paths. November’s outages show what happens when patch speed outruns safe rollback: keep fault domains small, ship via canary or progressive rollouts, and rehearse automated recovery so rapid fixes do not turn production into a test harness.

Here’s where short-lived workload identities, narrowly scoped credentials and separation of duties stop being abstract zero-trust principles and become practical risk controls.  A build runner should have the authority to build; it should not be able to decrypt every customer’s secrets or administer the orchestration plane. A deployment agent should have deployment authority, not unrestricted access to the organization’s cloud account. Model-provider credentials should be scoped by project, environment and model, with hard usage quotas and spending ceilings. A stolen key that can invoke one particular model for one particular workload is a different proposition from a stolen key that can provision additional services, access premium inference across regions and spend without a meaningful limit.

Containment cannot wait for an analyst to find the service owner and get permission. Decide it in advance: a compromised build identity revocable without taking down the deployment platform, an anomalous model key throttleable without interrupting unrelated workloads, a suspicious runner isolated without disconnecting production.

In the next architecture review, pick a production service and follow one compromised identity: what can it read, change, assume, deploy, decrypt, provision or spend, and how long to contain it? Then take a routine change: if it fails, how much goes down, and how fast does it reverse? If nobody can answer both, you know neither your security posture nor your operational resilience.

Accountability Management 

The point of this architecture is to let organizations delegate execution at scale while retaining control over the authority our software exercises. Every consequential action needs an enforceable authorization decision: who is acting, on whose authority, for what task, against which resource, and within what scope. The agent proposes; the policy decision point evaluates; the enforcement point controls execution. Those controls must operate outside the model, apply at each consequential action, and leave an auditable record of what was authorized and what actually happened.

But an architecture cannot assign accountability by itself. The security team cannot own permissions it has no authority to change. The infrastructure team cannot be held responsible for uptime if it lacks the resources and authority to modernize the systems it operates. A vendor relationship cannot make responsibility for a credential disappear, particularly when the customer controls what that credential can access. Every consequential identity needs an owner; every critical service needs someone accountable for its security and availability; every exception needs someone willing to accept the risk, and an expiry date. Workloads need accountability at every consequential decision point, not merely an owner named somewhere on an org chart.



The attacker gets to choose where to look. 
A CTO still gets to decide what happens when they find something.

The same agents that probe your estate also read what you ship. Google’s exploit_agent found its candidates by comparing patched and unpatched builds, and defenders now measure the patch window against the time an agent needs to read the patch. Nothing confines that reading to patches. Hand the agent a finished product and it works backward to the interface, the behavior and the specification, at the same negligible marginal cost.

There is a larger implication here, though, which takes us beyond security. Software used to implement operations somebody had already decided upon. Increasingly  though, it receives an objective, selects and invokes other software, evaluates the results and revises its approach until the objective is achieved. Systems increasingly act as operators—software now writes, operates and reads the software that does the work—and the organizations deploying them need to own what those operators do. Once it can read everything, what remains for a vendor to own? At what point does that cease to be software as we’ve understood it, and become something else entirely?



CTO Playbook: 30/60/90 



Three operational metrics deserve particular attention: the percentage of consequential tool calls passing through an enforcement point, the percentage of actions attributable to a specific agent and sponsor, and the time required to revoke a compromised agent’s authority across all downstream services.

These tell you the CTO considerably more about the security of an agentic deployment than counting the number of safety filters in its system prompt.

30 Discovery & Ownership — Inventory agent identities, shared service accounts, tool connections, credentials and protected resources. Map the actions each production workload can execute. A machine-readable agent-to-resource authority map, with a named sponsor and owner for each workload.

45 Revoke Client-side Execution Rights — Move A/B testing and feature flags server-side or to the edge. Where third-party browser scripts are unavoidable, enforce strict Content Security Policies (CSP) without wildcard nonces, pin Subresource Integrity (SRI) hashes, and treat marketing tag managers as untrusted production code paths rather than harmless UI configuration.

60 Enforcement Boundary — Install PEP (policy Enforcement Point) middleware at the tool boundary. Select OPA or Cedar for PDP (Policy Decision Point) evaluation; connect authoritative identity, relationship and business-state data through PIPs (Policy Information Point). Implement session-scoped delegated credentials and target-specific token exchange. Every tool invocation is evaluated against a structured action policy before execution. Protected APIs perform their own authorization checks. 

90 Adversarial & Failure Drills — Exercise prompt injection, tool poisoning, cross-tenant access, credential replay, repeated mutations, interrupted approval flows, policy-service outages and revocation. Tested enforcement coverage, per-action audit receipts, working cancellation and recovery procedures, and a documented exception register.  









Notes



Hackers Breach Air Force Cloud One



GreyNoise Threat 13.



“The whole concept of Google Tag Manager was that you could give marketing departments the ability to add ‘tags’ to the website without having to involve engineering. That's how we got 10MB of javascript with every news article.” —stickfigure



In formal action logic, this cascading state-propagation trap is known as the ramification problem, where a single local change induces indirect, secondary shifts across an entire state space without a clean local boundary. Daniel Dennett and Jerry Fodor generalized it as a problem of holistic, informationally unencapsulated relevance, meaning in a tightly coupled system, no component sits safely outside a patch’s blast radius.



Honestly, even AIR-Kit is of little use for that immediate scenario. 



Both incidents occurred last Spring, however METR did not disclose either until August, and even then limited the disclosure's accuracy cutoff to July 30, leaving open how many other incidents remain behind the curtain. See METR’s security update and Dark Reading’s coverage of the credential theft and endpoint probing.



AIR-Kit: AI Incident Response Kit



XACML established the PEP/PDP separation two decades ago, but its XML overhead and rule-combining ambiguity made policy sets hard to reason about, which is why modern gateways favor analyzable DSLs like Cedar and Rego alongside AuthZEN's JSON-over-HTTP contract.



Calling short-lived credentials “best practice” fails to disambiguate abstract zero-trust principles and practical risk controls.