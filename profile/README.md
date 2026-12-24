<img alt="" src="https://raw.githubusercontent.com/primitivesystemsdev/.github/main/profile/primitive.png" width="56" height="56">

# Primitive

A customer asks for a report and closes the tab. Save the request before replying, finish it in another process and let them come back for the result.

Keep quick work inline. For a slow, repeatable calculation, use the local SQLite worker when the app and worker share one machine with persistent disk. No account needed.

- **Node.js** · [Add a first background worker](https://github.com/primitivesystemsdev/examples/blob/main/docs/first-worker.md) or [use your TypeScript function](https://github.com/primitivesystemsdev/examples/blob/main/docs/first-worker.md#move-a-typescript-function-out-of-the-request).
- **FastAPI** · [Start from a working app](https://github.com/primitivesystemsdev/fastapi-background-worker) or [connect the report router to your signed-in app](https://github.com/primitivesystemsdev/examples/blob/main/python/first_worker/app_jobs/README.md#connect-your-existing-app).
- **Full Stack FastAPI Template** · [Keep your existing sign-in and add a report worker](https://github.com/primitivesystemsdev/examples/blob/main/python/first_worker/full-stack-fastapi.md).
- **Using a coding agent?** Preview the [Node.js skill](https://github.com/primitivesystemsdev/examples/blob/main/docs/plugins.md#build-a-first-csv-export-worker) or [FastAPI skill](https://github.com/primitivesystemsdev/examples/blob/main/docs/plugins.md#try-a-first-fastapi-worker) before installing it.

## Try a Node.js worker in two terminals

Start in an empty private folder outside your app with Bash or Zsh and npm 11. Check `node --version` in both terminals. Use Node 24.24+ on 24.x or 26.15.1+ on 26.x. This downloads [first-worker 0.11.0](https://github.com/primitivesystemsdev/examples/blob/78f37bb746fa1b322c924fa1c5f9df520a7dbfd5/examples/first-worker-package/README.md#run-your-first-typescript-job). Stop if `invoice-worker/` exists or setup fails.

```sh
npx --workspaces=false --ignore-scripts --yes @primitivesystemsdev/first-worker@0.11.0 --init --example &&
cd invoice-worker &&
pwd
```

Note the printed path. Review `report.mts`, `sample.json` and `first-job/job.json`, then save one request.

```sh
node first-job/worker.mjs request demo-1 < sample.json
```

Close the terminal. In a new one, return to the saved directory and check what was saved. **Lost the reply?** Use this same check. It compares the ID, exact input bytes and job definition without submitting or running the job.

```sh
node first-job/worker.mjs confirm demo-1 < sample.json
```

Read the JSON `status`. A `conflict` exits with code 0, so never chain `confirm` to `work-next` with `&&`.

- **`conflict` or error** — Stop. Check the original queue and input. Don’t submit again.
- **`pending`** — Run both lines below if no other worker is running.
- **`succeeded`** — Run only the last line.

```sh
node first-job/worker.mjs work-next --id demo-1 &&
node first-job/worker.mjs result demo-1
```

The three invoices total 250 cents. Expect `{"count":3,"total":250}`. Run `node first-job/worker.mjs summary` to see one completed job.

## Try a FastAPI worker

In a fresh copy of the [FastAPI starter](https://github.com/primitivesystemsdev/fastapi-background-worker), use Python 3.11+ and uv. The first run may download dependencies.

```sh
uv run --locked --group demo python -B test_restart.py
```

The app saves a request and exits. A separate worker finds the two invoices that add up to 125 cents. A fresh app reads the result. The test uses a temporary queue and removes it afterwards.

Use [FastAPI BackgroundTasks](https://github.com/primitivesystemsdev/examples/blob/main/python/first_worker/README.md#can-fastapi-backgroundtasks-pick-up-the-job) for short callbacks you can afford to lose when the app stops.

## Finish a report after the caller exits

- [Save a request from Node](https://github.com/primitivesystemsdev/examples/blob/main/docs/first-worker.md#queue-it-from-your-server). Keep the owner, ID and original bytes. Check access on every read. After a lost reply, use [`readJobStatusChecked(id, bytes)`](https://github.com/primitivesystemsdev/examples/blob/main/docs/first-worker.md#did-my-request-save). Stop on `unknown` or `conflict`.
- [Return HTTP 202](https://github.com/primitivesystemsdev/examples/blob/main/examples/invoice-job/route.md) after the save. From `invoice-worker/`, run `node --test route.test.mjs` before editing the report to check lost replies, changed amounts and owner access.
- [Keep the worker running](https://github.com/primitivesystemsdev/examples/blob/main/examples/own-function/README.md#choose-how-to-run-the-worker) or [use systemd](https://github.com/primitivesystemsdev/examples/blob/main/examples/own-function/systemd/README.md) on a Linux VPS.
- [Start from the Node template](https://github.com/primitivesystemsdev/node-background-worker) or [try a 100,000-row CSV export](https://github.com/primitivesystemsdev/examples/blob/main/docs/first-worker.md#keep-a-worker-you-can-edit).

**Existing queue?** Keep the original files and IDs. Installing a newer CLI won’t add `confirm` to older workers. Finish 0.6.x requests on patched Node 24 and start a fresh queue for Node 26. The Node template and SDK walkthroughs use Node 24.

**Serverless app?** Local files can disappear between calls. [Hosted TypeScript jobs](https://primitivesystems.dev/limits) take up to 256 KiB of non-sensitive JSON and have no outbound network access. Keep database reads and access checks in your app. [Compare options](https://github.com/primitivesystemsdev/examples/blob/main/docs/compare.md) or [review the free 200-row export](https://github.com/primitivesystemsdev/examples/blob/main/docs/hosted-export.md#try-the-export-without-cloning-the-repo). Get approval before running that separate example. It starts a real job on shared capacity using synthetic data.

## Connect your app

| Your stack | Working example |
| --- | --- |
| Epic Stack | [Recover a restock request with one command on Node 22.24](https://github.com/primitivesystemsdev/epic-stack-with-primitive#check-recovery-without-installing-packages). The mock runs without installing packages. |
| Shopify React Router | [Save a product price event and handle a duplicate delivery](https://github.com/primitivesystemsdev/examples/tree/main/examples/shopify-price-event) |
| Streamlit | [Recover the same forecast in a new tab](https://github.com/primitivesystemsdev/examples/blob/main/python/README.md#can-a-streamlit-forecast-finish-after-the-tab-closes) |
| TypeScript or Node.js | [Submit a job and verify a download with the SDK](https://github.com/primitivesystemsdev/typescript-sdk) |
| shadcn CLI | [Connect a report worker to a private download route](https://github.com/primitivesystemsdev/examples/blob/009df682127ecd857dcdad78ee07d402546f82e4/examples/own-function/README.md#install-the-report-in-an-existing-app) in one install, or [add a CSV recovery test](https://github.com/primitivesystemsdev/typescript-sdk#add-a-private-csv-recovery-test-to-an-existing-node-app) |
| MCP | [Connect read-only MCP tools](https://github.com/primitivesystemsdev/examples/blob/main/docs/mcp-clients.md) · [Reconnect to a worker after a server restart](https://github.com/primitivesystemsdev/examples/tree/main/examples/mcp-tasks) |
| GitHub Actions | [Pass a report ID to a later job and check the result](https://github.com/primitivesystemsdev/examples/tree/main/examples/inventory-action) |
| Express | [Stop the API, finish a CSV in a worker and download it after restart](https://github.com/primitivesystemsdev/examples/tree/main/examples/express-export) |
| Fastify | [Upload a CSV, stop the app and read the completed comparison](https://github.com/primitivesystemsdev/examples/blob/main/examples/fastify-report/README.md#upload-a-csv-from-a-form) |
| Flask | [Return 202 and let a separate CLI process finish the export](https://github.com/primitivesystemsdev/examples/blob/main/python/README.md#how-can-flask-return-202-before-the-worker-starts) |
| Hono | [Save a stock report, check the owner and handle a changed count](https://github.com/primitivesystemsdev/examples/tree/main/examples/stock-report) |
| FastAPI | [Set up the report router](https://github.com/primitivesystemsdev/examples/blob/main/python/first_worker/README.md#add-a-worker-to-an-existing-fastapi-app) or [run a forecast from a verified wheel](https://github.com/primitivesystemsdev/examples/blob/main/python/first_worker/README.md#start-from-one-verified-wheel) |
| Pydantic AI | [Approve a calculation and check it in a new chat](https://github.com/primitivesystemsdev/examples/blob/main/python/README.md#restart-the-app-immediately-after-approval) |
| Vercel AI SDK | [Ask for approval and resume a long-running tool in another session](https://github.com/primitivesystemsdev/examples/tree/main/ai-sdk-worker) |
| Vercel Workflow | [Wake a sleeping workflow to check a calculation](https://github.com/primitivesystemsdev/examples/tree/main/workflow-devkit) |
| Next.js App Router | [Use an App Router session in Next.js](https://github.com/primitivesystemsdev/nextjs-background-jobs/tree/c3c104214c82f97165c008e2fe5c8ee23f46aa96/invoice/next) · [Build a private CSV export](https://github.com/primitivesystemsdev/nextjs-background-jobs#run-locally) · [Install from the registry](https://github.com/primitivesystemsdev/nextjs-background-jobs/blob/main/registry/README.md) |
| Next.js tests | [Check duplicate deliveries and owner access](https://github.com/primitivesystemsdev/nextjs-background-jobs/blob/main/first-export.mjs) or [give your coding agent the local export guide](https://github.com/primitivesystemsdev/nextjs-background-jobs/blob/main/skills/first-nextjs-export/SKILL.md) |
| Next.js and PostgreSQL | [Use signed sessions to protect a 100,000-row CSV](https://github.com/primitivesystemsdev/examples/tree/main/saas-starter) |

## Troubleshoot an existing worker

| Symptom | First check |
| --- | --- |
| BullMQ reports a stalled job | [Compare timer delays with lock renewal errors](https://github.com/primitivesystemsdev/worker-delay#which-bullmq-error-did-you-see) on the worker that started the job. |
| A retry produced an identical CSV | [Count committed writes](https://github.com/primitivesystemsdev/examples/blob/main/docs/retry-report.md). Two writes can produce the same bytes. |
| Cron succeeded but today's report is missing | [Check the promised date in Postgres](https://github.com/primitivesystemsdev/examples/blob/main/docs/daily-inventory.md#why-did-cron-succeed-when-todays-report-is-missing). An older report may have finished instead. |

Already running jobs? [Check for missing or repeated runs offline in Nushell](https://github.com/nushell/nu_scripts/tree/bcc1b2328fb1fa20340951701c1fe9cf3f9e1c24/modules/primitive).

[Documentation](https://primitivesystems.dev/docs) · [Runtime limits](https://primitivesystems.dev/limits) · [Pricing](https://primitivesystems.dev/pricing) · [Try a hosted retry](https://primitivesystems.dev/try) · [Support](https://primitivesystems.dev/support)
