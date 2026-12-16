# Ready-made journeys

Source: https://developers.clicksign.com/docs/flow-exemplos.md. Start from the example closest to the developer's journey and adapt it: keys, names and templates are placeholders. Every example starts the execution with `"channel": "web"`; the channel is chosen at dispatch and can be changed.

Each example has a recipe on the portal (`https://developers.clicksign.com/recipes/<slug>`). The collections repository (this repository) has the same journeys as ready requests, to try in Bruno, Postman or Insomnia on the sandbox.

## The basics (plain requests)

| Journey | Recipe slug | Collection items |
|---|---|---|
| Create, publish and execute a flow | `clickflow-criar-publicar-executar` | Orchestrator: "Verify — liveness", "Cria flow", "Publica flow"; Executor: "Inicia execução — canal web" |
| Receive the execution progress by callback | `clickflow-receber-andamento-por-callback` | Executor: "Inicia execução — com webhook" (replace `callback_url` with your endpoint) |
| Collect data with the Módulo de Coleta de Dados | `clickform-criar-formulario-versao-run` | ClickForm: "Cria o formulário base", "Cria uma nova versão (schema) do formulário", "Cria uma versão pré-preenchida do formulário para preenchimento único" |

## Pipelines (esteiras)

Each has a recipe and, in the Orchestrator collection, an item "★ Esteira pronta — …" in the folder `exemplos-de-flows` (Bruno: `clickflow/orquestrador/bruno/flows/exemplos-de-flows`) that creates the flow.

| Journey | Recipe slug |
|---|---|
| Hiring (admissão de colaborador) | `clickflow-esteira-admissao` |
| Benefits enrollment (adesão a benefícios) | `clickflow-esteira-beneficios` |
| Internship or employment contract (contrato de estágio ou CLT) | `clickflow-esteira-contrato-trabalho` |
| Formalization with biometrics | `clickflow-esteira-formalizacao-biometria` |
| Acceptance of conditions with signature | `clickflow-esteira-aceite-condicoes` |
| Rental guarantee (garantia locatícia) | `clickflow-esteira-garantia-locaticia` |
| Registration with verified identity | `clickflow-esteira-identidade` |
| Credit contracting | `clickflow-esteira-credito` |
| Reinforced verification (document analysis and face match) | `clickflow-esteira-verificacao-reforcada` |

## How to use an example

1. Read the recipe for the journey. It shows the flow JSON, the dispatch and how to follow the execution.
2. Replace the placeholders (`version_key`, `template_key`, `template_id`, bucket and file) with the keys of the developer's own resources, and list the ones that still must be created in the report.
3. Keep the flow JSON in the repository as the generated file.
4. Check the channel notes of the recipe: acceptance steps always go through WhatsApp, and a signer who is not the contact has no link on `web` and `email`.
