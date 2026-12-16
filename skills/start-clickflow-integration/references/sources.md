# Official sources

Every page below is the official Clicksign documentation, served as Markdown, and it is the source of truth: the reference files of this skill distill it (reviewed on 2026-12-16) and the live page wins when they disagree. The skill reads the pages marked **Read every run** at the start of each run, and the pages marked **Read when needed** when the journey or the payload calls for them. Fetch each page once per run. Do not use any other source.

**Read every run:** `flow-primeiros-passos`, `flow-orquestrador`, `flow-executor` and `flow-webhooks`. **Read when needed:** the module page of each step type in the journey (for a `form` step, also `form-primeiros-passos` and `form-criar-utilizar`, before designing the schema), `api-3-ou-clickflow` when deciding between the API 3.0 and ClickFlow, `flow-exemplos` and the recipe when starting from an example, and the reference page of an endpoint before building its payload.

## Index

| What | URL |
|---|---|
| Map of the documentation | https://developers.clicksign.com/llms.txt |

## ClickFlow

| Topic | URL |
|---|---|
| Introduction to ClickFlow | https://developers.clicksign.com/docs/introducao-clickflow.md |
| How it works | https://developers.clicksign.com/docs/como-funciona-clickflow.md |
| First steps (token to first execution) | https://developers.clicksign.com/docs/flow-primeiros-passos.md |
| Orchestrator (flows, steps, conditions, injecting data, signers) | https://developers.clicksign.com/docs/flow-orquestrador.md |
| Executor (dispatch, channels, context, files, cancel) | https://developers.clicksign.com/docs/flow-executor.md |
| Webhooks | https://developers.clicksign.com/docs/flow-webhooks.md |
| Examples of flows | https://developers.clicksign.com/docs/flow-exemplos.md |
| FAQ | https://developers.clicksign.com/docs/faq-clickflow.md |
| API 3.0 or ClickFlow | https://developers.clicksign.com/docs/api-3-ou-clickflow.md |
| Collections and tools | https://developers.clicksign.com/docs/collections.md |

## Modules (what each step does)

| Topic | URL |
|---|---|
| Modules overview | https://developers.clicksign.com/docs/modulos.md |
| Signature module (`signature`, `embedded_signature`) | https://developers.clicksign.com/docs/modulo-de-assinatura.md |
| Authentication module (`verify`) | https://developers.clicksign.com/docs/autenticacao.md |
| KYC module (`kyc`) | https://developers.clicksign.com/docs/kyc.md |
| Data collection module, ClickForm (`form`) | https://developers.clicksign.com/docs/clickform.md |
| ClickForm: first steps (create form, version, run) | https://developers.clicksign.com/docs/form-primeiros-passos.md |
| ClickForm: field types, conditions, prefill, update rules | https://developers.clicksign.com/docs/form-criar-utilizar.md |
| ClickForm: webhook and what `responses` carries | https://developers.clicksign.com/docs/form-webhooks.md |
| ClickForm: recipe (form, version, run) | https://developers.clicksign.com/recipes/clickform-criar-formulario-versao-run.md |
| Acceptance and notification modules (`consent`) | https://developers.clicksign.com/docs/aceite-e-notificacao.md |

## Reference pages (endpoints, with examples)

| Endpoint | URL |
|---|---|
| Create flow | https://developers.clicksign.com/reference/orq-criar-flow.md |
| Publish flow | https://developers.clicksign.com/reference/orq-publicar-flow.md |
| List flows | https://developers.clicksign.com/reference/orq-listar-flows.md |
| Start execution | https://developers.clicksign.com/reference/runner-executar-flow.md |
| State of the execution | https://developers.clicksign.com/reference/runner-detalhes-execucao.md |
| Steps of the execution | https://developers.clicksign.com/reference/runner-listar-steps.md |

## Access token and environments

| Topic | URL |
|---|---|
| Access token | https://developers.clicksign.com/docs/access-token.md |
| Hosts of each product | https://developers.clicksign.com/docs/informacoes-gerais.md |
