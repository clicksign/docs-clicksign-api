# Decisions: is ClickFlow the right choice, and what to decide versus what to ask

## Is ClickFlow the right choice

The Envelope API 3.0 and ClickFlow are not equivalent. Source: https://developers.clicksign.com/docs/api-3-ou-clickflow.md

| If the journey... | Path |
|---|---|
| Sends documents for signature and follows the result | Envelope API 3.0 |
| Uses positioned initials or positioned signature, in-person signature, or adjusts the envelope after each send | Envelope API 3.0 (not available in the flow's signature step) |
| Collects data, authenticates the person, assesses risk or records an acceptance **before** signing | ClickFlow |
| Must guide the person on WhatsApp or in the browser from start to finish | ClickFlow |
| Is undecided | Start on the API 3.0; take to ClickFlow only the journeys with more than one stage |

Say it in one short paragraph and recommend; ask once ("go on with ClickFlow, or stay on the API 3.0?") only when the journey does not fit. When it fits, go on without asking.

Two facts to state when they matter:

- **Production needs the contract.** The sandbox is open for tests. Production works only for accounts that contracted ClickFlow, independently of the API 3.0.
- **They coexist.** Choosing ClickFlow does not stop the developer from using the API 3.0 for other sends. A document template used by a flow is created on the API 3.0.

## The decision rule

Decide silently when all three hold: the documentation defines a pattern or a recommended practice; the choice is reversible; it does not change who signs, with what proof, or what a real person receives. Ask when any of them fails. Never ask something the code already answers.

## Decide silently

| Setting | Decision | Source |
|---|---|---|
| Where the flow lives | A JSON file in the repository, created once with `POST /flows` and published once | `flow-primeiros-passos` |
| Create and publish | Once, by a setup script, not on every dispatch. A published flow serves many dispatches | `flow-primeiros-passos` |
| One execution per person | Each customer, contract or case is a `POST /execute` on the same `flow_id`. What changes per person goes in the dispatch (`contact`, `context`, channel, file) | `flow-primeiros-passos` |
| Authentication header | `Authorization` with the access token UUID, no `Bearer` | `flow-primeiros-passos` |
| Hosts | Sandbox by default; refuse production in generated code | `flow-primeiros-passos` |
| Telephone format | With country code, like `5511999999999` | `flow-executor` |
| `context` limits | Object, not array, up to 150 KiB; body up to 16 MiB | `flow-executor` |
| Result tracking | `callback_url` on each dispatch, plus a `GET` of the execution and of its steps as the safety net (the steps carry the form answers, files and signature keys), because a lost notice is not resent | `flow-webhooks` |
| Webhook endpoint | HTTPS, public, answers within 10 seconds, deduplicates by `event_id`, treats the body as sensitive, protects the endpoint with a URL only the system knows or an origin allowlist (the webhook has no signature) | `flow-webhooks` |
| Status comparison | Case-insensitive (execution in lowercase, step in uppercase) | `flow-primeiros-passos` |
| Signature `settings` | Send `name`, `deadline_at`, `locale`, `remind_interval`, `auto_close`, `block_after_refusal` explicitly instead of relying on defaults | `flow-orquestrador` |
| Changing a published flow | Unpublish, edit, publish again; a running execution keeps the definition it started with | `flow-primeiros-passos` |

## Ask (one short batch, with a suggested default)

| Question | Why it is open | Suggested default |
|---|---|---|
| Stages and order of the journey | Changes what the person goes through | The closest example in [examples.md](examples.md) |
| `channel` per dispatch | Changes what a real person receives | `web` when the person has no WhatsApp relationship with the business; `whatsapp` when the business already talks to them there |
| Who signs, with which authentication, extra signers | Changes who signs and with what proof | Only the contact, authenticated by the default for their channel |
| Keys of the resources the steps point to | The code cannot know them | Placeholders in config, listed in the report |
| Rejection, refusal and expiry rules | Business rule | Treat `failed` and `canceled` as terminal and surface them to the business |
| Identity check (`verify`) and its provider order | Billed per check and decides who passes | Ask; never default |
| Anything that touches an existing database column or changes current behavior | Risk to existing code | Ask |
| Anything the documentation does not cover | See [limits.md](limits.md) | Say what needs checking |
