<img alt="" src="https://raw.githubusercontent.com/primitivesystemsdev/.github/main/profile/primitive.png" width="56" height="56">

# Primitive

What happens if the server saves a request and the caller never gets the reply? With Primitive you can repeat the request, find the same job and finish it in a separate process.

Use the local SQLite worker when your app and worker share one machine with persistent disk. For a long TypeScript calculation on a serverless app, [check the hosted limits](https://primitivesystems.dev/limits). A hosted job gets up to 256 KiB of input and runs without outbound network access. Your local queue stays on your machine.

## Adding your first background worker?

Try a TypeScript worker in a fresh private folder. Use Node 24.24+ on 24.x or 26.15.1+ on 26.x with npm 11. Check `node --version` in both terminals. npm downloads [first-worker 0.9.0](https://github.com/primitivesystemsdev/examples/blob/3faa6a3e27116377d861639d9469af1fa2569dec/examples/first-worker-package/README.md#run-your-first-typescript-job). The example runs locally without an account. Stop if `invoice-worker/` exists or a command fails.

```sh
npx --workspaces=false --ignore-scripts --yes @primitivesystemsdev/first-worker@0.9.0 --init --example &&
cd invoice-worker &&
pwd
```

Save the printed path. Review `report.mts` and `first-job/job.json`. Preview adds three invoice amounts in cents. The next command saves the input in SQLite.

```sh
node first-job/worker.mjs preview < sample.json &&
node first-job/worker.mjs request demo-1 < sample.json
```

Lost the reply? Repeat just the `request` line with `demo-1` and the same input bytes. If you change the amounts, use a new ID. If the request fails, stop.

After `pending`, close the terminal. Open another one in the directory you saved. Check how many requests are waiting, then finish this invoice. If the receipt already says `succeeded`, run just the `result` line.

```sh
node first-job/worker.mjs summary &&
node first-job/worker.mjs work-next --id demo-1 &&
node first-job/worker.mjs result demo-1
```

In this fresh queue, expect `{"pending":1,"completed":0}` and then the same `{"count":3,"total":250}` as the preview. Run `node first-job/worker.mjs summary` again to see one completed request. [Counts cover the whole queue](https://github.com/primitivesystemsdev/examples/blob/3faa6a3e27116377d861639d9469af1fa2569dec/examples/first-worker-package/README.md#how-many-jobs-are-left). Use the original ID to check an individual job.

In a real app, keep a sum this small inline. Move a slow report to the worker when it needs to finish after the caller exits.

For HTTP, run `node --test route.test.mjs` in `invoice-worker/` before editing the report. The [generated handler](https://github.com/primitivesystemsdev/examples/blob/3faa6a3e27116377d861639d9469af1fa2569dec/examples/invoice-job/route.md) saves the request before returning 202. Retry with a different amount under the same ID and it returns 409.

- **Have a function already?** [Queue your own report](#finish-a-report-after-the-caller-exits). Later, you can [run the worker from your editor or dev server](https://github.com/primitivesystemsdev/examples/blob/main/examples/own-function/README.md#choose-how-to-run-the-worker).
- **Prefer to clone a repo?** [Use the Node.js template](https://github.com/primitivesystemsdev/node-background-worker) to build a CSV worker without an npm install.
- **Python?** [Run a local FastAPI worker](https://github.com/primitivesystemsdev/examples/tree/main/python/first_worker) or [download the wheel](https://github.com/primitivesystemsdev/examples/releases/tag/python-worker-db3a27de) to finish a forecast and recover a lost reply.
- **Next.js?** [Connect the invoice handler to an App Router session](https://github.com/primitivesystemsdev/nextjs-background-jobs/tree/c3c104214c82f97165c008e2fe5c8ee23f46aa96/invoice/next) or [build a private CSV export](https://github.com/primitivesystemsdev/nextjs-background-jobs#run-locally) with signed setup checks. A [registry setup](https://github.com/primitivesystemsdev/nextjs-background-jobs/blob/main/registry/README.md) is also available.
- **Coding agent?** [Preview the worker skill with GitHub CLI](https://github.com/primitivesystemsdev/examples/blob/main/docs/plugins.md#build-a-first-csv-export-worker). [Read-only MCP tools](https://github.com/primitivesystemsdev/examples/blob/main/docs/mcp-clients.md) are also available.

Finish requests saved by 0.6.x on patched Node 24 with the original files. To start on Node 26, give new work a separate queue. The Node template and SDK walkthroughs still use Node 24.

## Finish a report after the caller exits

<details>
<summary>Use a TypeScript function from your app</summary>

If you cloned our examples, start in [`examples/own-function`](https://github.com/primitivesystemsdev/examples/tree/main/examples/own-function), or substitute your app's path, export name and sample file. Use a trusted, repeatable ESM function that Node can load directly. In a CommonJS package, use `.mts` for TypeScript. Keep each JSON input and output within 256 KiB.

```sh
npx --workspaces=false --ignore-scripts --yes @primitivesystemsdev/first-worker@0.9.0 --init --from ./src/report.ts#buildReport --name reports &&
node first-job-reports/worker.mjs request report-1 < sample.json
```

`--name reports` creates a queue in `first-job-reports/`. Use `report-1` here. The installer prints a separate example with `demo-1`. When you see `pending`, close the terminal. Open another in the same directory to finish the request and read its result.

```sh
node first-job-reports/worker.mjs work-next --id report-1 &&
node first-job-reports/worker.mjs result report-1
```

The sample reports a p95 latency of **260 ms** and two requests over budget. From a Node handler, import `requestJob` from `./first-job-reports/client.mjs`. [Keep the queue, ID and original bytes together for retries](https://github.com/primitivesystemsdev/examples/blob/main/docs/first-worker.md#run-an-edited-or-second-function).

To keep picking up new reports on macOS or Linux, leave this running in its own terminal.

```sh
node first-job-reports/worker.mjs serve
```

Run one process per queue on the app's private local disk. Ctrl-C lets an active job finish. For the default `first-job/` directory on a Linux VPS, [use the systemd user unit](https://github.com/primitivesystemsdev/examples/blob/main/examples/own-function/systemd/README.md).

</details>

<details>
<summary>Try a 100,000-row CSV export without writing a function</summary>

Start in an empty private folder outside any npm workspace.

```sh
npx --workspaces=false --ignore-scripts --yes @primitivesystemsdev/first-worker@0.9.0 --init &&
cd first-export &&
node worker.mjs request november 2026-11 &&
node worker.mjs summary &&
node worker.mjs work november &&
(set -C && node worker.mjs csv november > november.csv)
```

The count should show one pending export before the worker runs. Open `november.csv` in that directory. Run `node worker.mjs work-next` and expect `idle`. [Keep the worker and edit the export](https://github.com/primitivesystemsdev/examples/blob/main/docs/first-worker.md#keep-a-worker-you-can-edit).

</details>

**Want to try a hosted job?** [Review the free 200-row export](https://github.com/primitivesystemsdev/examples/blob/main/docs/hosted-export.md#try-the-export-without-cloning-the-repo). That separate command starts a real job on shared capacity using synthetic data. It checks the download after a crash and retry.

## Connect your app

Hosted jobs run without outbound network access. Send a small input for a long calculation. Keep database reads and access checks in your app. If the query itself is slow, [compare worker options](https://github.com/primitivesystemsdev/examples/blob/main/docs/compare.md) first.

| Your stack | Working example |
| --- | --- |
| Epic Stack | [Recover a restock request with one command on Node 22.24](https://github.com/primitivesystemsdev/epic-stack-with-primitive#check-recovery-without-installing-packages). The mock runs without installing packages. |
| Shopify React Router | [Save a product price event and handle a duplicate delivery](https://github.com/primitivesystemsdev/examples/tree/main/examples/shopify-price-event) |
| Streamlit | [Recover the same forecast in a new tab](https://github.com/primitivesystemsdev/examples/blob/main/python/README.md#can-a-streamlit-forecast-finish-after-the-tab-closes) |
| TypeScript or Node.js | [Submit a job and verify a download with the SDK](https://github.com/primitivesystemsdev/typescript-sdk) |
| shadcn CLI | [Connect a report worker to a private download route](https://github.com/primitivesystemsdev/examples/blob/009df682127ecd857dcdad78ee07d402546f82e4/examples/own-function/README.md#install-the-report-in-an-existing-app) in one install, or [add a CSV recovery test](https://github.com/primitivesystemsdev/typescript-sdk#add-a-private-csv-recovery-test-to-an-existing-node-app) |
| MCP | [Reconnect to a worker after a server restart](https://github.com/primitivesystemsdev/examples/tree/main/examples/mcp-tasks) |
| GitHub Actions | [Pass a report ID to a later job and check the result](https://github.com/primitivesystemsdev/examples/tree/main/examples/inventory-action) |
| Express | [Stop the API, finish a CSV in a worker and download it after restart](https://github.com/primitivesystemsdev/examples/tree/main/examples/express-export) |
| Fastify | [Upload a CSV, stop the app and read the completed comparison](https://github.com/primitivesystemsdev/examples/blob/main/examples/fastify-report/README.md#upload-a-csv-from-a-form) |
| Flask | [Return 202 and let a separate CLI process finish the export](https://github.com/primitivesystemsdev/examples/blob/main/python/README.md#how-can-flask-return-202-before-the-worker-starts) |
| Hono | [Save a stock report, check the owner and handle a changed count](https://github.com/primitivesystemsdev/examples/tree/main/examples/stock-report) |
| FastAPI | [Start a TypeScript forecast from Python and recover it after a restart](https://github.com/primitivesystemsdev/examples/tree/main/python) |
| Pydantic AI | [Approve a calculation and check it in a new chat](https://github.com/primitivesystemsdev/examples/blob/main/python/README.md#restart-the-app-immediately-after-approval) |
| Vercel AI SDK | [Ask for approval and resume a long-running tool in another session](https://github.com/primitivesystemsdev/examples/tree/main/ai-sdk-worker) |
| Vercel Workflow | [Wake a sleeping workflow to check a calculation](https://github.com/primitivesystemsdev/examples/tree/main/workflow-devkit) |
| Next.js App Router | [Check duplicate deliveries and owner access](https://github.com/primitivesystemsdev/nextjs-background-jobs/blob/main/first-export.mjs) or [give your coding agent the local export guide](https://github.com/primitivesystemsdev/nextjs-background-jobs/blob/main/skills/first-nextjs-export/SKILL.md) |
| Next.js and PostgreSQL | [Use signed sessions to protect a 100,000-row CSV](https://github.com/primitivesystemsdev/examples/tree/main/saas-starter) |

## Troubleshoot an existing worker

| Symptom | First check |
| --- | --- |
| BullMQ reports a stalled job | [Compare timer delays with lock renewal errors](https://github.com/primitivesystemsdev/worker-delay#which-bullmq-error-did-you-see) on the worker that started the job. |
| A retry produced an identical CSV | [Count committed writes](https://github.com/primitivesystemsdev/examples/blob/main/docs/retry-report.md). Two writes can produce the same bytes. |
| Cron succeeded but today's report is missing | [Check the promised date in Postgres](https://github.com/primitivesystemsdev/examples/blob/main/docs/daily-inventory.md#why-did-cron-succeed-when-todays-report-is-missing). An older report may have finished instead. |

Already running jobs? [Check for missing or repeated runs offline in Nushell](https://github.com/nushell/nu_scripts/tree/bcc1b2328fb1fa20340951701c1fe9cf3f9e1c24/modules/primitive).

[Documentation](https://primitivesystems.dev/docs) · [Runtime limits](https://primitivesystems.dev/limits) · [Pricing](https://primitivesystems.dev/pricing) · [Try a hosted retry](https://primitivesystems.dev/try) · [Support](https://primitivesystems.dev/support)
