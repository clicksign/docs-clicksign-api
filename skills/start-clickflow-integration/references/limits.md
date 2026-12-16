# Limits of the documentation

Say these out loud when they matter; never fill them with a guess.

## Gaps

- **Idempotency of `POST /execute`.** The documentation does not describe an idempotency key. Guard the dispatch on your side.
- **Webhook retry and order.** Documented as no retry and no guaranteed order; the number of attempts and delays are not applicable.
- **Provider order and availability of each `verify` authentication.** The Orchestrator page lists the values; billing and availability per account are not documented. Ask the developer and point to Clicksign's team for anything about price or enablement.
- **Response shape of `GET /flows`.** The portal shows only the empty list (`[]`). Observed in the sandbox: a list of flow objects with `flow_id`, `name` and `status`. If the code depends on it (for example to make the setup idempotent), say it is observed, not documented, and check the reference page.
- **Size limit of a document sent in the dispatch.** Only the 16 MiB body limit is documented.
- **Creating the resources a step points to.** The form is covered in [form.md](form.md) (schema and setup the developer runs). Document, acceptance and consent templates are documented on their own pages, not here; see [sources.md](sources.md).
- **The form's own `callback_url` inside a flow.** Not stated by the pages read; see [form.md](form.md). Leave it out and confirm in the sandbox run.
- **Anything neither the live pages nor these files state**: say what needs checking, name the page in [sources.md](sources.md), and ask.

## Out of scope

- The Envelope API 3.0 integration itself (envelopes, documents, signers, requirements, notifications and its HMAC webhook).
- The legacy API 1.9: this skill does not read, change or mention it beyond sending the developer to the migration skill.
- The Clicksign MCP server (it has no ClickFlow tools yet).
- Creating the form on the developer's account (the skill writes the schema and the setup; the developer runs it), and creating document, acceptance and consent templates.
- Promoting a sandbox integration to production.
- Building a visual flow editor: ClickFlow is configured by API.
