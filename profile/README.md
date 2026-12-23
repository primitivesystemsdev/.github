<img alt="" src="https://raw.githubusercontent.com/primitivesystemsdev/.github/main/profile/primitive.png" width="56" height="56">

# Primitive

Primitive runs TypeScript background jobs. Your server saves the request, returns an ID and lets the customer come back for the result.

## Adding your first background worker?

A customer clicks **Export** and closes the tab. Can a different process finish the file?

[Start a SQLite worker](https://github.com/primitivesystemsdev/examples/blob/main/docs/first-worker.md#keep-a-worker-you-can-edit) with Node 24.20+ on the 24.x line, npm 11 and Git. [Review the pinned code](https://github.com/primitivesystemsdev/examples/tree/5a9572991fe3c727ab123593cda1c174cee1b924/examples/first-export) first. In a private directory outside any workspace package patterns, the command downloads the example and creates a new `first-export` directory. It stops if the directory already exists.

```sh
npm exec --workspaces=false --yes --ignore-scripts --package=github:primitivesystemsdev/examples#5a9572991fe3c727ab123593cda1c174cee1b924 -- primitive-first-worker --init &&
cd first-export &&
node worker.mjs request november 2026-11 &&
node worker.mjs work-next &&
node worker.mjs status november
```

The worker finds the request in SQLite and saves a **100,000-row CSV**. Run `node worker.mjs work-next` again. It reports `idle`. Try `node --test worker.test.mjs` to race two workers and lose a reply. All eight checks run locally without an account.

- **Using Next.js?** [Build a private CSV export](https://github.com/primitivesystemsdev/nextjs-background-jobs). The [local exercise](https://github.com/primitivesystemsdev/nextjs-background-jobs/blob/main/first-export.mjs) checks that another owner cannot read the file.
- **Test a restart.** Follow the [signed setup checks](https://github.com/primitivesystemsdev/nextjs-background-jobs#run-locally) before running `node setup.mjs --check` with npm 11 on macOS or Linux. The app recovers after a lost reply. With npm 12 or a policy against URL dependencies, use the [registry setup](https://github.com/primitivesystemsdev/nextjs-background-jobs/blob/main/registry/README.md).
- **Try a hosted job.** [Verify a free sample](https://github.com/primitivesystemsdev/examples/blob/main/docs/hosted-export.md) with a deliberate worker crash, one retry and a checked download. It uses separate synthetic data and limited shared capacity.
- **Working with a coding agent?** Review the [Node.js CSV skill](https://github.com/primitivesystemsdev/examples/blob/main/skills/first-node-csv-worker/SKILL.md), the [Next.js export skill](https://github.com/primitivesystemsdev/nextjs-background-jobs/blob/main/skills/first-nextjs-export/SKILL.md) or [connect the read-only MCP tools](https://github.com/primitivesystemsdev/examples/blob/main/docs/mcp-clients.md).

## Connect your app

Primitive fits a long calculation driven by a small input. The worker has no general internet access. Keep database reads and access checks in your app. If the query itself is slow, [compare worker options](https://github.com/primitivesystemsdev/examples/blob/main/docs/compare.md) first.

| Your stack | Working example |
| --- | --- |
| TypeScript or Node.js | [Submit a job and verify a download with the SDK](https://github.com/primitivesystemsdev/typescript-sdk) |
| shadcn CLI | [Add a CSV recovery test to an existing Node app](https://github.com/primitivesystemsdev/typescript-sdk#add-a-private-csv-recovery-test-to-an-existing-node-app) |
| MCP | [Reconnect to a worker after a server restart](https://github.com/primitivesystemsdev/examples/tree/main/examples/mcp-tasks) |
| GitHub Actions | [Pass a report ID to a later job and check the result](https://github.com/primitivesystemsdev/examples/tree/main/examples/inventory-action) |
| Hono | [Return HTTP 202 and recover a lost receipt](https://github.com/primitivesystemsdev/examples/tree/main/hono) |
| FastAPI | [Start a TypeScript forecast from Python and recover it after a restart](https://github.com/primitivesystemsdev/examples/tree/main/python) |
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
