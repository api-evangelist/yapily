# Yapily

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

Yapily provides a unified Open Banking API connecting to over 2,000 banks across the United Kingdom and Europe. The platform supports Account Information (AISP) and Payment Initiation (PISP) services, including variable recurring payments, transaction enrichment, and hosted consent pages. It is FCA‑authorised in the UK and regulated by the Bank of Lithuania for EU coverage, enabling enterprises to integrate banking data and payments without holding their own PSD2 licences. countries. The platform provides AISP (Account Information) and PISP (Payment Initiation) capabilities, Variable Recurring Payments (VRP), transaction enrichment (Data Plus), Account Validation, and Hosted Payment/Consent Pages. Yapily Connect Ltd is FCA-authorised in the UK and Yapily Connect UAB is authorised by the Bank of Lithuania for EU coverage, allowing customers to launch without holding their own PSD2 permissions.

**Areas:** Open Banking · AISP · PISP · Payments · Account Information · Variable Recurring Payments · Financial Services · PSD2 · FCA · Berlin Group · United Kingdom · Europe

## Yapily on APIs.io

Everything profiled for Yapily is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/yapily/](https://apis.io/providers/yapily/)** — or go straight to one of the APIs or properties below.

### APIs (17)

- [Yapily Institutions API](https://apis.io/apis/yapily/yapily-institutions-api/) — Discover and inspect the 2,000+ supported UK and European banks (ASPSPs), including supported features, payment methods, countries, BIC/BBAN identifiers,…
- [Yapily Consents and Authorisations API](https://apis.io/apis/yapily/yapily-consents-api/) — Create, retrieve, revoke, and re-authorise PSD2 consents for AIS and PIS interactions across UK Open Banking and Berlin Group ASPSPs. Supports redirect,…
- [Yapily Payments API (PIS)](https://apis.io/apis/yapily/yapily-payments-api/) — Payment Initiation Service Provider (PISP) endpoints for initiating single, scheduled, periodic, bulk, and international payments directly from a customer's…
- [Yapily Data Plus API](https://apis.io/apis/yapily/yapily-data-plus-api/) — Transaction enrichment endpoints providing merchant detection, MCC categorisation, and spending insights across consumer and business accounts.
- [Yapily Application Beneficiaries API](https://apis.io/apis/yapily/yapily-application-beneficiaries-api/) — Application Beneficiaries Endpoints
- [Yapily Application Management API](https://apis.io/apis/yapily/yapily-application-management-api/) — Application Management endpoints help with creating and managing client sub-applications.
- [Yapily Authorisations API](https://apis.io/apis/yapily/yapily-authorisations-api/) — Before calling [Financial Data](#yapily-api-financial-data) or [Payments](#yapily-api-payments) endpoints, a consent from an end-user must be obtained.…
- [Yapily Constraints API](https://apis.io/apis/yapily/yapily-constraints-api/) — The constraints endpoints can be used to retrieve institution specific data requirements and rules that will apply when performing other operations.
- [Yapily Financial Data API](https://apis.io/apis/yapily/yapily-financial-data-api/) — In order to access a user's Financial Data, you are required to request an [Authorisation](#tag/Authorisations) from the user to share the account…
- [Yapily Hosted Consent Pages API](https://apis.io/apis/yapily/yapily-hosted-consent-pages-api/) — Hosted Consent Pages endpoints for data products
- [Yapily Hosted Payment Pages API](https://apis.io/apis/yapily/yapily-hosted-payment-pages-api/) — Hosted Payment Pages endpoints for payments products
- [Yapily Notifications API](https://apis.io/apis/yapily/yapily-notifications-api/) — The Notifications endpoints provide an interactive way for user to receive notifications according to different event-types. This feature is currently in…
- [Yapily User Beneficiaries API](https://apis.io/apis/yapily/yapily-user-beneficiaries-api/) — User Beneficiaries Endpoints
- [Yapily Users API](https://apis.io/apis/yapily/yapily-users-api/) — The Users endpoints are used to manage each user (otherwise known as the PSU) in Yapily. Each user belongs to an Application and as a consequence, so do…
- [Yapily Variable Recurring Payments API](https://apis.io/apis/yapily/yapily-variable-recurring-payments-api/) — Variable Recurring Payments enables transfer of money between accounts held by the same person or transfer of money for business payments. In order to make…
- [Yapily Webhooks API](https://apis.io/apis/yapily/yapily-webhooks-api/) — Webhook endpoints
- [Yapily Hosted VRP Pages API](https://apis.io/apis/yapily/yapily-hosted-vrp-pages-api/) — Hosted Variable Recurring Payment Pages endpoints for payments products

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Yapily Webhooks](https://apis.io/asyncapis/yapily/yapily-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Yapily Agentic Access](https://apis.io/agentic-access/yapily/yapily-agentic-access/)

#### JSON Schema (14)

The data models the API reads and writes.

- [Yapily Account](https://apis.io/schemas/yapily/yapily-account/)
- [Yapily AccountBalance](https://apis.io/schemas/yapily/yapily-account-balance/)
- [ApiResponseOfCreateTransactionsCategorisationRequest](https://apis.io/schemas/yapily/yapily-api-response-of-create-transactions-categorisation-request/)
- [ApiResponseOfGetCategorisedTransactionsRequest](https://apis.io/schemas/yapily/yapily-api-response-of-get-categorised-transactions-request/)
- [Yapily Consent](https://apis.io/schemas/yapily/yapily-consent/)
- [GetCategoriesResponse](https://apis.io/schemas/yapily/yapily-get-categories-response/)
- [HostedVrpCommercialRiskDetails](https://apis.io/schemas/yapily/yapily-hosted-vrp-commercial-risk-details/)
- [HostedVrpControlParameters](https://apis.io/schemas/yapily/yapily-hosted-vrp-control-parameters/)
- [HostedVrpInitiationDetails](https://apis.io/schemas/yapily/yapily-hosted-vrp-initiation-details/)
- [Yapily Institution](https://apis.io/schemas/yapily/yapily-institution/)
- [Payee Details](https://apis.io/schemas/yapily/yapily-payee/)
- [Payer Details](https://apis.io/schemas/yapily/yapily-payer/)
- [Yapily PaymentResponse](https://apis.io/schemas/yapily/yapily-payment-response/)
- [Yapily Transaction](https://apis.io/schemas/yapily/yapily-transaction/)

#### JSON Structure (2)

Data models expressed in JSON Structure.

- [Yapily Account Structure](https://apis.io/json-structure/yapily/yapily-account-structure/)
- [Yapily Payment Structure](https://apis.io/json-structure/yapily/yapily-payment-structure/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Yapily Context](https://apis.io/jsonld/yapily/yapily-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [Yapily Open Banking Vocabulary](https://apis.io/vocabularies/yapily/yapily-vocabulary/)

#### Examples (3)

Example requests and responses.

- [Yapily Create Payment Example](https://apis.io/examples/yapily/yapily-create-payment-example/)
- [Yapily Get Account Transactions Example](https://apis.io/examples/yapily/yapily-get-account-transactions-example/)
- [Yapily Get Institutions Example](https://apis.io/examples/yapily/yapily-get-institutions-example/)

#### Collections (21)

Postman and Open Collection request collections.

- [Yapily Beneficiaries Application Beneficiaries API](https://apis.io/collections/yapily/open-yapily-application-beneficiaries-api/)
- [Yapily Beneficiaries Application Beneficiaries Application Management API](https://apis.io/collections/yapily/open-yapily-application-management-api/)
- [Yapily Beneficiaries Application Beneficiaries Authorisations API](https://apis.io/collections/yapily/open-yapily-authorisations-api/)
- [Yapily Beneficiaries API](https://apis.io/collections/yapily/open-yapily-beneficiaries-api/)
- [Yapily Beneficiaries Application Beneficiaries Consents API](https://apis.io/collections/yapily/open-yapily-consents-api/)
- [Yapily Beneficiaries Application Beneficiaries Constraints API](https://apis.io/collections/yapily/open-yapily-constraints-api/)
- [Yapily Data Access API (AIS)](https://apis.io/collections/yapily/open-yapily-data-api/)
- [Yapily Beneficiaries Application Beneficiaries Data Plus API](https://apis.io/collections/yapily/open-yapily-data-plus-api/)
- [Yapily Beneficiaries Application Beneficiaries Financial Data API](https://apis.io/collections/yapily/open-yapily-financial-data-api/)
- [Yapily Beneficiaries Application Beneficiaries Hosted Consent Pages API](https://apis.io/collections/yapily/open-yapily-hosted-consent-pages-api/)
- [Yapily Hosted Pages API](https://apis.io/collections/yapily/open-yapily-hosted-pages-api/)
- [Yapily Beneficiaries Application Beneficiaries Hosted Payment Pages API](https://apis.io/collections/yapily/open-yapily-hosted-payment-pages-api/)
- [Yapily Beneficiaries Application Beneficiaries Institutions API](https://apis.io/collections/yapily/open-yapily-institutions-api/)
- [Yapily Beneficiaries Application Beneficiaries Notifications API](https://apis.io/collections/yapily/open-yapily-notifications-api/)
- [Yapily Beneficiaries Application Beneficiaries Payments API](https://apis.io/collections/yapily/open-yapily-payments-api/)
- [Yapily Platform API](https://apis.io/collections/yapily/open-yapily-platform-api/)
- [Yapily Beneficiaries Application Beneficiaries User Beneficiaries API](https://apis.io/collections/yapily/open-yapily-user-beneficiaries-api/)
- [Yapily Beneficiaries Application Beneficiaries Users API](https://apis.io/collections/yapily/open-yapily-users-api/)
- [Yapily Beneficiaries Application Beneficiaries Variable Recurring Payments API](https://apis.io/collections/yapily/open-yapily-variable-recurring-payments-api/)
- [Yapily Variable Recurring Payments API](https://apis.io/collections/yapily/open-yapily-vrp-api/)
- [Yapily Beneficiaries Application Beneficiaries Webhooks API](https://apis.io/collections/yapily/open-yapily-webhooks-api/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [Yapily — jsonschema rules](https://apis.io/rules/yapily/yapily-jsonschema-spectral-rules/)
- [Yapily API Rules](https://apis.io/rules/yapily/yapily-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Yapily Authentication](https://apis.io/security/yapily/yapily-authentication/)
- [Yapily Domain Security](https://apis.io/security/yapily/yapily-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Yapily Plans Pricing](https://apis.io/plans/yapily/yapily-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Yapily Rate Limits](https://apis.io/rate-limits/yapily/yapily-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Yapily Finops](https://apis.io/finops/yapily/yapily-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.yapily.com/)
- [Documentation](https://docs.yapily.com/)
- [Getting started](https://docs.yapily.com/getting-started/overview)
- [API reference](https://docs.yapily.com/api-reference/introduction)
- [Pricing](https://www.yapily.com/pricing)
- [Changelog](https://docs.yapily.com/resources/changelog)
- [Blog](https://www.yapily.com/blog)
- [Privacy policy](https://www.yapily.com/legal/privacy-policy)
- [GitHub](https://github.com/yapily)
- [Status](https://status.yapily.com/)

## API Evangelist rating

**Kin Score 40.8** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 71.4 |
| Contract quality | 74.6 |
| Contract governance | 27.3 |
| Operational transparency | 11.9 |
| Developer ergonomics | 52.4 |
| Access clarity | 8.5 |

**Agent readiness 36.7** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | verified |
| Error Semantics | verified |
| OpenAPI Examples | verified |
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
| Pagination Ratio | partial |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |

**Regulatory alignment 11.8** — Banking & Open Finance

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/yapily/](https://apis.io/providers/yapily/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Yapily: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/yapily/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
