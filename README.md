# Sideko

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

Sideko is an API tooling generation platform that turns an OpenAPI specification into a complete developer-tooling suite — SDKs in six languages (Python, TypeScript, Java, Go, C#, Rust), Model Context Protocol (MCP) servers for AI agents, on-brand documentation sites with an Automatic MCP surface, mock servers, and CLI tooling — without writing generation code. The platform's "Hybrid Codegen" pairs deterministic OpenAPI-driven generation with guided AI customization, and ships LLM coding-assistant rule files (Claude Code, Cursor, Gemini, GitHub Copilot) alongside each SDK so agents can extend the generated code without breaking regeneration. Customers include Prudential Financial and Magic Hour AI; Sideko's published Stripe SDK benchmark generated over one million lines of SDK code in under sixty seconds.

**Areas:** CLI · Documentation · Mock Servers · Platform · SDK · API Tooling · SDK Generation · MCP Generation · Artificial Intelligence · Hybrid Codegen · OpenAPI Linting

## Sideko on APIs.io

Everything profiled for Sideko is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/sideko/](https://apis.io/providers/sideko/)** — or go straight to one of the APIs or properties below.

### APIs (18)

- [Sideko CLI](https://apis.io/apis/sideko/sideko-cli/) — The Sideko CLI is a Rust binary (current release v1.6.3, Aug 2025) that provides command-line access to the Sideko platform. Commands are organized into…
- [Sideko SDK Update Action](https://apis.io/apis/sideko/sideko-sdk-update-action/) — GitHub Action that keeps Sideko-generated SDKs up to date with their parent API. Runs `sideko sdk update` in CI, opens a versioned PR with the regenerated…
- [Sideko Node.js SDK](https://apis.io/apis/sideko/sideko-node-sdk/) — The Sideko Node.js SDK provides TypeScript and JavaScript bindings for the Sideko API. Generated by Sideko's own pipeline from the Sideko OpenAPI specification.
- [Sideko Python SDK](https://apis.io/apis/sideko/sideko-python-sdk/) — The Sideko Python SDK provides Python bindings for the Sideko API. Generated by Sideko's own pipeline from the Sideko OpenAPI specification.
- [Sideko Stripe TypeScript SDK (Sample)](https://apis.io/apis/sideko/sideko-stripe-typescript/) — Sample TypeScript SDK for the Stripe REST API, Sideko-generated as the benchmark behind the "Stripe API Challenge" blog post (over 1 million lines of SDK…
- [Sideko Stripe Python SDK (Sample)](https://apis.io/apis/sideko/sideko-stripe-python/) — Sample Python SDK for the Stripe API, Sideko-generated as a companion to the TypeScript Stripe sample.
- [make-request-py (Sideko Runtime)](https://apis.io/apis/sideko/make-request-py/) — Modern Python HTTP client library with built-in authentication and response handling, used as the runtime by Sideko-generated Python SDKs.
- [make-request-js (Sideko Runtime)](https://apis.io/apis/sideko/make-request-js/) — Modern TypeScript HTTP client for browser and Node.js environments, used as the runtime by Sideko-generated TypeScript SDKs.
- [Sideko SDK Reference](https://apis.io/apis/sideko/sdk-reference/) — Boilerplate code used by Sideko to generate SDKs, including example SDKs that demonstrate the generated surface across supported languages.
- [Sideko Homebrew Tap](https://apis.io/apis/sideko/homebrew-tap/) — Homebrew tap that publishes the `sideko` CLI binary (`brew install sideko-inc/tap/sideko`).
- [Sideko API Projects API](https://apis.io/apis/sideko/sideko-api-projects-api/) — Manage API projects within the Sideko platform. Projects organize OpenAPI specifications and the tooling generated from them.
- [Sideko API Versions API](https://apis.io/apis/sideko/sideko-api-versions-api/) — Manage versioned OpenAPI specifications inside an API project. Each version is the source of truth that drives SDK, MCP, mock-server, and documentation…
- [Sideko Authentication API](https://apis.io/apis/sideko/sideko-authentication-api/) — Manage API keys and authentication for the Sideko platform.
- [Sideko Documentation API](https://apis.io/apis/sideko/sideko-documentation-api/) — Publish and manage API documentation sites generated from OpenAPI specifications, including on-brand themes, custom domains, and AI-ready MCP documentation…
- [Sideko Linting API](https://apis.io/apis/sideko/sideko-linting-api/) — Lint OpenAPI specifications against Sideko's generation-readiness rules and surface errors before SDK, MCP, or mock generation.
- [Sideko MCP Generation API](https://apis.io/apis/sideko/sideko-mcp-generation-api/) — Generate and manage Model Context Protocol (MCP) servers from an OpenAPI specification so AI agents can call the API through structured MCP tools.
- [Sideko Mock Servers API](https://apis.io/apis/sideko/sideko-mock-servers-api/) — Deploy and manage mock server instances that simulate API behavior based on OpenAPI specs.
- [Sideko SDK Generation API](https://apis.io/apis/sideko/sideko-sdk-generation-api/) — Trigger and manage SDK generation jobs for the six supported languages Python, TypeScript, Java, Go, C#, and Rust, with optional GitHub Actions and LLM…

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Sideko Agentic Access](https://apis.io/agentic-access/sideko/sideko-agentic-access/)

#### JSON Schema (3)

The data models the API reads and writes.

- [ApiProject](https://apis.io/schemas/sideko/sideko-api-project/)
- [SidekoMcpGeneration](https://apis.io/schemas/sideko/sideko-mcp-generation/)
- [SdkGeneration](https://apis.io/schemas/sideko/sideko-sdk-generation/)

#### JSON Structure (1)

Data models expressed in JSON Structure.

- [Sideko Api Project Structure](https://apis.io/json-structure/sideko/sideko-api-project-structure/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Sideko Context](https://apis.io/jsonld/sideko/sideko-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [Sideko Platform Vocabulary](https://apis.io/vocabularies/sideko/sideko-vocabulary/)

#### Examples (4)

Example requests and responses.

- [Sideko Deploy Mock Server Example](https://apis.io/examples/sideko/sideko-deploy-mock-server-example/)
- [Sideko List Api Projects Example](https://apis.io/examples/sideko/sideko-list-api-projects-example/)
- [Sideko Trigger Mcp Generation Example](https://apis.io/examples/sideko/sideko-trigger-mcp-generation-example/)
- [Sideko Trigger Sdk Generation Example](https://apis.io/examples/sideko/sideko-trigger-sdk-generation-example/)

#### Collections (17)

Postman and Open Collection request collections.

- [Sideko API](https://apis.io/collections/sideko/open-sideko/)
- [Sideko API Projects API](https://apis.io/collections/sideko/open-sideko-api-projects-api/)
- [Sideko API Projects API Versions API](https://apis.io/collections/sideko/open-sideko-api-versions-api/)
- [Sideko API Projects Authentication API](https://apis.io/collections/sideko/open-sideko-authentication-api/)
- [Sideko API Projects Documentation API](https://apis.io/collections/sideko/open-sideko-documentation-api/)
- [Sideko API Projects Linting API](https://apis.io/collections/sideko/open-sideko-linting-api/)
- [Sideko API Projects MCP Generation API](https://apis.io/collections/sideko/open-sideko-mcp-generation-api/)
- [Sideko API Projects Mock Servers API](https://apis.io/collections/sideko/open-sideko-mock-servers-api/)
- [Sideko API Projects SDK Generation API](https://apis.io/collections/sideko/open-sideko-sdk-generation-api/)
- [Sideko API Projects API](https://apis.io/collections/sideko/postman-sideko-api-projects-api/)
- [Sideko API Projects API Versions API](https://apis.io/collections/sideko/postman-sideko-api-versions-api/)
- [Sideko API Projects Authentication API](https://apis.io/collections/sideko/postman-sideko-authentication-api/)
- [Sideko API Projects Documentation API](https://apis.io/collections/sideko/postman-sideko-documentation-api/)
- [Sideko API Projects Linting API](https://apis.io/collections/sideko/postman-sideko-linting-api/)
- [Sideko API Projects MCP Generation API](https://apis.io/collections/sideko/postman-sideko-mcp-generation-api/)
- [Sideko API Projects Mock Servers API](https://apis.io/collections/sideko/postman-sideko-mock-servers-api/)
- [Sideko API Projects SDK Generation API](https://apis.io/collections/sideko/postman-sideko-sdk-generation-api/)

#### Overlays (8)

OpenAPI overlays, including conversational phrasing for each operation.

- [Sideko Api Projects Api Phrasing Overlay](https://apis.io/overlays/sideko/sideko-api-projects-api-phrasing-overlay/)
- [Sideko Api Versions Api Phrasing Overlay](https://apis.io/overlays/sideko/sideko-api-versions-api-phrasing-overlay/)
- [Sideko Authentication Api Phrasing Overlay](https://apis.io/overlays/sideko/sideko-authentication-api-phrasing-overlay/)
- [Sideko Documentation Api Phrasing Overlay](https://apis.io/overlays/sideko/sideko-documentation-api-phrasing-overlay/)
- [Sideko Linting Api Phrasing Overlay](https://apis.io/overlays/sideko/sideko-linting-api-phrasing-overlay/)
- [Sideko Mcp Generation Api Phrasing Overlay](https://apis.io/overlays/sideko/sideko-mcp-generation-api-phrasing-overlay/)
- [Sideko Mock Servers Api Phrasing Overlay](https://apis.io/overlays/sideko/sideko-mock-servers-api-phrasing-overlay/)
- [Sideko Sdk Generation Api Phrasing Overlay](https://apis.io/overlays/sideko/sideko-sdk-generation-api-phrasing-overlay/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [Sideko — jsonschema rules](https://apis.io/rules/sideko/sideko-jsonschema-spectral-rules/)
- [Sideko API Rules](https://apis.io/rules/sideko/sideko-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Sideko Authentication](https://apis.io/security/sideko/sideko-authentication/)
- [Sideko Domain Security](https://apis.io/security/sideko/sideko-domain-security/)

#### Plans and pricing (2)

Published plans, tiers and prices.

- [Sideko Plans Pricing](https://apis.io/plans/sideko/sideko-plans-pricing/)
- [Sideko Price Estimates](https://apis.io/plans/sideko/sideko-price-estimates/)

#### Rate limits (1)

Published request limits.

- [Sideko Rate Limits](https://apis.io/rate-limits/sideko/sideko-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Sideko Finops](https://apis.io/finops/sideko/sideko-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.sideko.dev/)
- [Documentation](https://docs.sideko.dev/)
- [Pricing](https://sideko.dev/pricing)
- [Blog](https://sideko.dev/resources)
- [Terms of service](https://sideko.dev/legal/terms-of-service)
- [Privacy policy](https://sideko.dev/legal/privacy-policy)

## API Evangelist rating

**Kin Score 46.1** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 64.3 |
| Contract quality | 80.1 |
| Contract governance | 27.3 |
| Operational transparency | 9.5 |
| Developer ergonomics | 32.1 |
| Access clarity | 51.1 |

**Agent readiness 19.8** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | documented (partial credit) |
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

**Regulatory alignment 10.0** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/sideko/](https://apis.io/providers/sideko/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Sideko: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/sideko/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
