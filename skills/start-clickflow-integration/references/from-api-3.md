# Coming from the API 3.0

Source: https://developers.clicksign.com/docs/api-3-ou-clickflow.md. Apply this file when discovery finds a Clicksign API 3.0 integration. Do not rewrite or remove it: both coexist.

## What carries over

| From the API 3.0 integration | In ClickFlow |
|---|---|
| The access token | The same token authenticates the Orchestrator and the Executor. Header `Authorization`, UUID, no `Bearer` |
| Document templates | A template created on the API 3.0 is what a `signature` step points to with `template_key` |
| The way of describing the signature | `signature` is a pass-through of the signature API: `documents[]`, `settings` and `signers[]` use the API's own concepts (deadline, locale, reminder, `auths`, `roles`, signing order, observers) |
| Project style | HTTP client, configuration, test framework, error handling: reuse them for the ClickFlow client |

## What changes

| Topic | API 3.0 | ClickFlow |
|---|---|---|
| Hosts | Envelope API host | Two hosts: Orchestrator and Executor, each with sandbox and production |
| Integration shape | One call per envelope stage | Declare the flow once, publish once, then one `POST /execute` per person |
| What you store | The envelope id | The execution id. The `envelope_id` and the document and signer keys arrive in the `context.signature` of the signature step, in the steps query and in the webhook |
| Webhooks | Envelope and document events, HMAC validation | One `callback_url` per execution, four events, **no HMAC, no retry**. Rewrite the handler; do not reuse the HMAC one |
| Finishing | You follow the envelope and document status | Status per execution and per step. **Only a completed signature advances the journey.** Expiry, a refusal that ends the step and canceling the open envelope end the execution as `canceled` |
| Canceling | Cancel each document | Canceling the execution cancels the open envelope |
| Who delivers the signing link | API notification and widget | The channel chosen at dispatch |
| Contracting | By plan | Sandbox free to test; production only for accounts that contracted ClickFlow |

## What the flow does not offer

Positioned initials, positioned signature, in-person signature (`presential`), adjusting the envelope per execution after it exists. A journey that depends on these keeps those sends on the API 3.0. Say this in the discovery summary when the existing code uses any of them.

## Open point: the envelope webhook for flow-created envelopes

The documentation says the envelope created by the `signature` step is an ordinary envelope, but does not say whether the account's API 3.0 envelope webhook also fires for it. Do not assume it: tell the developer to check in the sandbox, and until then rely on the ClickFlow webhook and the `GET`. See [limits.md](limits.md).
