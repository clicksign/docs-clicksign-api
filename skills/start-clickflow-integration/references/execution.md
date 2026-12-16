# Dispatching and following an execution

Sources: https://developers.clicksign.com/docs/flow-executor.md, https://developers.clicksign.com/docs/flow-primeiros-passos.md

## Hosts

| Environment | Orchestrator | Executor (Runner) | Legal validity |
|---|---|---|---|
| Sandbox | `clickflow-sandbox.clicksign.com` | `clickflow-runner-sandbox.clicksign.com` | no |
| Production | `clickflow.clicksign.com` | `clickflow-runner.clicksign.com` | yes |

Header `Authorization` with the access token UUID, **no `Bearer`**, on every `/api/v1` route of both services. The same access token of the API 3.0 works. A wrong or missing token answers `401` with `{"error": "authorization required"}`. A quick check: `GET /api/v1/flows` on the sandbox Orchestrator answers `200` with `[]` on an empty account.

## Start an execution (Executor)

`POST /api/v1/flows/{flow_id}/execute`

```json
{
  "channel": "web",
  "contact": {
    "person_name": "Maria da Silva",
    "person_email": "maria@example.com",
    "phone_number": "5511999999999",
    "person_documentation": "11144477735",
    "person_birthday": "1990-05-06"
  },
  "context": { "order_id": "PED-1001" },
  "callback_url": "https://api.example.com/webhooks/clickflow"
}
```

- `channel` is optional; without it, `whatsapp`.
- `contact` fields depend on the steps: see the channel table and [journey.md](journey.md).
- `context`: optional object, not an array, up to 150 KiB; above that, `400` and no execution is created.
- `callback_url`: optional; see [webhooks.md](webhooks.md). An invalid URL answers `400` and no execution is created.
- Body up to 16 MiB including `files[]`; above that, `413`.
- `files[]` for a `runner_files` document: `{"key": "1", "content_base_64": "data:application/pdf;base64,..."}`, matched by the same `key` declared in the flow's `documents[]` (`key` and `filename`). The full data URL is required.

## The four channels

`channel` is the dispatch channel, chosen on this request. The flow does not store a channel.

| `channel` | Who delivers to the person | Where the journey happens | Needed on the contact | The response brings |
|---|---|---|---|---|
| `whatsapp` (default) | Clicksign, by automatic messages | WhatsApp | `phone_number` (required) | The execution, without `current_step` |
| `api` | Nobody; your system delivers `current_step.url` | Your system | Nothing required at dispatch | `current_step` (`id`, `type`, `url`) |
| `web` | Nobody; the person opens `web_url` | Browser | Nothing required at dispatch | `current_step` and `web_url` |
| `email` | Clicksign, by e-mail with the `web_url` | Browser, as in `web` | `person_email` (required; without it `400`) | `current_step`, `web_url` and `email_outbound` |

Rules that change the code:

- Steps that send a message or sign (`signature`, `embedded_signature` when the signer is the contact) still need a phone or an e-mail on the contact, even in `api` and `web`.
- `acceptance` and `consent` always go through WhatsApp and need `phone_number` in every channel.
- On `web` and `email`, `current_step.url` is `null` and `third_party_signature: true` appears on a `signature` step when the signer that advances the step is not the contact. The journey shows a waiting state until that person signs.
- `email_outbound` (`status`: `accepted`, `rejected`, `failed`; `message_id`; `reason`) is separate from the execution status. If the e-mail fails the execution goes on and `web_url` still comes back, so your system can deliver the link another way. `accepted` means only that the e-mail service accepted the request.

## Follow up

- `GET /api/v1/executions/{execution_id}`: consolidated state (`status`, `current_step`, `files[]` with a temporary read URL, `web_url` on `web` and `email`). Available on both services; the Executor's includes attached files.
- `GET /api/v1/executions/{execution_id}/steps`: history of the steps (`context` of each, including form responses and the signature keys).
- Execution `status`: `running`, `completed`, `failed`, `canceled` (lowercase). Step status in uppercase. Compare case-insensitively.
- `failed`: a step failed (technical error or a business rejection in `verify` or `kyc`). `canceled`: canceled by the company, consent declined or expired, or the signature step ended by expiry or refusal.

## Cancel

`POST /api/v1/executions/{execution_id}/cancel`: idempotent on an already canceled execution (`200` again, no new event); `409` if the execution is already `completed` or `failed`. The running step becomes `canceled`; an open signature document and an unsent form run are canceled too.

## Idempotency of your own dispatch

The documentation does not describe an idempotency key for `POST /execute`. Never assume a retried `POST` is deduplicated, and a local transaction does not make `POST /execute` atomic with saving the id: the server can create the execution and the response can be lost, or the local write can roll back, and a second `POST` would start another execution (repeating messages and billed checks). So:

1. Before the call, reserve the business record atomically (unique constraint, conditional update or lock) and persist an attempt with a client-side reference (an attempt id). Build the `callback_url` of this dispatch with that attempt id in its path (for example `https://api.example.com/webhooks/clickflow/<token>/<attempt_id>`), so that every event identifies the attempt even when the response to `POST /execute` is lost: the webhook body carries the `execution_id` but not your reference. Confirm in the sandbox that the receiver gets the path you sent. Checking "is the id empty" first is not enough under concurrency.
2. Call `POST /execute`; on success, save the `execution_id` on the attempt.
3. On a timeout, a lost response or a local failure after the call, mark the attempt uncertain. Do not repeat the `POST` automatically. Reconcile first. The documentation shows reads by `execution_id` only, not a lookup by your own reference, so the correlation comes from the callback: when an event arrives on the path of an attempt that still has no `execution_id`, bind the `execution_id` of the event to that attempt. An event can arrive before the response is saved, so the receiver must find or create the attempt by its id and store the `execution_id` idempotently, never depend on the order of arrival. When nothing arrives, have a person check the executions in the Clicksign app. Let a person or an explicit command decide to dispatch again.
