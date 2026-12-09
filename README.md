# Hamming AI

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Hamming AI is a testing, evaluation, and observability platform for voice and LLM AI agents. Its REST API runs experiments and voice/call test runs against your agents, manages datasets, registers custom scorers and evaluations, and ingests traces, logs, and production call logs for monitoring. A prompt optimizer and registry round out the platform.

**Areas:** Artificial Intelligence · Voice Agents · LLM · Testing · Evaluation · Observability

## Hamming AI on APIs.io

Everything profiled for Hamming AI is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/hamming-ai/](https://apis.io/providers/hamming-ai/)** — or go straight to one of the APIs or properties below.

### APIs (6)

- [Hamming AI Datasets API](https://apis.io/apis/hamming-ai/hamming-ai-datasets-api/) — Manage datasets of test cases and scenarios.
- [Hamming AI Experiments API](https://apis.io/apis/hamming-ai/hamming-ai-experiments-api/) — Create and run experiments and experiment items.
- [Hamming AI Monitoring API](https://apis.io/apis/hamming-ai/hamming-ai-monitoring-api/) — Ingest traces, logs, and production call logs.
- [Hamming AI Prompts API](https://apis.io/apis/hamming-ai/hamming-ai-prompts-api/) — List and fetch versioned prompts from the registry.
- [Hamming AI Scoring API](https://apis.io/apis/hamming-ai/hamming-ai-scoring-api/) — Register custom scoring functions.
- [Hamming AI Voice Testing API](https://apis.io/apis/hamming-ai/hamming-ai-voice-testing-api/) — Run voice agents against datasets and retrieve experiment calls.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Hamming AI Agentic Access](https://apis.io/agentic-access/hamming-ai/hamming-ai-agentic-access/)

#### JSON Schema (19)

The data models the API reads and writes.

- [CallLogRequest](https://apis.io/schemas/hamming-ai/hamming-ai-call-log-request/)
- [CreateDatasetRequest](https://apis.io/schemas/hamming-ai/hamming-ai-create-dataset-request/)
- [CreateExperimentRequest](https://apis.io/schemas/hamming-ai/hamming-ai-create-experiment-request/)
- [CreateLivekitRoomsRequest](https://apis.io/schemas/hamming-ai/hamming-ai-create-livekit-rooms-request/)
- [CreateLivekitRoomsResponse](https://apis.io/schemas/hamming-ai/hamming-ai-create-livekit-rooms-response/)
- [Dataset](https://apis.io/schemas/hamming-ai/hamming-ai-dataset/)
- [DatasetWithItems](https://apis.io/schemas/hamming-ai/hamming-ai-dataset-with-items/)
- [EndExperimentItemRequest](https://apis.io/schemas/hamming-ai/hamming-ai-end-experiment-item-request/)
- [Experiment](https://apis.io/schemas/hamming-ai/hamming-ai-experiment/)
- [ExperimentItem](https://apis.io/schemas/hamming-ai/hamming-ai-experiment-item/)
- [IngestLogsRequest](https://apis.io/schemas/hamming-ai/hamming-ai-ingest-logs-request/)
- [IngestTracesRequest](https://apis.io/schemas/hamming-ai/hamming-ai-ingest-traces-request/)
- [Prompt](https://apis.io/schemas/hamming-ai/hamming-ai-prompt/)
- [RegisterScoringFunctionsRequest](https://apis.io/schemas/hamming-ai/hamming-ai-register-scoring-functions-request/)
- [RunVoiceAgentRequest](https://apis.io/schemas/hamming-ai/hamming-ai-run-voice-agent-request/)
- [RunVoiceAgentResponse](https://apis.io/schemas/hamming-ai/hamming-ai-run-voice-agent-response/)
- [StartExperimentItemRequest](https://apis.io/schemas/hamming-ai/hamming-ai-start-experiment-item-request/)
- [UpdateExperimentRequest](https://apis.io/schemas/hamming-ai/hamming-ai-update-experiment-request/)
- [VoiceCall](https://apis.io/schemas/hamming-ai/hamming-ai-voice-call/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Hamming Ai Context](https://apis.io/jsonld/hamming-ai/hamming-ai-context/)

#### Collections (7)

Postman and Open Collection request collections.

- [Hamming AI REST API](https://apis.io/collections/hamming-ai/open-hamming-ai/)
- [Hamming AI REST Datasets API](https://apis.io/collections/hamming-ai/open-hamming-ai-datasets-api/)
- [Hamming AI REST Datasets Experiments API](https://apis.io/collections/hamming-ai/open-hamming-ai-experiments-api/)
- [Hamming AI REST Datasets Monitoring API](https://apis.io/collections/hamming-ai/open-hamming-ai-monitoring-api/)
- [Hamming AI REST Datasets Prompts API](https://apis.io/collections/hamming-ai/open-hamming-ai-prompts-api/)
- [Hamming AI REST Datasets Scoring API](https://apis.io/collections/hamming-ai/open-hamming-ai-scoring-api/)
- [Hamming AI REST Datasets Voice Testing API](https://apis.io/collections/hamming-ai/open-hamming-ai-voice-testing-api/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Hamming AI API Rules](https://apis.io/rules/hamming-ai/hamming-ai-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Hamming AI Authentication](https://apis.io/security/hamming-ai/hamming-ai-authentication/)
- [Hamming AI Domain Security](https://apis.io/security/hamming-ai/hamming-ai-domain-security/)
- [Hamming AI Vulnerability Disclosure](https://apis.io/security/hamming-ai/hamming-ai-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Hamming AI Plans Pricing](https://apis.io/plans/hamming-ai/hamming-ai-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Hamming AI Rate Limits](https://apis.io/rate-limits/hamming-ai/hamming-ai-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Hamming AI Finops](https://apis.io/finops/hamming-ai/hamming-ai-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://hamming.ai/)
- [Documentation](https://docs.hamming.ai)
- [Blog](https://hamming.ai/blog)
- [Terms of service](https://hamming.ai/terms)
- [Privacy policy](https://hamming.ai/privacy)
- [GitHub](https://github.com/HammingHQ)
- [Status](https://status.hamming.ai/)

## API Evangelist rating

**Kin Score 25.1** — emerging · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 66.1 |
| Contract quality | 55.7 |
| Contract governance | 13.6 |
| Operational transparency | 11.9 |
| Developer ergonomics | 15.5 |
| Access clarity | 4.3 |

**Agent readiness 23.9** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 5.5** — AI & Biometrics

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/hamming-ai/](https://apis.io/providers/hamming-ai/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Hamming AI: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/hamming-ai/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
