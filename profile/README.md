<img alt="" src="https://raw.githubusercontent.com/primitivesystemsdev/.github/main/profile/primitive.png" width="56" height="56">

# Primitive

A customer starts a report and closes the tab. Save the request and its owner before returning `202`. The worker can finish after your app restarts. Check access again before showing the result.

**Already have a request ID?** [Check the original request](https://github.com/primitivesystemsdev/examples/blob/main/docs/first-worker.md#did-my-request-save) against its owner, input and job version. If the outcome is unknown, stop. Don’t submit again.

## Add your first worker

If you already have a queue that meets the deadline, keep it. For a new worker, start with what the job needs.

- **Live orders.** Your app and worker can share PostgreSQL across machines. [Run a month-end report](https://github.com/primitivesystemsdev/examples/blob/9cd4d50f8893720b43cf7afe326454cbb534cbcd/examples/postgres-worker/README.md#run-one-report-locally) or [ask your coding agent to check the setup](https://primitivesystemsdev.github.io/examples/skills/#first-postgres-worker).
- **A saved input.** [Run your JavaScript or TypeScript function](https://github.com/primitivesystemsdev/examples/blob/9cd4d50f8893720b43cf7afe326454cbb534cbcd/examples/own-function/quick-report.md#run-your-own-report-with-npm) on one machine with a private, persistent disk. If your FastAPI app uses PostgreSQL, [try the invoice worker](https://github.com/primitivesystemsdev/examples/releases/tag/fastapi-postgres-worker-e0ca0c25).

Quick calculations can stay in the request. [Check where a slow report can run](https://primitivesystemsdev.github.io/examples/where/#report) in your browser or [start with a sample invoice](https://github.com/primitivesystemsdev/examples/blob/main/docs/first-worker.md#start-without-a-function).

[Choose a guide for your coding agent](https://primitivesystemsdev.github.io/examples/skills/) or start with [FastAPI](https://github.com/primitivesystemsdev/fastapi-background-worker/tree/53fab26b27c87a469ee08419de9882491ff1a08d#try-a-restart), [Nuxt](https://github.com/primitivesystemsdev/examples/tree/ec9f7388ad5b97fbdb5bd1f9b4cb69041d7020ba/examples/first-worker-package/nuxt#add-the-module), [SvelteKit](https://github.com/primitivesystemsdev/examples/blob/ec9f7388ad5b97fbdb5bd1f9b4cb69041d7020ba/examples/own-function/sv/README.md#start-a-fresh-app) or [Next.js and PostgreSQL](https://github.com/primitivesystemsdev/typescript-sdk/blob/7e56a8b20ae819c300c5425b9a6d51eed4f985be/examples/forecast/next.md#add-the-example).

> Use synthetic data. Save one report before returning 202. Simulate a lost reply, restart the app and read the same ID. Show me that only one job finished. Keep the test local.

### See what a retry saves

With npm 11 and Node 24.24+ on 24.x or 26.15.1+ on 26.x, [review the example](https://github.com/primitivesystemsdev/examples/blob/9cd4d50f8893720b43cf7afe326454cbb534cbcd/examples/first-worker-package/README.md#test-a-crash-without-creating-a-project) and run it locally. npm may download the package. The demo uses temporary SQLite files and leaves no project behind.

```sh
npx --workspaces=false --ignore-scripts --yes @primitivesystemsdev/first-worker@0.35.0 --json
```

The worker crashes after saving 100,000 rows. Both retries produce identical CSVs. Check `records`. Reusing the ID leaves **one** record. Changing it leaves **two**.

Try `npx --workspaces=false --ignore-scripts --yes @primitivesystemsdev/first-worker@0.35.0 --where --demo` to see why the sample recommends `local_worker`. It uses preset answers and saves no job.

To see the retry on a hosted worker, [try a 200-row export on Primitive](https://primitivesystems.dev/try). Download the CSV and check the write count. The sample uses synthetic data and needs no account.

<details>
<summary>Try an invoice with GitHub CLI or keep a worker in your app</summary>

## Try a local worker with an invoice

On macOS or Linux with the same Node versions, [check your installation](https://github.com/primitivesystemsdev/gh-first-worker/blob/0773a17a58d05d7fd4ab1c60bad77b7fb8330b54/README.md#install). For a new install, [review v1.10.0](https://github.com/primitivesystemsdev/gh-first-worker/releases/tag/v1.10.0) first. Run `gh first-worker demo` to recover a 250-cent total after losing the reply. With `gh first-worker demo --wait`, the worker starts first. Both demos remove the temporary queue. Run `gh first-worker where --demo` to compare options without saving a job. Use [`gh first-worker postgres`](https://github.com/primitivesystemsdev/gh-first-worker/blob/0773a17a58d05d7fd4ab1c60bad77b7fb8330b54/README.md#check-orders-in-postgresql) to create the PostgreSQL example.

- Keep the files and [use two terminals](https://github.com/primitivesystemsdev/gh-first-worker/blob/0773a17a58d05d7fd4ab1c60bad77b7fb8330b54/README.md#run-the-waiting-worker-yourself) or [try a report with a coding agent](https://github.com/primitivesystemsdev/gh-first-worker/blob/0773a17a58d05d7fd4ab1c60bad77b7fb8330b54/README.md#try-a-report-with-a-coding-agent).
- In an empty folder, `gh first-worker invoice --vscode` adds [VS Code tasks](https://github.com/primitivesystemsdev/gh-first-worker/blob/0773a17a58d05d7fd4ab1c60bad77b7fb8330b54/README.md#try-a-worker-in-vs-code). [Try your own trusted function](https://github.com/primitivesystemsdev/gh-first-worker/blob/0773a17a58d05d7fd4ab1c60bad77b7fb8330b54/README.md#try-your-function-before-setup) with `gh first-worker try` and synthetic input. It runs with your permissions.
- [Move a function out of the request](https://github.com/primitivesystemsdev/examples/blob/main/docs/first-worker.md#move-a-typescript-function-out-of-the-request), [check it without draining the queue](https://github.com/primitivesystemsdev/node-background-worker/tree/eb38b9d9165ba781038dfdf7103ea928cd397c19#test-your-own-function-without-draining-the-queue) or [export a CSV](https://github.com/primitivesystemsdev/node-background-worker/tree/eb38b9d9165ba781038dfdf7103ea928cd397c19#start-here). Already have a worker? Keep the original queue and [check its commands](https://github.com/primitivesystemsdev/examples/blob/ec9f7388ad5b97fbdb5bd1f9b4cb69041d7020ba/docs/worker-after-restart.md).

</details>

<details>
<summary>Recover a FastAPI report when two customers picked the same ID</summary>

With [gh-fastapi-worker v1.5.0](https://github.com/primitivesystemsdev/gh-fastapi-worker/blob/3789c8b9b9c66c3bdfd0923bd7bbc9ff6f4e3f0d/README.md#install), macOS or Linux, Python 3.11–3.14 and SQLite, run `gh fastapi-worker demo`. [Try it in two terminals](https://github.com/primitivesystemsdev/gh-fastapi-worker/blob/3789c8b9b9c66c3bdfd0923bd7bbc9ff6f4e3f0d/README.md#try-it-in-two-terminals) to keep the files. With FastAPI and Pydantic 2 installed, [`gh fastapi-worker compare`](https://github.com/primitivesystemsdev/gh-fastapi-worker/blob/3789c8b9b9c66c3bdfd0923bd7bbc9ff6f4e3f0d/README.md#what-happens-if-the-process-stops-after-fastapi-sends-202) shows what survives a process exit after `202`.

In [`gh fastapi-worker recover`](https://github.com/primitivesystemsdev/gh-fastapi-worker/blob/3789c8b9b9c66c3bdfd0923bd7bbc9ff6f4e3f0d/README.md#recover-one-report-after-a-lost-202), both customers call their report `march`. Owner 2 is first in line. The worker finishes owner 1’s approved report and leaves owner 2 pending.

Already sent the invoice from the v1.5.0 terminal example? [Read the original receipt](https://github.com/primitivesystemsdev/gh-fastapi-worker/blob/3789c8b9b9c66c3bdfd0923bd7bbc9ff6f4e3f0d/README.md#read-the-sample-receipt) from the same folder and queue. You can check it without starting the worker.

- [Try the restart in your browser](https://primitivesystemsdev.github.io/examples/fastapi/#lost-202) or [ask your agent about BackgroundTasks](https://github.com/primitivesystemsdev/gh-fastapi-worker/blob/3789c8b9b9c66c3bdfd0923bd7bbc9ff6f4e3f0d/README.md#ask-a-coding-agent-about-backgroundtasks).
- [Keep your existing handlers](https://github.com/primitivesystemsdev/fastapi-background-worker/tree/53fab26b27c87a469ee08419de9882491ff1a08d#already-have-the-invoices-on-your-server), [mount the router](https://github.com/primitivesystemsdev/gh-fastapi-worker/blob/3789c8b9b9c66c3bdfd0923bd7bbc9ff6f4e3f0d/README.md#add-the-worker-to-your-app) or [finish one approved report](https://github.com/primitivesystemsdev/fastapi-background-worker/blob/53fab26b27c87a469ee08419de9882491ff1a08d/README.md#finish-one-approved-report). You can also [add a router to your app](https://github.com/primitivesystemsdev/examples/blob/main/python/first_worker/app_jobs/README.md#connect-your-existing-app) or [keep the Full Stack FastAPI Template’s sign-in](https://github.com/primitivesystemsdev/examples/blob/main/python/first_worker/full-stack-fastapi.md).
- [Download a PDF after restart](https://github.com/primitivesystemsdev/fastapi-background-worker/tree/53fab26b27c87a469ee08419de9882491ff1a08d/pdf_export), [run a forecast from a verified wheel](https://github.com/primitivesystemsdev/examples/blob/main/python/first_worker/README.md#start-from-one-verified-wheel) or [retry a CSV in Python](https://primitivesystemsdev.github.io/examples/retry/#python).
- For Django, [try the request demo](https://github.com/primitivesystemsdev/examples/releases/tag/django-request-434a48f0) and [check when enqueue blocks](https://github.com/primitivesystemsdev/examples/blob/main/python/django_invoice/request.md). For Flask, [return 202 before the worker starts](https://github.com/primitivesystemsdev/examples/blob/main/python/README.md#how-can-flask-return-202-before-the-worker-starts).

</details>

<details>
<summary>Choose where a forecast runs and check the cost before hosting</summary>

## Run a stock forecast after closing the terminal

[Run the weekly stock planner](https://primitive-stockroom.vercel.app/weekly/). Its [Web Worker](https://github.com/primitivesystemsdev/nextjs-web-worker/blob/a17f33153bc2af1fb9199b21058cff94216a7529/lib/forecast.worker.ts) stops when you close the tab. To keep the result, [save that sample locally](https://github.com/primitivesystemsdev/typescript-sdk/blob/7e56a8b20ae819c300c5425b9a6d51eed4f985be/examples/forecast/README.md#finish-after-the-app-exits). For a separate [10,000-trial example](https://github.com/primitivesystemsdev/examples/blob/ec9f7388ad5b97fbdb5bd1f9b4cb69041d7020ba/examples/first-worker-package/README.md#forecast-stock-for-a-serverless-app), keep the original request ID, job and input file. [Check the saved result](https://github.com/primitivesystemsdev/gh-first-worker/blob/0773a17a58d05d7fd4ab1c60bad77b7fb8330b54/README.md#try-a-finished-report-as-a-primitive-job) before choosing a host. If you have two queues, select the worker by name when staging with v1.10.0.

## What if my app is serverless?

If you need a managed worker, [Primitive runs TypeScript calculations](https://github.com/primitivesystemsdev/typescript-sdk/blob/7e56a8b20ae819c300c5425b9a6d51eed4f985be/examples/forecast/routes.md#try-it-in-an-existing-project) on small, non-sensitive JSON inputs. Jobs have no outbound network access.

[Try two approvals and a lost reply offline](https://github.com/primitivesystemsdev/typescript-sdk/blob/7e56a8b20ae819c300c5425b9a6d51eed4f985be/examples/forecast/routes.md#run-it-offline). Use [PostgreSQL](https://github.com/primitivesystemsdev/typescript-sdk/blob/7e56a8b20ae819c300c5425b9a6d51eed4f985be/examples/forecast/postgres.md) to keep the approved input and receipt in your app. [Review the runtime limits](https://primitivesystems.dev/limits), [compare longer jobs locally](https://github.com/primitivesystemsdev/examples/blob/ec9f7388ad5b97fbdb5bd1f9b4cb69041d7020ba/examples/first-worker-package/README.md#stage-a-job-that-takes-over-30-seconds) and get approval before spending credit. The [hosted export](https://github.com/primitivesystemsdev/examples/blob/main/docs/hosted-export.md#try-the-export-without-cloning-the-repo) uses real shared capacity. For a job that needs live network access, [choose another runtime](https://github.com/primitivesystemsdev/examples/blob/main/docs/compare.md).

[Change the worker count](https://primitivesystemsdev.github.io/examples/), [replay your timings](https://github.com/primitivesystemsdev/gh-first-worker/blob/0773a17a58d05d7fd4ab1c60bad77b7fb8330b54/README.md#will-one-worker-be-enough) or [try the planner in Gemini CLI](https://github.com/primitivesystemsdev/primitive-worker-planner/blob/1d43c44bd6d880b7a59da4ef101ecd131601623b/README.md#install-for-a-project). [Check the estimate against a real run](https://github.com/primitivesystemsdev/examples/blob/ec9f7388ad5b97fbdb5bd1f9b4cb69041d7020ba/worker-pilot/measure-exports.md).

</details>

<details>
<summary>Connect a framework, editor or coding agent</summary>

## Connect your app

[Download the six 1.35.0 guides](https://github.com/primitivesystemsdev/examples/releases/tag/skills-v1.35.0). [Next.js](https://github.com/primitivesystemsdev/nextjs-background-jobs/blob/main/skills/first-nextjs-export/SKILL.md) is separate. Try [Codex](https://github.com/primitivesystemsdev/examples/blob/main/docs/plugins.md#try-a-first-worker-in-codex), [Copilot CLI](https://github.com/primitivesystemsdev/examples/blob/main/docs/plugins.md#try-a-first-worker-in-copilot-cli) or [Claude Code](https://github.com/primitivesystemsdev/examples/blob/main/docs/plugins.md#build-a-worker-in-claude-code). [Connect the documentation server](https://github.com/primitivesystemsdev/examples/blob/main/docs/mcp-clients.md) or [recover an MCP task](https://github.com/primitivesystemsdev/examples/tree/main/examples/mcp-tasks).

## Pick your stack

- **Node.js** · [Watch a 202 turn into a result](https://primitivesystemsdev.github.io/examples/accepted/), [add a Fetch handler](https://github.com/primitivesystemsdev/examples/blob/ec9f7388ad5b97fbdb5bd1f9b4cb69041d7020ba/examples/first-job.md#let-a-web-request-start-work) or [try a report in another terminal](https://github.com/primitivesystemsdev/examples/releases/tag/report-worker-10069f7c). [Express](https://github.com/primitivesystemsdev/examples/tree/main/examples/express-export) saves a CSV, [Fastify](https://github.com/primitivesystemsdev/examples/blob/main/examples/fastify-report/README.md#upload-a-csv-from-a-form) compares uploads and [Hono](https://github.com/primitivesystemsdev/examples/tree/main/examples/stock-report) checks the owner.
- **Next.js** · [Start locally](https://github.com/primitivesystemsdev/nextjs-background-jobs#run-locally), [use an App Router session](https://github.com/primitivesystemsdev/nextjs-background-jobs/tree/6876e98c60e5b7322b6020210204fcf1de6ea67e/invoice/next) or [install from the registry](https://github.com/primitivesystemsdev/nextjs-background-jobs/blob/main/registry/README.md). [Check access](https://github.com/primitivesystemsdev/nextjs-background-jobs/blob/main/first-export.mjs), [stop updates on sign-out](https://github.com/primitivesystemsdev/nextjs-background-jobs/tree/6876e98c60e5b7322b6020210204fcf1de6ea67e/invoice/next/better-auth), [stream progress](https://github.com/primitivesystemsdev/nextjs-background-jobs/blob/6876e98c60e5b7322b6020210204fcf1de6ea67e/invoice/next/EVENTS.md) or [protect a CSV with a signed session](https://github.com/primitivesystemsdev/examples/tree/main/saas-starter).
- **TypeScript** · [Use the SDK](https://github.com/primitivesystemsdev/typescript-sdk). With shadcn, [find the registry](https://github.com/primitivesystemsdev/examples/blob/9cd4d50f8893720b43cf7afe326454cbb534cbcd/docs/shadcn.md#search-github-without-changing-the-project), [install a report](https://github.com/primitivesystemsdev/examples/blob/ec9f7388ad5b97fbdb5bd1f9b4cb69041d7020ba/examples/own-function/README.md#install-the-report-in-an-existing-app) or [test recovery](https://github.com/primitivesystemsdev/typescript-sdk#add-a-private-csv-recovery-test-to-an-existing-node-app).
- **Tool calls** · [Recover a Vercel AI SDK approval](https://github.com/primitivesystemsdev/examples/blob/ec9f7388ad5b97fbdb5bd1f9b4cb69041d7020ba/ai-sdk-worker/README.md#what-if-the-app-stops-after-approval), [resume a tool call](https://github.com/primitivesystemsdev/examples/tree/main/ai-sdk-worker) or [wake a workflow](https://github.com/primitivesystemsdev/examples/tree/main/workflow-devkit). Try [Pydantic AI invoices](https://github.com/primitivesystemsdev/examples/releases/tag/invoice-chat-a6cc7652), [chat recovery](https://github.com/primitivesystemsdev/examples/releases/tag/pydantic-chat-3120bf31) or [Genkit](https://github.com/primitivesystemsdev/examples/releases/tag/genkit-forecast-333a8638).
- **Reports** · [Approve a timesheet](https://github.com/primitivesystemsdev/examples/releases/tag/python-batch-0e1ad15e), [reopen a Streamlit forecast](https://github.com/primitivesystemsdev/examples/blob/main/python/README.md#can-a-streamlit-forecast-finish-after-the-tab-closes), [recover a restock request in Epic Stack](https://github.com/primitivesystemsdev/epic-stack-with-primitive#check-recovery-without-installing-packages) or [handle duplicate Shopify events](https://github.com/primitivesystemsdev/examples/tree/main/examples/shopify-price-event).
- **Operations** · Run a worker with [systemd](https://github.com/primitivesystemsdev/examples/blob/main/examples/own-function/systemd/README.md) or [PM2](https://github.com/primitivesystemsdev/examples/blob/main/examples/own-function/pm2/README.md). Check a [Railway schedule](https://github.com/primitivesystemsdev/examples/blob/ec9f7388ad5b97fbdb5bd1f9b4cb69041d7020ba/docs/daily-inventory.md#run-a-scheduled-report-on-railway) or [pass an ID between GitHub Actions jobs](https://github.com/primitivesystemsdev/examples/tree/main/examples/inventory-action).

</details>

<details>
<summary>Check a stalled, repeated or missing job</summary>

## Troubleshoot an existing worker

- [Check BullMQ lock renewals](https://github.com/primitivesystemsdev/worker-delay#which-bullmq-error-did-you-see).
- [Replay identical CSVs](https://primitivesystemsdev.github.io/examples/retry/) and [count committed writes](https://github.com/primitivesystemsdev/examples/blob/main/docs/retry-report.md).
- [Check the date a scheduled report actually covered](https://github.com/primitivesystemsdev/examples/blob/main/docs/daily-inventory.md#why-did-cron-succeed-when-todays-report-is-missing) or [look for missing runs in Nushell](https://github.com/nushell/nu_scripts/tree/bcc1b2328fb1fa20340951701c1fe9cf3f9e1c24/modules/primitive).

</details>

[Documentation](https://primitivesystems.dev/docs) · [Runtime limits](https://primitivesystems.dev/limits) · [Pricing](https://primitivesystems.dev/pricing) · [Support](https://primitivesystems.dev/support)
