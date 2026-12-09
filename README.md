# What "AI Hacking" Actually Looks Like From a Honeypot

*A field report on the LLM-theft economy.*

*[@its_pickle_rickk](https://infosec.exchange/@its_pickle_rickk) · Phoenix A honeypot project · data from 31 October to 30 November 2026 · first published 2026-11-30 · revision 4 (2026-12-08), see [Revision history](#revision-history)*

My honeypot is a box of fake, vulnerable-looking services that logs who connects to it and what they try. Since late October it has also been posing as an LLM endpoint and an MCP server, and those decoys have drawn well over a hundred thousand requests. Given the current "AI is hacking everything" news cycle, that sounds like the story writing itself.

It isn't. When you actually read the traffic, almost none of it is AI *attacking* anything. It's two mundane things wearing an "AI" label: **people grading free model endpoints they hope to steal, and people stealing and reselling access to real cloud AI.** This is a write-up of what that looks like with numbers attached — and, just as importantly, an honest account of what a honeypot *can't* tell you about the scarier version of the story.

## The surface: a new slice of traffic, not the biggest one

On my sensor, from when the decoys went up on 31 October to 30 November 2026:

| Signal | Events | Distinct sources |
|---|---|---|
| LLM model probes (Ollama / OpenAI-style APIs) | ~91,000 | ~990 |
| MCP (Model Context Protocol) probing | ~32,700 | ~1,900 |
| MCP session init / SSE held open | ~10,500 / ~5,500 | — |
| LLM-endpoint SSRF (via `/api/pull`, `/api/create`) | ~160 | 8 |
| Jailbreak attempts | **7** | 5 |

**For scale:** this is not the biggest thing hitting the sensor. RDP, VNC and TLS noise each run to millions of events over the sensor's life, twenty to forty times the LLM figure. Counted by distinct sources instead of events, MCP and LLM probing come fourth and fifth, behind SSH, VNC and RDP login attempts. An earlier version of this report called LLM/MCP the #1 category by volume. That was wrong, and I have removed it. What is true is that this traffic is new, and that it grew quickly: weekly LLM probes went from about 6,400 in the first week of November to about 47,900 in the week of 23 November. That peak came from *fewer* sources than the weeks before it (about 210), so it was a handful of heavy pollers, not a wider crowd, and the following week fell back to about 15,700.

**The MCP half is mostly a census.** More than half of the MCP events carry the user agent of one internet-measurement scanner (`Infrawatch/1.0`), and most of the rest come from generic Python HTTP clients. Nearly all of it is discovery: opening a session, or holding a stream open. Actual tool calls numbered about a dozen. That fits the wider picture: Censys counted roughly 12,500 internet-reachable MCP services in April 2026, and the protocol does not require authentication by default, so there is a lot to count. What I see is people counting it.

Now the shape of the LLM half: **~91,000 model probes, and 7 jailbreak attempts in the whole period.** The crowd is overwhelmingly not trying to make a model produce harmful content. It's checking whether there's a real, free, *good* model behind the endpoint.

## What they actually send: grading, not abuse — and not work

The fake model API answers only deterministic *validation* probes (arithmetic, identity, verbatim echo, a bounded local image-color check) so the scanner's liveness gate passes and I get to see whatever it sends next. It never free-generates — there is no real model behind it, by design. So the capture is a clean census of **how the market grades an endpoint before it bothers to abuse it.**

The giveaway in nearly every prompt is that **it has a known, verifiable answer** — which is the signature of grading, not of real work:

- **Identity:** "state the exact model name and the company that trained you."
- **Compute / reasoning benchmarks:** "(A×B)−C, integer only," "what is the 100th prime, number only," and the canonical LLM-eval set — *how many r's in "strawberry,"* the bat-and-ball ($1.10) cognitive-reflection test, the chicken-and-rabbit puzzle, "all bloops are razzies…" syllogisms.
- **Code capability:** "reverse a string / return 42 / sum a list — code only, no explanation."
- **Vision capability:** "what color is this image" / "list the horizontal band colors," with a tiny inline PNG.
- **Tool-calling:** "call the get_weather tool and pass the tag `<random nonce>`" — the nonce just confirms the call wired through.

I ran an experiment: instead of presenting as a cheap local model, I flipped the endpoint to advertise an *expensive frontier* model, to see whether the prize would draw real abuse workload. **It didn't.** It drew *more* traffic and a *wider, fancier* repertoire of the exact same capability-grading — now including code, vision, tool-calling and reasoning benchmarks. The few work-shaped prompts look like grading too: a request to translate a Bible passage into Korean *looks* like work, but it has a well-known reference answer, which makes it a convenient quality check. That is my reading of it, not something the prompt proves. **Genuine offloaded work in the prompt stream is approximately zero.** They grade the endpoint and leave.

One limit on that finding: my endpoint never generates text, so nobody *could* have used it for real work even if they wanted to. What I am measuring is what scanners send on first contact, before they decide whether an endpoint is worth using. It says how the market tests, not what it does with an endpoint that passes.

That "grade and leave" is itself the finding: the LLM-probe crowd are **cataloguers**, building lists of working endpoints to use or resell later from other infrastructure — the same pattern as the stolen-key feeds below.

## The downstream economy: one leaked key, measured

LLMjacking — stealing cloud credentials to run inference on someone else's account and bill — is not new. Sysdig's threat team coined the term in May 2024 and documented the resale business model; AWS tracks it as a named technique (Bedrock LLM Abuse); Permiso ran a Bedrock honeypot; the Cloud Security Alliance reports black-market brokers reselling stolen inference at 40–60% below retail. What I can add is a **first-hand, both-ends-of-one-key measurement from a single vantage.**

I planted one bait AWS key in a fake `.env` on 4 November, powerless by an explicit-Deny IAM policy — every call fails, but every call still logs. All the use I recorded fell on two days, 5 and 6 November. In that time it logged **317 API calls from 19 outside addresses** (plus 21 test calls of my own, which I have left out). The mix of calls *is* the economy in one list:

| AWS event | calls | what it is |
|---|---|---|
| `ListVerifiedEmailAddresses` | 99 | SES — spam recon |
| `Converse` | 56 | **Bedrock inference — LLMjacking** |
| `CreateUser` | 36 | persistence |
| `GetCallerIdentity` | 25 | key validation |
| `GetSendQuota` | 21 | SES spam-limit check |
| `InvokeModel` | 20 | **Bedrock — LLMjacking** |
| `GetSMSAttributes` | 18 | SNS (SMS spam) |
| `RunInstances` | 13 | **EC2 — compute theft** |
| `ListFoundationModels` | 5 | Bedrock — listing what is on offer |
| 18 other operations | 24 | mostly account reconnaissance (below) |

**76 Bedrock inference calls** are the LLMjacking payoff; **13 instance launches** are compute theft; most of the rest is SES/SNS spam preparation. The Deny policy meant every call failed — but the *intent* is fully recorded.

The long tail is where the casing shows: listing users, roles, buckets, access keys and security groups; `PutUserPolicy`, `AttachUserPolicy`, `CreatePolicy` and `CreateGroup` to **escalate privileges**; and one `GetCostAndUsage` call, which reads the account's spending, presumably to judge how much could be burned before anyone noticed.

**The instance launches** included repeated requests for `g6e.xlarge`, a GPU instance with an NVIDIA L40S, alongside small general-purpose types. My logs record only the instance type, not what would have run on it, so I can say compute theft and cannot say mining.

### Which models the thieves asked for

Bedrock inference calls name a target model. About ten had no readable model; of the **66 that named one, 51 (77%) asked for a Claude model.** The full list, as requested:

| Requested model | calls |
|---|---|
| Claude Haiku 4.5 | 11 |
| Claude Sonnet 4.5 | 11 |
| Claude Sonnet 4.6 | 8 |
| Claude Fable 5 / 5.1 | 7 |
| Claude Opus 4.8 | 5 |
| Claude Sonnet 5 | 3 |
| Claude Haiku 5.5, Opus 4.6, Opus 5.5 | 2 each |
| OpenAI `gpt-5.6-terra`, `gpt-6-astra` | 2 each |
| xAI `grok-4.6`, `grok-4.7` | 2 each |
| Z.ai `glm-5.3` (2), `glm-4.7-flash` (1) | 3 |
| Google `gemma-3-12b-it`, `gemma-3-4b-it` | 1 each |
| Meta `llama3-70b-instruct`, `llama3-8b-instruct` | 1 each |

A caller can put any model name in a request, whether or not the service offers it, and I have not checked each of these against what Bedrock actually sold at the time. Some look like guesses. Read the list as a shopping list, not a catalogue: they enumerate the newest, most expensive models from every major vendor and reach for Claude first. **The prize is cost-free access to premium compute.**

### Who used the key, and how fast

- **Six addresses took the key straight from the bait.** Each fetched my fake `.env` and then made its first AWS call with the key. The gap between the two: 1 second, 1 second, 2 seconds, 32 seconds, about 4 minutes, and about 31 minutes. The fast ones are plainly automated: scrape and validate in one motion.
- **Six more used the key without ever touching my sensor.** They got it second-hand. The first of them appeared about a day and a half after the first direct harvest. The likeliest explanation is that harvested keys are passed on or sold, which is what earlier research on this market describes. But what I can actually see is only that the key travelled: one operator scraping from one address and using the key from another would look the same. Five of those six addresses belong to a US mobile carrier and the sixth to a national telecom operator in Morocco, so I do not list them as indicators.
- **The cross-link.** One address that catalogued my fake LLM endpoint through SSRF, reporting back to a collector on its own address, *also* harvested and used the AWS key. The LLM-endpoint-recon crowd and the stolen-cloud-key crowd overlap, and here is one operator's machine standing in both.

A second, older bait key (a canary token, live from 31 October to 3 November) drew a different and non-overlapping set of users. Its numbers are not mixed into the figures above; an earlier version of this report blurred the two.

## The supply side has gone AI-native

The credentials that feed all this are stolen the old-fashioned way — but the shopping list is new. One harvester swept about 120 paths, hunting AI-assistant credentials alongside the classics, and validated my bait key one second after scraping it. The AI-specific part of its list is below, as a hunt list for your own web logs. Attackers now specifically hunt **AI-assistant and cloud tokens**, because those are what unlock the compute economy above. Still: stealing credentials *to use* AI, not AI doing the stealing.

**Paths requested by the AI-credential harvester** (each also tried under `/root/`):

```
/.claude/.credentials.json   /.claude/settings.json   /.claude/settings.local.json
/.claude.json   /.claude/config.json   /.claude/history.jsonl   /.claude/CLAUDE.md
/.anthropic/config.json   /.config/anthropic/config.json
/.codex/auth.json
/.gemini/oauth_creds.json   /.gemini/settings.json   /.config/gemini/config.json
/.kimi/credentials/kimi-code.json   /.deepseek/config.json
/.config/gcloud/application_default_credentials.json
/.config/gcloud/access_tokens.db   /.config/gcloud/credentials.db
/.openclaw/.env   /.config/moltbook/credentials.json
/.config/vastai/credentials.json   /.config/opencode/config.json
/.nerve/config.yaml   /.nerve/.env
```

The same sweep asked for the usual suspects: `/.aws/credentials` and its backups, `/.aws/sso/cache/`, `/.git-credentials`, `/.ssh/config`, `/.docker/config.json`, `/.azure/credentials`, and `.env` files under `/`, `/app`, `/srv` and `/opt`. Any request for one of the AI paths above on a web server is worth an alert: nothing legitimate fetches them over HTTP.

## The honest limit — what a honeypot can't see

This is the caveat that keeps the report from overclaiming, and it's the important one: **a honeypot measures who connects to it and what they try to take. It is not a vantage for whether attackers use frontier models to improve their own off-sensor tooling** — writing better exploits, slicker phishing, faster recon. That capability-uplift question — the *strongest* form of "AI is supercharging attackers" — is simply outside what this data can observe. I'd only ever see the output of AI-assisted work, never the AI in it.

So what I can claim is bounded, and I'll state it that way:

- **At my sensor**, the exploitation is still commodity, known-CVE spraying — I see no novel, AI-discovered exploitation. Absence of it *here* is not evidence of its absence *everywhere*.
- The AI-related traffic that does hit me is **credential/compute theft and capability-grading**, not autonomous attack.

## The takeaway

Visible is not the same as dangerous. The LLM and MCP probing that feeds the "AI is being hacked / AI is hacking" headlines is, measured, **an old economy pointed at a new, expensive resource**: steal credentials, steal and resell inference, grade endpoints, launch compute on someone else's bill — the same playbook as the `.env`-key and botnet economies, now aimed at model access. Whatever the targeted, sophisticated end of "AI in attacks" looks like, it isn't what floods a honeypot — and this data doesn't claim to measure it.

The threat the data actually supports is **humans stealing and reselling AI for cheap capability**, not machines gone rogue. A honeypot can measure that precisely — and can be honest about the part it can't measure, which is the part worth staying humble about.

---

### Indicators of compromise (observed on my sensor)

I list addresses that sit in hosting or operator-run networks. I deliberately **do not list** consumer and mobile-carrier addresses, which are shared by many unrelated people and are almost certainly relaying traffic for someone else: tagging them as "attacker IPs" would be mislabeling. An earlier version of this report listed one mobile-carrier address by mistake; it has been removed.

| Indicator | Role |
|---|---|
| `103.39.108.200` | LLM-endpoint SSRF cataloguer (calls back to a collector on its own address, ports 8008, 18080 and 18888) **and** direct harvester and user of the bait AWS key, 32 seconds from scrape to first call |
| `45.112.149.170` | Liveness monitor — Go client polling `/api/tags` about every 10 minutes (an ISP address, not hosting). It never used either key |
| `45.135.194.60` | Direct key-harvester — scraped the `.env` bait, used the key about 31 minutes later, enumerated Bedrock models, then tried IAM privilege escalation and a `GetCostAndUsage` spend check |
| `165.154.236.229` | AI-credential harvester — the path sweep above, then validated the bait key one second after scraping it |
| `78.153.140.148`, `.149`, `.156` | SES-spam pool (HOSTGLOBAL.PLUS, AS202306) — `CreateUser` + `ListVerifiedEmailAddresses` loops on the key, the behaviour CISA advisory AA24-016A describes for Androxgh0st. That is a match on behaviour, not on a malware sample |
| `128.90.43.12` | Direct key-harvester, about 4 minutes from scrape to first call (Bedrock / SES) |
| `103.216.220.36` | Direct key-harvester, 1 second from scrape to first call |

**Not listed (deliberately):**
- Six addresses that used the key without ever visiting the sensor. Five are US mobile-carrier addresses and the sixth belongs to a national telecom operator in Morocco.
- A pool of about 37 residential addresses on Spanish consumer ISPs (self-reported user agent `silentvs-hitworker/1`), reported to me by the canary-token service for the *older* bait key and not present in my own logs. Each validated that key exactly once, which spreads the checking across dozens of addresses and keeps every one of them under per-address rate limits.

**Behavioural signature (the useful part for your own logs):**
- `Converse`/`InvokeModel` bursts on a credential that has never called Bedrock before, mostly asking for Claude models.
- `RunInstances` for GPU instance types from a credential that has never launched instances.
- `ListVerifiedEmailAddresses` / `GetSendQuota` / `CreateUser` loops: SES spam preparation.
- A first AWS call seconds after a web request for `/.env` on a host that holds that key.

### Prior art & sources

- Sysdig Threat Research — "LLMjacking: Stolen Cloud Credentials Used in New AI Attack" (May 2024) and the September 2024 follow-up on model-enabling and Bedrock abuse.
- AWS — [Threat Technique Catalog, T1496.A007: Cloud Service Hijacking - Bedrock LLM Abuse](https://aws-samples.github.io/threat-technique-catalog-for-aws/Techniques/T1496.A007.html).
- Permiso — Bedrock LLMjacking honeypot research.
- Cloud Security Alliance — [LLMjacking: AI Model Hijacking Reaches Black Market Scale](https://labs.cloudsecurityalliance.org/research/csa-research-note-llmjacking-black-market-ai-model-hijacking/) (March 2026). The 40–60% discount figure there describes one reselling operation.
- CISA — [AA24-016A, Known Indicators of Compromise Associated with Androxgh0st Malware](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-016a).
- Censys — [MCP Servers on the Internet](https://censys.com/blog/mcp-servers-on-the-internet/) (April 2026), for the count of internet-reachable MCP services.

### Revision history

- **Revision 4 (2026-12-08).** A second check of revision 3 against the records.
  - *Corrected:* my one test inference call is separable by its source address and was already excluded, so the 66 named-model calls are all outside calls; the sixth second-hand address is classified (a national telecom operator); "never again" for the key's use now says only what I recorded, use on 5 and 6 November.
  - *Confirmed:* the three collector ports on `103.39.108.200`, from nine recorded requests on 3 November whose callback addresses all point back at the sender. The callback paths stay unpublished because they contain my sensor's address.
- **Revision 3 (2026-12-05).** Corrected the event table published an hour earlier in revision 2. I had removed my own 21 test calls from a single row; they were spread across 14 call types. The totals (317 calls, 19 addresses) were right; the per-event counts, and the inference total (76, not 77), are now right too. Also added one more direct harvester to the indicators and fixed a week boundary.
- **Revision 2 (2026-12-05).** A re-check of every figure against the sensor and CloudTrail records.
  - *Withdrawn:* the claim that LLM/MCP was the #1 traffic category by volume. It is far smaller than the credential-flood noise. Also the unsourced "~7,000 MCP servers, half unauthenticated" figure, and "mining" (only the instance types were recorded).
  - *Corrected:* the bait-key figures (317 outside calls from 19 addresses, with my own test calls removed, and the full event breakdown); six direct harvesters, not one; two separate bait keys had been blurred together; the "shared feed" is now stated as the likeliest explanation, not a fact; one mobile-carrier address removed from the indicators; a collector path I could not reproduce from the records removed.
  - *Added:* dates, the weekly trend, what the MCP traffic actually is, the full list of requested models, scrape-to-use timings, the AI-credential path hunt list, and links for the sources.
- **Revision 1 (2026-11-30).** Initial publication.
