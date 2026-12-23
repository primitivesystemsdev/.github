<img alt="" src="https://raw.githubusercontent.com/primitivesystemsdev/.github/main/profile/primitive.png" width="56" height="56">

# Primitive

Primitive runs TypeScript background jobs. Your server saves the request, returns an ID and lets the customer come back for the result.

## Adding your first background worker?

A customer clicks **Export** and closes the tab. Can a different process finish the file?

**Starting a new project?** [Use the Node.js template](https://github.com/primitivesystemsdev/node-background-worker). Save a request, close the terminal and let the next process find it. The tests run on Node 24.20+ (24.x) without an npm install. In VS Code you can also run the November export from the task menu.

**Already have a report function?** [Run it in a separate Node process](https://github.com/primitivesystemsdev/examples/blob/main/docs/first-worker.md#move-a-typescript-function-out-of-the-request). Then [call `requestJob` from your Node handler](https://github.com/primitivesystemsdev/examples/blob/main/examples/own-function/README.md#serve-a-report-from-a-node-app).

**Try an export without writing code.** Run the [SQLite worker from npm](https://www.npmjs.com/package/@primitivesystemsdev/first-worker/v/0.3.0) with Node 24.20+ on the 24.x line and npm 11. In a monorepo, choose a private directory where `first-export` won't match a workspace pattern. `--workspaces=false` keeps npm in the directory you chose. The command stops if `first-export` already exists.

```sh
npx --workspaces=false --ignore-scripts --yes @primitivesystemsdev/first-worker@0.3.0 --init &&
cd first-export &&
node worker.mjs request november 2026-11 &&
node worker.mjs work-next &&
node worker.mjs status november
```

The worker finds the request in SQLite and saves a **100,000-row CSV**. Run `node worker.mjs work-next` again and it reports `idle`. Run `node --test worker.test.mjs` to race two workers and lose a reply. Everything runs locally without an account. [Review the worker or use the GitHub installer](https://github.com/primitivesystemsdev/examples/blob/main/docs/first-worker.md#keep-a-worker-you-can-edit).

- **Using Next.js?** [Build a private CSV export](https://github.com/primitivesystemsdev/nextjs-background-jobs). The [local exercise](https://github.com/primitivesystemsdev/nextjs-background-jobs/blob/main/first-export.mjs) checks that another owner cannot read the file.
- **Test a restart.** Follow the [signed setup checks](https://github.com/primitivesystemsdev/nextjs-background-jobs#run-locally) before running `node setup.mjs --check` with npm 11 on macOS or Linux. The app recovers after a lost reply. With npm 12 or a policy against URL dependencies, use the [registry setup](https://github.com/primitivesystemsdev/nextjs-background-jobs/blob/main/registry/README.md).
- **Try a hosted job.** [Verify a free sample](https://github.com/primitivesystemsdev/examples/blob/main/docs/hosted-export.md) with a deliberate worker crash, one retry and a checked download. It uses separate synthetic data and limited shared capacity.
- **Working with a coding agent?** Preview and install the [first-worker guide](https://github.com/primitivesystemsdev/examples/releases/tag/skills-v1.2.0) with GitHub CLI. You can also review the [Node.js CSV skill](https://github.com/primitivesystemsdev/examples/blob/main/skills/first-node-csv-worker/SKILL.md), the [Next.js export skill](https://github.com/primitivesystemsdev/nextjs-background-jobs/blob/main/skills/first-nextjs-export/SKILL.md) or [connect the read-only MCP tools](https://github.com/primitivesystemsdev/examples/blob/main/docs/mcp-clients.md).

## Connect your app

Primitive fits a long calculation driven by a small input. The worker has no general internet access. Keep database reads and access checks in your app. If the query itself is slow, [compare worker options](https://github.com/primitivesystemsdev/examples/blob/main/docs/compare.md) first.

| Your stack | Working example |
| --- | --- |
| TypeScript or Node.js | [Submit a job and verify a download with the SDK](https://github.com/primitivesystemsdev/typescript-sdk) |
| shadcn CLI | [Add a report worker and a private download route](https://github.com/primitivesystemsdev/examples/blob/6c707067531dfcb5cb460b541d7c6bc80eafab07/examples/own-function/README.md#install-the-report-in-an-existing-app) in one install, or [add a CSV recovery test](https://github.com/primitivesystemsdev/typescript-sdk#add-a-private-csv-recovery-test-to-an-existing-node-app) |
| MCP | [Reconnect to a worker after a server restart](https://github.com/primitivesystemsdev/examples/tree/main/examples/mcp-tasks) |
| GitHub Actions | [Pass a report ID to a later job and check the result](https://github.com/primitivesystemsdev/examples/tree/main/examples/inventory-action) |
| Express | [Stop the API, finish a CSV in a worker and download it after restart](https://github.com/primitivesystemsdev/examples/tree/main/examples/express-export) |
| Flask | [Return 202 and let a separate CLI process finish the export](https://github.com/primitivesystemsdev/examples/blob/main/python/README.md#how-can-flask-return-202-before-the-worker-starts) |
| Hono | [Return HTTP 202 and recover a lost receipt](https://github.com/primitivesystemsdev/examples/tree/main/hono) |
| FastAPI | [Create an editable project with `uvx`](https://github.com/primitivesystemsdev/examples/blob/main/python/first_worker/README.md#create-an-editable-project) or [start a TypeScript forecast from Python and recover it after a restart](https://github.com/primitivesystemsdev/examples/tree/main/python) |
| Pydantic AI | [Approve a calculation and check it in a new chat](https://github.com/primitivesystemsdev/examples/blob/main/python/README.md#restart-the-app-immediately-after-approval) |
| Vercel AI SDK | [Ask for approval and resume a long-running tool in another session](https://github.com/primitivesystemsdev/examples/tree/main/ai-sdk-worker) |
| Vercel Workflow | [Wake a sleeping workflow to check a calculation](https://github.com/primitivesystemsdev/examples/tree/main/workflow-devkit) |
| Next.js and PostgreSQL | [Use signed sessions to protect a 100,000-row CSV](https://github.com/primitivesystemsdev/examples/tree/main/saas-starter) |

## Troubleshoot an existing worker

| Symptom | First check |
| --- | --- |
| BullMQ reports a stalled job | [Compare timer delays with lock renewal errors](https://github.com/primitivesystemsdev/worker-delay#which-bullmq-error-did-you-see) on the worker that started the job. |
| A retry produced an identical CSV | [Count committed writes](https://github.com/primitivesystemsdev/examples/blob/main/docs/retry-report.md). Two writes can produce the same bytes. |
| Cron succeeded but today's report is missing | [Check the promised date in Postgres](https://github.com/primitivesystemsdev/examples/blob/main/docs/daily-inventory.md#why-did-cron-succeed-when-todays-report-is-missing). An older report may have finished instead. |

[Documentation](https://primitivesystems.dev/docs) · [Runtime limits](https://primitivesystems.dev/limits) · [Pricing](https://primitivesystems.dev/pricing) · [Try a hosted retry](https://primitivesystems.dev/try) · [Support](https://primitivesystems.dev/support)
