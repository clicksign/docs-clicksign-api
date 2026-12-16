# Discovery: read the codebase before asking

Read-only scan. Never open `.env` or a secrets file; read only variable names from `.env.example` or the configuration schema.

## What to look for

| Look for | Why it matters |
|---|---|
| Language, framework, package manager | The generated code follows them |
| HTTP client already in use | Reuse it for the ClickFlow client |
| Configuration and secret-naming convention | Where `CLICKFLOW_*` variables go |
| Calls to the legacy API 1.9 (the `migrate-api-v1-to-v3` skill describes how to recognize them) | Stop: this skill does not touch legacy code. Say it in one sentence and give the sequence: `migrate-api-v1-to-v3` first (takes the code to the API 3.0), then this skill if the journey needs more than signing |
| An existing Clicksign API 3.0 client (envelopes, documents, signers, requirements, a webhook handler with HMAC) | Branch "comes from the API 3.0": follow [from-api-3.md](from-api-3.md) |
| Entity for the person who goes through the journey (customer, candidate, tenant) and for the business process (order, contract, hiring) | Becomes the `contact` and the `context` of each dispatch |
| Where the business starts the journey | Where the dispatch function is called |
| Where the business needs the result (completed, failed, canceled) | Where the webhook handler or the polling writes |
| Routes and endpoint style; background jobs or queues | Where the webhook endpoint goes; whether to dispatch in a job |
| Persistence | Where to store the execution id (and the flow id) |
| Test framework | The offline tests use it |
| Existing form, template or acceptance resources the journey would point to (keys in code or config) | The `version_key`, `template_key` and `template_id` the steps need |

## Fallback: no repository

If there is no repository, or the developer only pasted functions, ask only the language and the framework and deliver a self-contained module: the flow JSON, a ClickFlow client, the dispatch function, a webhook handler and its tests, with no assumptions about the rest of the project.

## End with a summary

Close the scan with a short "here is what I understood" for the developer to correct: stack, whether an API 3.0 integration exists, the entities, the trigger, where the result is needed.
