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

## The envelope webhook also fires for flow-created envelopes

The envelope that a `signature` step creates is an ordinary envelope, and the account's API 3.0 envelope webhook **also fires for it** (confirmed by the Clicksign product team). When the developer already has an envelope webhook handler (with HMAC), it will start receiving events for envelopes that belong to a flow execution. Tell the developer, in the discovery summary, and design for it:

- **Keep the flow's `envelope_id` out of the field the existing envelope handler reads.** If the project already stores the envelope id in a column that the API 3.0 handler uses to mark a contract as signed, do not write the flow's `envelope_id` there: the handler would mark the contract signed and you would have two sources of truth. Store the execution id for flow-driven records and leave the envelope id empty, or keep the flow's `envelope_id` in a separate field.
- Do not process the same signature twice. If the business reacts both to the envelope event and to the ClickFlow event (`step.finished` of the signature step, or `execution.finished`), pick one source of truth per business action and ignore the other.
- To recognize an envelope that belongs to a flow, correlate by `envelope_id`: it is in `context.signature` of the signature step (steps query and ClickFlow webhook). An envelope event whose id is not known to the business as a standalone send may belong to an execution.
- The suggested default is to let the ClickFlow events drive the journey (they carry the step and the execution), and keep the envelope events for sends made directly on the API 3.0.
