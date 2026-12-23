<img alt="" src="https://raw.githubusercontent.com/primitivesystemsdev/.github/main/profile/primitive.png" width="56" height="56">

# Primitive

Primitive runs TypeScript background jobs. Your server saves the request, returns an ID and lets the customer come back for the result.

## Adding your first background worker?

**[Build a private CSV export in Next.js](https://github.com/primitivesystemsdev/nextjs-background-jobs)**. Start with a local exercise using Node 24.20+ on the 24.x line. No account, API key or npm install is needed. Review [the script](https://github.com/primitivesystemsdev/nextjs-background-jobs/blob/main/first-export.mjs) before running it.

```sh
git clone https://github.com/primitivesystemsdev/nextjs-background-jobs.git &&
cd nextjs-background-jobs &&
node first-export.mjs
```

Two worker threads process the same request in turn. Expect **one saved CSV**, 4,107 verified bytes and a denied read for another owner. The threads share the app’s lifetime.

- **Test a restart.** Follow the [signed setup checks](https://github.com/primitivesystemsdev/nextjs-background-jobs#run-locally) before running `node setup.mjs --check` with npm 11 on macOS or Linux. The app recovers after a lost reply. With npm 12 or a policy against URL dependencies, use the [registry setup](https://github.com/primitivesystemsdev/nextjs-background-jobs/blob/main/registry/README.md).
- **Try a hosted job.** [Verify a free sample](https://github.com/primitivesystemsdev/examples/blob/main/docs/hosted-export.md) with a deliberate worker crash, one retry and a checked download. It uses separate synthetic data and limited shared capacity.
- **Working with a coding agent?** Review the [first export skill](https://github.com/primitivesystemsdev/nextjs-background-jobs/blob/main/skills/first-nextjs-export/SKILL.md) or [connect the read-only MCP tools](https://github.com/primitivesystemsdev/examples/blob/main/docs/mcp-clients.md).

## Connect your app

Primitive fits a long calculation driven by a small input. The worker has no general internet access. Keep database reads and access checks in your app. If the query itself is slow, [compare worker options](https://github.com/primitivesystemsdev/examples/blob/main/docs/compare.md) first.

| Your stack | Working example |
| --- | --- |
| TypeScript or Node.js | [Submit a job and verify a download with the SDK](https://github.com/primitivesystemsdev/typescript-sdk) |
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
