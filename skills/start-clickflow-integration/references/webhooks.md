# The outbound webhook

Source: https://developers.clicksign.com/docs/flow-webhooks.md

The webhook goes to the `callback_url` sent on each `POST /execute`. Without the field, no event is sent.

## What the URL must be

Refused: a scheme other than `https`; a URL without host; credentials embedded in the URL; a host that resolves to loopback, private network, link-local (including the cloud metadata address), unspecified or multicast. The same check runs again at delivery time. For tests, use a public `https` URL.

## Events

Four, each sent once: `execution.started`, `step.started`, `step.finished` (`completed`, `failed` or `canceled`), `execution.finished` (`completed`, `failed` or `canceled`). If a step fails at dispatch and its link never exists, there is no `step.started`: `step.finished` and then `execution.finished` come.

## Body

```json
{
  "event_id": "9f1c2b7e4a6d4e0b8c3f5a2d1e7b6c90",
  "event": "step.started",
  "occurred_at": "2026-09-28T12:00:01.123456789Z",
  "execution": { "execution_id": "exec-123", "flow_id": "flow-abc", "status": "running", "channel": "web", "current_step": { "id": "2", "type": "form", "url": "https://..." } },
  "steps": [ { "step_id": "2", "attribute_type": "form", "status": "RUNNING" } ]
}
```

- `event_id`: 32 hexadecimal characters; use it to deduplicate.
- `execution` has the shape of the `GET` of the execution; `steps` has the shape of the `GET` of the steps. `steps: []` means no step yet; if `steps` does not come, read it with the `GET`.
- `current_step` comes only on `api`, `web` and `email` while a step runs. `web_url` only on `web` and `email`. On `email`, `email_outbound` comes in every event.
- Form step: `step.finished` carries the answers in `context.form_response.responses`. Each `image` or `file` field arrives as a temporary read link valid for 30 minutes; download and store it on receipt. If it expires, read `GET .../steps` again.
- Signature step: `context.signature` carries `envelope_id`, `document_key`, `document_keys`, `signer_key`, `signer_keys`; `signature_callback` appears after signing, with `signer.address` and coordinates when the platform sends them.

## How to receive it

| Rule | Why |
|---|---|
| Answer within **10 seconds** | The timeout of the sender |
| **No retry** and **no guaranteed order** | A lost notice is not resent; the execution does not stop |
| Deduplicate by `event_id` | A repeated delivery must be ignored |
| Treat `GET` of the execution as the source of truth when the state matters | It recovers a lost event |
| **No signature** on this webhook | Protect the endpoint with a URL only your system knows, or an origin allowlist. Do not write HMAC validation: it does not exist here |
| Treat the body as sensitive | It can carry form answers and, on signature, IP and geolocation; mask it in logs |
| Receive, store, answer; process later | Keeps the answer inside 10 seconds |

A safe design: persist the event keyed by `event_id` (ignore duplicates), answer `200`, and process from a queue. Add a periodic job that reads `GET /executions/{id}` for executions still `running` after the time the business expects, so a lost event never leaves a process hanging. The execution summary does not carry the form answers, the files or the signature keys: for a terminal execution the job also reads `GET /executions/{id}/steps` and applies, idempotently, whatever local processing is missing, and the execution stays eligible until that processing succeeded.
