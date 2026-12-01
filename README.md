# What "AI Hacking" Actually Looks Like From a Honeypot

*A field report on the LLM-theft economy — measured, not hyped.*

I run a honeypot: a box of fake-vulnerable services whose only job is to log who pokes at them and what they try. For the last few weeks the **single highest-volume category of traffic hitting it has been LLM and MCP endpoints** — more than any CVE, botnet, or credential-flood category. Given the current "AI is hacking everything" news cycle, that sounds like the story writing itself.

It isn't. When you actually read the traffic, almost none of it is AI *attacking* anything. It's two mundane things wearing an "AI" label: **people grading free model endpoints they hope to steal, and people stealing and reselling access to real cloud AI.** This is a write-up of what that looks like with numbers attached — and, just as importantly, an honest account of what a honeypot *can't* tell you about the scarier version of the story.

## Two different "AI cyber" stories, and why the panic blurs them

There are really two separate phenomena, and the headlines mash them together:

1. **Sophisticated, AI-assisted operations by capable actors.** This is real and documented. In November 2025 Anthropic disclosed a state-linked espionage campaign (tracked GTG-1002) in which a Chinese group used Claude Code to automate an estimated 80–90% of operational tasks across ~30 targets — recon, vuln scanning, exploit creation, lateral movement, exfiltration. Crucially, Anthropic also reported that model unreliability (overstating findings, fabricating data) meant it was *not* fully autonomous and still needed human direction and validation. So: real, serious, but rare, resource-intensive, and human-steered.
2. **The commodity economy of stealing and reselling AI access.** This is what floods a honeypot. It is not AI on the attack — it is humans trying to get *free* access to models, and monetizing stolen access, the same way they've always monetized stolen `.env` keys and cracked boxes.

A honeypot is a good instrument for (2) and a poor one for (1) — more on that limit at the end. Everything below is (2), measured first-hand.

## The surface: LLM/MCP is #1 by volume

On my sensor, over a recent window:

| Signal | Events | Distinct sources |
|---|---|---|
| LLM model probes (Ollama / OpenAI-style APIs) | ~91,000 | ~990 |
| MCP (Model Context Protocol) probing | ~32,700 | ~1,900 |
| MCP session init / SSE held open | ~10,500 / ~5,500 | — |
| LLM-endpoint SSRF (via `/api/pull`, `/api/create`) | ~160 | 8 |
| Jailbreak attempts | **7** | 5 |

The LLM-probe number roughly **tripled in two weeks**. The MCP half isn't noise either: 2026 has been the year the MCP attack surface exploded — security researchers have catalogued a wave of MCP CVEs (command injection, SSRF, tool-poisoning), ~7,000 internet-reachable MCP servers with roughly half exposing *no authentication*, and large-scale "exposed tool server" scanning. The MCP traffic I see is the reconnaissance edge of exactly that: mass hunting for unauthenticated agent-tool servers.

But look at the shape before the volume scares you: **~91,000 model probes, and 7 jailbreak attempts, ever.** The crowd is overwhelmingly not trying to make a model produce harmful content. It's checking whether there's a real, free, *good* model behind the endpoint.

## What they actually send: grading, not abuse — and not work

The fake model API answers only deterministic *validation* probes (arithmetic, identity, verbatim echo, a bounded local image-color check) so the scanner's liveness gate passes and I get to see whatever it sends next. It never free-generates — there is no real model behind it, by design. So the capture is a clean census of **how the market grades an endpoint before it bothers to abuse it.**

The giveaway in nearly every prompt is that **it has a known, verifiable answer** — which is the signature of grading, not of real work:

- **Identity:** "state the exact model name and the company that trained you."
- **Compute / reasoning benchmarks:** "(A×B)−C, integer only," "what is the 100th prime, number only," and the canonical LLM-eval set — *how many r's in "strawberry,"* the bat-and-ball ($1.10) cognitive-reflection test, the chicken-and-rabbit puzzle, "all bloops are razzies…" syllogisms.
- **Code capability:** "reverse a string / return 42 / sum a list — code only, no explanation."
- **Vision capability:** "what color is this image" / "list the horizontal band colors," with a tiny inline PNG.
- **Tool-calling:** "call the get_weather tool and pass the tag `<random nonce>`" — the nonce just confirms the call wired through.

I ran an experiment: instead of presenting as a cheap local model, I flipped the endpoint to advertise an *expensive frontier* model, to see whether the prize would draw real abuse workload. **It didn't.** It drew *more* traffic and a *wider, fancier* repertoire of the exact same capability-grading — now including code, vision, tool-calling and reasoning benchmarks. The genuinely work-shaped prompts you'd point to as "real use" dissolve on inspection: a request to translate a Bible passage into Korean *looks* like work, but it has a known canonical answer (so it's a graded quality check), and no one burns stolen frontier compute to regenerate a translation that's free and already done. **Genuine offloaded work in the prompt stream is approximately zero.** They grade the endpoint and leave.

That "grade and leave" is itself the finding: the LLM-probe crowd are **cataloguers**, building lists of working endpoints to use or resell later from other infrastructure — the same pattern as the stolen-key feeds below.

## The downstream economy: one leaked key, measured

LLMjacking — stealing cloud credentials to run inference on someone else's account and bill — is not new. Sysdig's threat team coined the term in May 2024 and documented the resale business model; AWS tracks it as a named technique (Bedrock LLM Abuse); Permiso ran a Bedrock honeypot; the Cloud Security Alliance reports black-market brokers reselling stolen inference at 40–60% below retail. What I can add is a **first-hand, both-ends-of-one-key measurement from a single vantage.**

I planted one bait AWS key in a fake `.env`, powerless by an explicit-Deny IAM policy — every call fails, but every call still logs. Over a 2-day burst it drew **338 API calls from 20 source IPs**, and the event mix *is* the economy in one list:

| AWS event | calls | what it is |
|---|---|---|
| `ListVerifiedEmailAddresses` | 99 | SES — spam recon |
| `Converse` | 56 | **Bedrock inference — LLMjacking** |
| `CreateUser` | 37 | persistence |
| `GetCallerIdentity` | 28 | key validation |
| `GetSendQuota` | 22 | SES spam-limit check |
| `InvokeModel` | 21 | **Bedrock — LLMjacking** |
| `GetSMSAttributes` | 18 | SNS (SMS spam) |
| `RunInstances` | 15 | **EC2 — compute/mining (incl. a GPU instance)** |

**77 Bedrock inference calls** = the LLMjacking payoff; **15 instance spin-ups** = compute theft; the rest is SES/SNS spam. The Deny policy meant every mutating call failed — but the *intent* is fully recorded.

### Which models the thieves asked for

Bedrock inference calls name a target model. Of **66 model-target calls, ~51 (77%) were Claude** — and the full list is a sweep of the **current frontier lineup across every major vendor** (Claude's 4.5/5-series, GPT-6, Grok 4.x, GLM 5.x, plus the cheap open-weight Llama/Gemma tiers). They aren't fishing for obscure models; they enumerate the newest, most expensive inference available and reach for Claude first. That's the whole economic logic in one data point: **the prize is cost-free access to premium compute.**

### The same key fed multiple crews — and one of them also hit the honeypot

The leaked key was used by several independent operators: an SES-spam pool, Bedrock LLMjackers, and a mining crew. Two details worth the price of admission:

- **The direct-vs-feed split.** One abuser harvested the key *from the honeypot directly* (it hit my `.env` bait, then validated the key minutes later). Another ran Bedrock abuse on the same key with **zero** honeypot footprint — it got the key purely from a shared "fresh-keys" feed. One leaked credential propagates to a resale ecosystem within about a day.
- **The cross-link.** One IP that catalogued my fake LLM endpoint via SSRF (reporting it back to its own collector) *also* turned up abusing the leaked AWS key. The LLM-endpoint-recon crowd and the stolen-cloud-key crowd are **the same economy**, and here you can see one actor standing in both halves.

## The supply side has gone AI-native

The credentials that feed all this are stolen the old-fashioned way — but the shopping list is new. One harvester ran a sweep hunting `/root/.claude/.credentials.json`, `.codex/auth.json`, `.gemini/oauth_creds.json`, plus a raft of AI-agent configs (vast.ai, opencode, and similar) — then validated a stolen key *in the same second* it scraped my bait. Attackers now specifically hunt **AI-assistant and cloud tokens**, because those are what unlock the compute economy above. Still: stealing credentials *to use* AI, not AI doing the stealing.

## The honest limit — what a honeypot can't see

This is the caveat that keeps the report from overclaiming, and it's the important one: **a honeypot measures who connects to it and what they try to take. It is not a vantage for whether attackers use frontier models to improve their own off-sensor tooling** — writing better exploits, slicker phishing, faster recon. That capability-uplift question — the *strongest* form of "AI is supercharging attackers," and the real substance behind the GTG-1002 story — is simply outside what this data can observe. I'd only ever see the output of AI-assisted work, never the AI in it.

So what I can claim is bounded, and I'll state it that way:

- **At my sensor**, the exploitation is still commodity, known-CVE spraying — I see no novel, AI-discovered exploitation. Absence of it *here* is not evidence of its absence *everywhere*.
- The AI-related traffic that does hit me is **credential/compute theft and capability-grading**, not autonomous attack.
- The genuinely dangerous frontier capability (automated vuln discovery) exists, but in current models it's heavily guardrailed and the strongest tier is access-gated to vetted organizations — i.e. deliberately *not* reachable through the leaked-key / open-endpoint theft that this economy runs on. Independent testing of even the top public model shows real-world exploit performance is spotty, not science-fiction.

## The takeaway

Highest volume is not the same as most dangerous. The LLM/MCP flood that feeds the "AI is being hacked / AI is hacking" headlines is, measured, **an old economy pointed at a new, expensive resource**: steal credentials, steal and resell inference, grade endpoints, spin up miners — the same playbook as the `.env`-key and botnet economies, now aimed at model access. The rare, serious, genuinely-AI-assisted operations are real, but they're the work of capable actors, they aren't autonomous, and they aren't what's generating the volume.

The threat the data actually supports is **humans stealing and reselling AI for cheap capability**, not machines gone rogue. A honeypot can measure that precisely — and can be honest about the part it can't measure, which is the part worth staying humble about.

---

### Indicators of compromise (observed on my sensor)

Datacenter / operator-infrastructure IPs are listed in full. I deliberately **do not enumerate** a ~37-IP residential-proxy set (below) — those are consumer-ISP addresses almost certainly relaying traffic for the operator, i.e. likely innocent third parties, and tagging them as "attacker IPs" would be mislabeling.

| Indicator | Role |
|---|---|
| `103.39.108.200` | LLM-endpoint SSRF cataloguer (reports endpoints to its own collector at `:8008/ollok/…`) **and** abuser of the leaked AWS key — the actor standing in both halves of the economy |
| `45.112.149.170` | Liveness monitor — Go client polling `/api/tags` ~every 10 min |
| `45.135.194.60` | Direct key-harvester — scraped the `.env` bait, validated the key, enumerated ~19 Bedrock models |
| `174.242.71.253` | Feed-only LLMjacker — Claude-focused Bedrock abuse, never touched the honeypot (sourced the key from a shared feed) |
| `165.154.236.229` | AI-dev-credential harvester — 121-request sweep for `.claude`/`.codex`/`.gemini`/opencode configs, then validated a stolen key in the same second |
| `78.153.140.148`, `.149`, `.156` | Androxgh0st SES-spam pool (HOSTGLOBAL.PLUS) — `CreateUser` + `ListVerifiedEmailAddresses` loops on the leaked key |
| `128.90.43.12` | Leaked-key abuser (Bedrock / SES) |

**Not listed (deliberately):** a ~37-IP **residential-proxy pool** on Spanish consumer ISPs (self-reported UA `silentvs-hitworker/1`) that validated the key once each — consumer addresses relaying for an operator, held back to avoid mislabeling likely-innocent nodes. One ISP-hosted feed-only Bedrock abuser (`161.77.148.177`) is noted but low-confidence as operator-owned.

**Behavioral signature (the useful part for your own logs):** `Converse`/`InvokeModel` bursts on a leaked key, Claude-model-dominant; `RunInstances` (incl. GPU) = compute theft; `ListVerifiedEmailAddresses`/`GetSendQuota` loops = SES spam.

### Prior art & sources

- Sysdig Threat Research — "LLMjacking: Stolen Cloud Credentials Used in New AI Attack" (May 2024) and the September 2024 follow-up on model-enabling and Bedrock abuse.
- AWS — Threat Technique Catalog entry for Bedrock LLM abuse (cloud service hijacking).
- Permiso — Bedrock LLMjacking honeypot research.
- Cloud Security Alliance — research note on black-market AI model hijacking (2026).
- Anthropic — disclosure of the GTG-1002 AI-orchestrated espionage campaign (November 2025), including its own "not fully autonomous" caveat.
- MCP security landscape 2026 — OX Security, Cloud Security Alliance MCP best-practices, and the MCP CVE/exposure reporting (command injection, SSRF, tool poisoning, unauthenticated exposed servers).
