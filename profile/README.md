<img alt="" src="https://raw.githubusercontent.com/primitivesystemsdev/.github/main/profile/primitive.png" width="56" height="56">

# Primitive

Run a TypeScript calculation outside the web request. Your app submits a job, saves the run ID and serves the verified result when the customer comes back.

## Troubleshoot an existing worker

| Symptom | First check |
| --- | --- |
| BullMQ reports a stalled job | [Compare timer delays with lock renewal errors](https://github.com/primitivesystemsdev/worker-delay#which-bullmq-error-did-you-see) on the worker that started the job. |
| A retry produced an identical CSV | [Count committed writes](https://github.com/primitivesystemsdev/examples/blob/main/docs/retry-report.md). Two writes can produce the same bytes. |
| Cron succeeded but today's report is missing | [Check the promised date in Postgres](https://github.com/primitivesystemsdev/examples/blob/main/docs/daily-inventory.md#why-did-cron-succeed-when-todays-report-is-missing). An older report may have finished instead. |

## Start a new app

**[Start with the Next.js template](https://github.com/primitivesystemsdev/nextjs-background-jobs)**

Generate a private CSV, drop the first reply and restart the app. The original browser can recover its file. A second session gets a 404. Use Node 24.20+ on the 24.x line on macOS or Linux. No account or API key needed.

**npm 12 or no URL dependencies** · [Build a separate app with the npm SDK](https://github.com/primitivesystemsdev/nextjs-background-jobs/blob/main/registry/README.md). It verifies the SDK runtime and types and tests recovery. It omits the CLI.

**npm 11 with signed SDK and CLI archives** · The commands below also validate the job.

Before running the commands, [check the publisher fingerprint and verifier digest](https://github.com/primitivesystemsdev/nextjs-background-jobs#run-locally) against the installation guide and an independent trusted source.

```sh
git clone https://github.com/primitivesystemsdev/nextjs-background-jobs.git &&
cd nextjs-background-jobs &&
npm ci --ignore-scripts &&
npm run check &&
npm run dev
```

Open [the local app](http://127.0.0.1:4470). [See what the test checks](https://github.com/primitivesystemsdev/nextjs-background-jobs#break-the-connection-after-acceptance).

## Add jobs to an existing project

| If you already use | Try |
| --- | --- |
| TypeScript or Node.js | [Submit a job and verify a download with the SDK](https://github.com/primitivesystemsdev/typescript-sdk) |
| Next.js and PostgreSQL | [Use signed sessions to protect a 100,000-row CSV](https://github.com/primitivesystemsdev/examples/tree/main/saas-starter) |
| FastAPI | [Start a TypeScript forecast from Python and reject stale results](https://github.com/primitivesystemsdev/examples/tree/main/python) |
| A coding agent | [Review the workload skills](https://github.com/primitivesystemsdev/examples/tree/main/skills) or [connect the read-only MCP tools](https://github.com/primitivesystemsdev/examples/blob/main/docs/mcp-clients.md) |

Primitive jobs work best when a small input drives a long calculation. The worker has no general internet access. Keep source reads and access checks in your app. If the database query itself is slow, [compare worker options](https://github.com/primitivesystemsdev/examples/blob/main/docs/compare.md) first.

[Documentation](https://primitivesystems.dev/docs) · [Runtime limits](https://primitivesystems.dev/limits) · [Pricing](https://primitivesystems.dev/pricing) · [Try a hosted retry](https://primitivesystems.dev/try) · [Support](https://primitivesystems.dev/support)
