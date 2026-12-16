# API Collections para Testes

Este repositório contém collections para testar e integrar com as APIs da Clicksign: primeiro a API v3, depois o ClickFlow, o Módulo de Coleta de Dados (ClickForm) e os Módulos de Aceite e de Notificação. As ferramentas são **Postman**, **Insomnia** e **Bruno**.

---

## Conteúdo do Repositório

A API v3 fica na raiz. ClickFlow e ClickForm ficam em pasta própria, com `postman/`, `insomnia/` e `bruno/`. Host padrão de ClickFlow e ClickForm: **sandbox**.

| Produto | Postman | Insomnia | Bruno |
|---------|---------|----------|-------|
| API v3 | `Clicksign_Postman_Collection.json` e `Clicksign_Postman_Environment.json` | `Insomnia_Collection.json` | — |
| ClickFlow Orchestrator | `clickflow/orquestrador/postman/` | `clickflow/orquestrador/insomnia/` | `clickflow/orquestrador/bruno/` |
| ClickFlow Runner | `clickflow/executor/postman/` | `clickflow/executor/insomnia/` | `clickflow/executor/bruno/` |
| ClickForm | `clickform/postman/` | `clickform/insomnia/` | `clickform/bruno/` |
| Módulos de Aceite e de Notificação | `aceite-e-notificacao/postman/` | `aceite-e-notificacao/insomnia/` | `aceite-e-notificacao/bruno/` |

Na raiz também está `Clicksign_Insomnia_Expert_Collection.json`, com as APIs 1.9 e 2.0. A API v3 está em `Insomnia_Collection.json`.

Os arquivos de ClickFlow e ClickForm seguem o nome técnico da API. Na documentação do produto, ClickForm é o Módulo de Coleta de Dados (step `form`). ClickFlow Orchestrator é o Orquestrador e ClickFlow Runner é o Executor.

**Hosts de ClickFlow e ClickForm (sandbox é o padrão):**

- Orchestrator (sandbox): `clickflow-sandbox.clicksign.com`
- Orchestrator (produção): `clickflow.clicksign.com`
- Runner (sandbox): `clickflow-runner-sandbox.clicksign.com`
- Runner (produção): `clickflow-runner.clicksign.com`
- Form (sandbox): `clickform-sandbox.clicksign.com`
- Form (produção): `clickform.clicksign.com`
- Aceite e Notificação (sandbox): `app-acceptance-sandbox.clicksign.com`
- Aceite e Notificação (produção): `app-acceptance.clicksign.com`

---

## Como Usar as Collections

Use o arquivo do produto na tabela acima.

### **Postman**

1. Baixe o JSON da collection e o environment do produto.
2. Abra o Postman.
3. Vá em **File > Import**.
4. Importe a collection e, em seguida, o environment.

### **Insomnia**

1. Baixe o JSON da collection do produto.
2. Abra o Insomnia.
3. No menu de Workspaces, selecione **Import/Export > Import Data**.
4. Escolha **From File** e selecione o arquivo.

### **Bruno**

O Bruno cobre ClickFlow, ClickForm e os Módulos de Aceite e de Notificação.

1. Abra o Bruno e selecione **Open Collection**.
2. Aponte para a pasta `bruno/` do produto (`clickflow/orquestrador/bruno`, `clickflow/executor/bruno`, `clickform/bruno` ou `aceite-e-notificacao/bruno`).
3. Selecione o ambiente **Sandbox** e preencha as credenciais. No ClickFlow e no ClickForm, o campo é `access_token`. No Aceite e na Notificação, os campos são `api_key` e `api_secret`.

---

## Autenticação

A API v3, o ClickFlow e o ClickForm usam o header `Authorization` com o UUID em `access_token`, sem prefixo `Bearer`. Os Módulos de Aceite e de Notificação autenticam com os headers `X-API-Key` e `X-API-Secret`.

1. No Postman ou no Insomnia, abra o environment ou o header da request.
2. Substitua `access_token` pelo seu token.

No Bruno, o token vai no ambiente Sandbox. Endpoints `/health` de ClickFlow e ClickForm não exigem autenticação.

---

## O que cada collection cobre

- **API v3:** envelopes, documentos e signatários.
- **ClickFlow Orchestrator:** flows e execuções.
- **ClickFlow Runner:** disparo e acompanhamento da execução.
- **ClickForm:** formulários, versões e runs.
- **Módulos de Aceite e de Notificação:** criação, status e consulta da comunicação. No ClickFlow, o step é `consent`.

---

## Skills para assistentes de código

A pasta `skills/` guarda skills no padrão aberto [Agent Skills](https://agentskills.io), que funcionam em qualquer assistente de código que leia skills de uma pasta do projeto, como Cursor, Claude Code, Codex e outros.

| Skill | Use quando |
|-------|------------|
| `skills/start-clickflow-integration` | Você quer montar uma jornada no ClickFlow (coletar dados, autenticar, avaliar risco, aceitar, assinar), com ou sem integração prévia na API 3.0 |

Para instalar, copie a pasta da skill para o diretório de skills do seu assistente (`.cursor/skills/`, `.claude/skills/` ou `.agents/skills/`). O passo a passo de uso está em [Skills da Clicksign](https://developers.clicksign.com/docs/skills-clicksign). As skills de integração com a API 3.0 e de migração da API 1.9 ficam no [repositório do MCP Server](https://github.com/clicksign/clicksign-mcp-server).

---

## Demo de retry

A pasta `demo-retry/` é uma simulação local de retry, backoff exponencial e jitter. Não é a API da Clicksign. O zip para baixar é `demo-retry/demo-retry.zip`. O passo a passo está em [Integração resiliente](https://developers.clicksign.com/docs/integracao-resiliente).

---

## Atualizações e Contribuições

Se houver atualizações ou melhorias nas collections, elas serão refletidas neste repositório.  
Contribuições são bem-vindas! Sinta-se à vontade para abrir issues ou enviar PRs.

---

## Suporte

Se você tiver dúvidas sobre como usar as collections ou a API, entre em contato pelo e-mail [ajuda@clicksign.com](mailto:ajuda@clicksign.com).

---

**Happy Coding!** 🚀
