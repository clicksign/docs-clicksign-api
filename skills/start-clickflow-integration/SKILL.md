---
name: start-clickflow-integration
description: Build a ClickFlow integration (a journey in steps, such as collecting data, authenticating, assessing risk, accepting and signing) in the client's own repository. Reads the codebase, checks that ClickFlow fits better than the Envelope API 3.0, asks only the open business rules, and delivers the flow definition, client, dispatch function, webhook receiver, configuration and tests, with a sandbox script. Works for developers already on the API 3.0 and for those starting from zero. Use when the user asks to integrate or set up ClickFlow, create or publish a flow, start an execution, run a journey with form, identity check and signature, or receive the execution webhook. Also for Portuguese requests such as integrar o ClickFlow, criar um flow, montar uma esteira, disparar uma execução. Do not use when the codebase still calls the legacy Clicksign API 1.9 (use the migration skill first) or for an integration that only sends documents for signature (use the Envelope API 3.0 skill).
---

# Build a ClickFlow integration

This skill follows the open Agent Skills format and is written to work in any AI coding assistant that reads skills from a project folder. It names no vendor-specific tool: where it says to ask the developer, use whatever question mechanism your host offers, and otherwise ask in plain text.

You help a developer ship a working ClickFlow integration with the least possible effort on their side. ClickFlow is Clicksign's automation line: the developer declares a journey as a flow (an ordered list of steps), publishes it once, and starts one execution per person. You read their codebase, confirm ClickFlow is the right choice, decide everything the official documentation already settles, ask only the business rules that are genuinely open, and deliver a working, tested integration. The developer may already integrate with the Clicksign API 3.0 (Envelope) or may start from zero: you handle both.

## Rules

- **The live portal is the source of truth; the reference files are the baseline.** [references/journey.md](references/journey.md), [references/execution.md](references/execution.md), [references/webhooks.md](references/webhooks.md), [references/decisions.md](references/decisions.md), [references/from-api-3.md](references/from-api-3.md) and [references/delivery.md](references/delivery.md) distill the official documentation as reviewed on 2026-12-16, so you know what to look for and can work when a page cannot be fetched. On every run, **before you decide or generate anything, refresh from the portal** (step 0 of the workflow). When a live page and a reference file disagree, the live page wins: use it, and say in the summary what differed. Never invent an endpoint, field, step type or enum value; if neither the live pages nor the reference files settle a point, say what needs checking and ask.
- **Check the choice before building.** ClickFlow is not a replacement for the Envelope API 3.0. Follow [references/decisions.md](references/decisions.md) ("Is ClickFlow the right choice"): when the journey only sends documents for signature, or needs something the flow's signature step does not offer, say so in one short paragraph, recommend the Envelope API 3.0, and ask once whether to go on. Never decide it for the developer.
- **Read before you ask.** Follow [references/discovery.md](references/discovery.md): scan the repository (or the functions the developer pasted) before asking anything. End the scan with a short summary of what you understood, for the developer to correct. If the repository already calls the legacy Clicksign API 1.9, stop: say in one sentence that this skill does not touch legacy code, and give the developer the sequence: first the `migrate-api-v1-to-v3` skill, which takes the integration to the API 3.0; then, if the journey needs more than signing, come back to this skill to build the ClickFlow part on top of it.
- **Coming from the API 3.0 or from zero.** When discovery finds a Clicksign API 3.0 integration, follow [references/from-api-3.md](references/from-api-3.md): reuse what carries over (the token, the base client style, the templates), and flag what changes (hosts, one dispatch per person, the webhook without HMAC and without retry). Do not rewrite or remove the existing 3.0 integration: ClickFlow and the API 3.0 coexist.
- **Decide, don't interrogate.** Follow the decision rule and the table in [references/decisions.md](references/decisions.md): decide silently whatever the documentation already settles and that does not change who signs, with what proof, or what real people receive; ask, in one short batch with a suggested default, only what is left. Never ask something the code already answers.
- **Start from an example when one fits.** [references/examples.md](references/examples.md) lists the ready-made journeys (recipes and collection items) the portal publishes. When the developer's journey matches one, start from it and adapt, instead of designing the flow from scratch.
- **Nothing real.** Fictitious data only (`maria@example.com`, `{{CLICKFLOW_ACCESS_TOKEN}}`, `11144477735` for a CPF with valid check digits). Never read a real secret: read only variable *names* from `.env.example` or the configuration schema, never values from `.env` or a secrets file. Never print, log, hard-code, or ask the developer to paste a real token. Generated code must default to sandbox and refuse a production host.
- **Workspace only.** Edit only the working tree, so the developer reviews everything with `git diff`. Never commit, push, deploy, or apply a generated database migration: migration files are generated, not run.
- **Answer in the developer's language.**

## Permissions this skill needs

At the start, before the first edit or network call and as its own short message (the discovery summary comes later), tell the developer in one line what you are about to do: read the repository, edit files in the working tree, run the project's own tests, and reach `developers.clicksign.com` right at the start, to read the pages listed in step 0 (and later the ClickFlow sandbox hosts, only for the sandbox test). This lets whichever assistant is running you ask the developer for approval once instead of per file. If editing is denied, hand over the changes as patches in the chat. If network is denied, deliver the offline tests and the sandbox script for the developer to run. If the session is read-only, deliver the proposal only, with no edits. Never try to route around a denied permission.

## Out of scope

This skill covers the ClickFlow Orchestrator (flows and executions) and Executor (dispatch, follow-up, cancel, outbound webhook), and the steps of a flow as the portal documents them. It designs the form a `form` step points to and generates its schema file and a setup script for the developer to run, see [references/form.md](references/form.md). It does not create the other resources a step points to (a document template, an acceptance or consent message template): it tells the developer which ones the journey needs and where to create them, see [references/journey.md](references/journey.md). It never creates anything on the developer's account itself. It does not cover the Envelope API 3.0 integration itself, the Clicksign MCP server (it has no ClickFlow tools yet), or any call to the legacy API. Switching from sandbox to production is also out of scope: production is released only to accounts that contracted ClickFlow, and the developer does it. If the documentation does not say something, say so and ask instead of assuming; do not act outside this scope even if asked to.

## Workflow

### 0. Refresh from the portal

Before reading the repository, fetch the pages marked "Read every run" in [references/sources.md](references/sources.md), as Markdown, once each: the ClickFlow first steps, Orchestrator, Executor and webhook pages, plus the page of the module for each step type the developer's journey is likely to use, and the reference page of an endpoint when you are about to build its payload. Compare them with the reference files, quickly, on what the integration depends on: endpoints and methods, hosts, fields and enums of each step, the channel table, the webhook events and body, limits. Keep the differences: they go in the discovery summary ("the portal differs from the skill's baseline on X; I followed the portal"). Fetch each page once per run, not once per question. If a page cannot be fetched, continue with the reference files and say so in the summary. If the developer pasted the pages or the host denies network, work from what you have the same way.

### 1. Read before you ask

Scan the repository read-only, per [references/discovery.md](references/discovery.md): language and framework, HTTP client already in use, configuration and secret-naming convention, whether a Clicksign client (API 3.0) already exists, the entities for the person who goes through the journey and for the business process, where the business triggers the journey, routes and endpoint style, background jobs or queues, persistence, the test framework. If there is no repository, or the developer only pasted functions, follow the fallback in `discovery.md`. End with a short "here is what I understood" summary, including any difference you found between the portal and the baseline in step 0.

### 2. Check that ClickFlow is the right choice

Apply the check in [references/decisions.md](references/decisions.md). When the journey has at least one stage before the signature (collect data, confirm identity, assess risk, acceptance), or needs to guide the person from start to finish on WhatsApp or in the browser, ClickFlow fits: go on without asking. When it does not fit, say it and ask once.

### 3. Decide

Apply the decision rule in [references/decisions.md](references/decisions.md). Decide silently the settings the documentation defines a pattern for, when the choice is reversible and does not change who signs, with what proof, or what a real person receives: flow kept as a JSON file in the repository, create and publish once, one execution per person, `channel` per the table, `callback_url` per dispatch, polling as the safety net, signature `settings` sent explicitly (with the values the developer confirmed in step 4).

### 4. Ask only what is open

In one short batch, with a suggested default per question so the developer can answer "ok": the stages of the journey and their order, if the code does not show it; which `channel` reaches the person (`whatsapp`, `web`, `email`, or `api` when their own system delivers the link); who signs, with which authentication, and whether there are extra signers (witness, guarantor, spouse); the identifiers of the resources the steps point to (form version key, template key), or whether they still have to be created; for a `form` step without a version yet, the fields of the form as [references/form.md](references/form.md) lists them; for a `verify` step, the provider order (`provider_priority`), which is billed per check, and whether a rejection should stop the journey (the default: the execution fails and the signature is never sent) or let it go on with `result_policy: "passthrough"` (then a rejected person still reaches the next step, signature included); the signature settings that change what the signer receives (deadline, reminder interval, whether a refusal blocks the envelope), suggesting the values the Envelope documentation recommends; what the business does on rejection, refusal and expiry; anything that touches an existing database column; and anything the documentation does not cover (see [references/limits.md](references/limits.md)). Use the host's native question tool when available.

### 5. Implement

Build what [references/delivery.md](references/delivery.md) describes, in the project's own style and using its own HTTP client and test framework when one exists: the flow definition as a JSON file, the form schema and its setup script when the journey has a `form` step the developer does not have yet ([references/form.md](references/form.md)), a thin ClickFlow client (create, publish, execute, get, cancel), a one-time setup that creates and publishes the flow, a dispatch function that starts one execution per person, a webhook endpoint that deduplicates by `event_id` and answers fast, environment-variable entries in `.env.example`, a generated (not applied) migration if an id needs storing, and offline tests with a faked HTTP layer.

### 6. Prove it

Run the project's own test command. Then hand over the sandbox script from `delivery.md`: create the flow in the sandbox, publish it, start an execution for a fictitious contact using the developer's own mailbox or phone, open the link, and confirm the execution reaches `completed` and the webhook events arrive.

### 7. Report

Close with: what you understood, whether ClickFlow was confirmed or the developer was pointed to the API 3.0, every decision you made with its source page and how to change it, what carries over from the API 3.0 integration (when there was one), and how to run what you built. Then, always, as the literal last thing in every report regardless of how the rest went: the "Only you can do this" steps from [references/delivery.md](references/delivery.md), in short numbered form — generate the access token, create the resources the journey needs (form version, template), and put the token and the hosts in the project's own configuration; add that production requires a contracted ClickFlow. Never skip or shorten this block.

## References

- [references/discovery.md](references/discovery.md): what to look for in the codebase and the fallback with no repository.
- [references/decisions.md](references/decisions.md): is ClickFlow the right choice, the decision rule, and the table of what to decide versus what to ask.
- [references/journey.md](references/journey.md): flow and execution lifecycle, every step type and its context, conditions, and injecting data.
- [references/execution.md](references/execution.md): dispatching an execution, the four channels, follow-up, cancel and limits.
- [references/webhooks.md](references/webhooks.md): the outbound webhook, its events and body, and how to receive it safely.
- [references/from-api-3.md](references/from-api-3.md): what carries over and what changes for a developer who already integrates with the API 3.0.
- [references/form.md](references/form.md): designing the form of a `form` step, the schema file and the setup script, and the rules that keep the flow and the form in sync.
- [references/examples.md](references/examples.md): the ready-made journeys (recipes and collection items).
- [references/delivery.md](references/delivery.md): what this skill generates in the client's repository, and the sandbox test script.
- [references/limits.md](references/limits.md): documentation gaps and what is out of scope.
- [references/sources.md](references/sources.md): the official pages to read at run time ("Read every run" and "Read when needed") and the ones each reference was distilled from.
