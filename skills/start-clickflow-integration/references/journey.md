# The journey: flows, executions, steps

Sources: https://developers.clicksign.com/docs/flow-orquestrador.md, https://developers.clicksign.com/docs/flow-primeiros-passos.md, https://developers.clicksign.com/docs/modulos.md

## Two entities

- **Flow**: the definition, a name plus an ordered list of `steps`. Created on the Orchestrator.
- **Execution**: one instance of a published flow, for one person.

Flow status: `draft` (editable with `PUT`), `published` (accepts executions; not editable), `unpublished` (editable again; accepts no new execution until published), `deleted` (soft delete). A running execution keeps the definition it started with.

Execution status: `running`, `waiting` (exists, not assigned to an active execution today), `completed`, `failed`, `canceled` (definitive).

## Endpoints (Orchestrator)

| Method | Endpoint | What |
|---|---|---|
| POST | `/api/v1/flows` | Creates the flow (`draft`); returns the `flow_id` |
| PUT | `/api/v1/flows/{id}` | Updates a `draft` or `unpublished` flow |
| PATCH | `/api/v1/flows/{id}/publish` | Publishes |
| PATCH | `/api/v1/flows/{id}/unpublish` | Unpublishes |
| GET | `/api/v1/flows`, `/api/v1/flows/{id}` | Lists, reads |
| DELETE | `/api/v1/flows/{id}` | Soft delete |
| GET | `/api/v1/executions/{execution_id}` | State of an execution |

The execution is **started on the Executor**, not on the Orchestrator: see [execution.md](execution.md).

## Resources a step points to (create them first)

| If the journey has... | Create before | Field in the step |
|---|---|---|
| `form` | A version in the Módulo de Coleta de Dados (ClickForm) | `version_key` |
| `signature` or `embedded_signature` with a template document | A template on the signature API | `template_key` |
| `acceptance` | The message template of the reading confirmation | `template_key` (distinct from the document template) |
| `consent` | The WhatsApp template | `template_id` |

Order: form, template, acceptance and consent, if used; then create the flow, publish, dispatch.

## Step types

Each step has a `type` and a `context` whose shape depends on the type. A flow is linear.

| `type` | What it does | `context` carries |
|---|---|---|
| `form` | Collects data (ClickForm) | `version_key`; `context_map_keys` optional (prefill from earlier steps or `{{person_name}}`, `{{phone_number}}`) |
| `verify` | Authenticates the person | `authentication` (`liveness`, `biometric_behavior`, `identity_biometrics`, `documentscopy`; others in the Orchestrator page), `result_policy`, `provider_priority`, `instructions`, `contact_fields_map` |
| `kyc` | Assesses risk | `type`: `business` or `customer` |
| `acceptance` | Reading confirmation on WhatsApp (not a module) | `template_key`, `accept_replies` |
| `consent` | Acceptance of conditions (Módulos de Aceite e de Notificação) | `channel_type` (today `whatsapp`), `template_id`, `channel_params.steps[].variables`, `expiration_time` (seconds, default 2 hours), `metadata` |
| `signature` | Electronic signature, the default experience | `documents[]`, `settings`, `signers[]` optional, `signature_watchers[]` optional |
| `embedded_signature` | Electronic signature inside the journey (ClickWidget) | Same shape as `signature`; the contact's `auths` is ignored |

Behavior to encode correctly:

- `verify` with `result_policy: "passthrough"`: a rejection completes the step, the execution goes on and the verdict stays in `verify_result_unjudged` on the step. Without it, a rejection fails the step and the execution. An operational failure of the provider always fails, even with passthrough.
- `acceptance` and `consent` always go through WhatsApp and need `phone_number`, in any channel. A reply outside `accept_replies` is ignored; there is no refusal that fails the execution. `consent` that ends `DECLINED` or `EXPIRED` ends the step and the execution as `canceled`.
- `signature` is a pass-through of the signature API: envelope-field and signer-field behavior is the API's, not the flow's. See the signature section below.

## Signature step

- `documents[]`, each with `kind`: `template` (`template_key`), `file` (`s3_bucket`, `s3_key`), `runner_files` (the document is sent in the dispatch; see [execution.md](execution.md)) or `form_attachment` (a file from an earlier form as an extra document in the same envelope; `field_key`).
- `settings`: `name`, `deadline_at`, `folder_key`, `locale`, `remind_interval`, `auto_close`, `block_after_refusal`, `default_message`, `default_subject`. `deadline_at` is an integer of days (`signature`: 1 to 90) or an ISO 8601 date; it does not accept `{{chave}}`. Without it, 30 days.
- `signers[]` optional. Absent: the contact signs alone with qualification `sign`. Present: only the people in the list are created; at most one item may use the contact's data (`phone_number` exactly `"{{phone_number}}"` or `email` exactly `"{{person_email}}"`). Per signer: `name`, `documentation`, `phone_number`, `email`, `birthday` (all accept `{{chave}}`), `auths`, `roles`, `group` (signing order), `refusable`, `has_documentation`, `location_required_enabled`, `communicate_events`. Each signer needs a phone or an e-mail, or the step fails. `presential` is not supported in `auths`.
- Each `signature` step creates one envelope. Documents in the same step share the same signers; for different signers per document use one `signature` step per document. The second envelope is created only after the first is signed.
- Switching between `signature` and `embedded_signature` needs the request of the target step; changing only `type` publishes a flow that fails at execution.
- Not available in the flow: positioned initials, positioned signature, in-person signature.

## Conditional steps

From the second step on, a step may declare `condition` (`step_id` 1-based and earlier, `field`, `operator` only `equals`, `value` as text). If it matches, the step runs; if not, it closes as `completed` without calling the module. It reads only `form` (the response key, `external_key` or internal `key`), `verify` (`flow_decision`: `approved` or `rejected`, which needs passthrough) and `kyc` (`decision`: `approved` or `review`). On any other step type the condition is not evaluated and the step is skipped. `value` must be a string. The publication does not check that the key exists.

## Injecting data

`{{chave}}` declared in the flow is filled at the dispatch. On the same key, `contact` beats `context`, and `context` beats a previous form's answer. Blank values do not enter the dispute; a key still without value becomes an empty string. `contact` carries `person_name`, `person_documentation`, `phone_number`, `person_birthday`, `person_email`; anything else goes in `context`. It works in: the form (`context_map_keys`, value exactly the placeholder), the envelope name, subject, message and file name, the document template mapping (`template_mappings`; omitted or `null` keeps the AI filling, present, even empty, uses only the lookup), the consent message variables, and the signers. `verify` does not read the dispatch `context`.
