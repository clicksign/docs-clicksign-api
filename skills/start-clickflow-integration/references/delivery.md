# What this skill delivers

In the client's repository, in the project's own style, with its own HTTP client and test framework when one exists. Everything defaults to the sandbox and refuses a production host.

## Files

| Piece | What it is |
|---|---|
| Flow definition | A JSON file in the repository (for example `clickflow/flows/<name>.json`) with `name` and `steps`, built from the closest example. Placeholders for keys the developer still has to create |
| Form schema and setup | Only when the journey has a `form` step and the developer has no version yet: a form schema JSON file and a one-time setup that creates the form and its version, as [form.md](form.md) describes. The developer runs it; the `version_key` it prints goes into the flow JSON |
| ClickFlow client | A thin client: create flow, update, publish, unpublish, execute, get execution, get steps, cancel. `Authorization` header with the token from configuration, no `Bearer`. Two base URLs (Orchestrator, Executor), sandbox by default; construction fails on a production host, with no override flag: moving to production is the developer's own change, made after the sandbox test |
| Setup | A one-time script or command that creates the flow, publishes it and prints the `flow_id`. Not run on every dispatch. Idempotent when practical (read the flows list before creating) |
| Dispatch function | Starts one execution per person: builds `contact` from the person entity and `context` from the business entity, sets `channel` and `callback_url`, stores the execution id with the business record. A read-then-call check is not enough, because two jobs can both read an empty field and both call `POST /execute`: reserve the record atomically **before** the HTTP call (a unique constraint, a conditional update or a lock that only one worker wins), persist the attempt, and only then call. If the call times out or the response is lost, do not repeat the `POST` automatically: mark the attempt uncertain and reconcile it first (see [execution.md](execution.md), "Idempotency of your own dispatch") |
| Webhook endpoint | `https` route that persists the event keyed by `event_id`, ignores duplicates, answers `200` fast and processes afterwards. No HMAC (this webhook has none). Protected by an unguessable URL: a route like `/webhooks/clickflow/:token/:attemptId` (the dispatch builds each `callback_url` with the attempt id, see [execution.md](execution.md)) where `:token` is a random value from configuration, answering `404` on a wrong token (or an origin allowlist). Masks the body in logs. In the sandbox the endpoint must be a public `https` address, so the developer needs a tunnel or a test URL |
| Safety net | A job or command that reads `GET /executions/{id}` for executions still `running` past the expected time. For a terminal execution it also reads `GET /executions/{id}/steps`, because the execution summary does not carry the form answers, the files (links valid for 30 minutes) or the signature keys that a lost event would have delivered, and applies idempotently whatever local processing is missing. An execution stays eligible for the job until local processing succeeded, not only until a terminal status is recorded |
| Configuration | `.env.example` entries: `CLICKFLOW_ACCESS_TOKEN`, `CLICKFLOW_ORCHESTRATOR_URL`, `CLICKFLOW_RUNNER_URL`, `CLICKFORM_URL` (only with a form setup), `CLICKFLOW_FLOW_ID`, `CLICKFLOW_CALLBACK_URL`, `CLICKFLOW_WEBHOOK_TOKEN` (the secret segment of the webhook URL). Names only, never values |
| Migration | If an id needs storing, a generated migration file, **not applied** |
| Tests | Offline, with a faked HTTP layer: the flow JSON is valid and has no placeholder left where one is forbidden; the dispatch body per channel; a second dispatch for the same record does not call `POST /execute` again, and an uncertain attempt is not retried automatically; a duplicate `event_id` is ignored; a `failed` and a `canceled` event reach the business handler |

## Sandbox test script

Name the script so the project's test runner does not pick it up: not `*.test.*` or `*-test.*`, and not inside the test folder. A runner that executes it would call the sandbox during the unit tests.

Hand it over after the project's own tests pass:

1. Create a sandbox account and generate an access token (see the report block below).
2. Create the resources the flow needs on the sandbox: run the form setup the skill generated (it prints the `version_key`), create the templates, and put the keys in the flow JSON.
3. Run the setup: it creates and publishes the flow and prints the `flow_id`.
4. Dispatch an execution for a fictitious contact, using the developer's own mailbox or phone, with `channel: "web"`.
5. Open the `web_url` (or follow the message, on `whatsapp`) and go through the journey.
6. Confirm that `GET /executions/{id}` reaches `completed` and that the four events arrived at the callback.

## Only you can do this

Always the literal last block of the report, in short numbered form:

1. **Generate the access token** in the sandbox account (and, later, in production), and put it in the project's secret storage. The skill never asks for it.
2. **Create the resources the journey needs** on the sandbox: run the form setup the skill generated (or create the form version yourself), create the document template, the acceptance or consent templates, and put their keys in the flow JSON.
3. **Put the token and the hosts in the project's configuration** (`CLICKFLOW_*` variables). Production works only for accounts that contracted ClickFlow.
