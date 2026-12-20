<img alt="" src="https://raw.githubusercontent.com/primitivesystemsdev/.github/main/profile/primitive.png" width="56" height="56">

# Primitive

Run a TypeScript calculation outside the web request. Your app submits a job, saves the run ID and serves the verified result when the customer comes back.

**[Start with the Next.js template](https://github.com/primitivesystemsdev/nextjs-background-jobs)**

Generate a private CSV, drop the first reply and restart the app. The original browser can recover its file. A second session gets a 404. Try it on macOS or Linux with Node 24.20+ on the 24.x line and npm 11. No account or API key needed.

```sh
git clone https://github.com/primitivesystemsdev/nextjs-background-jobs.git
cd nextjs-background-jobs
npm ci --ignore-scripts
npm run check
npm run dev
```

Open [the local app](http://127.0.0.1:4470). [See what the test checks](https://github.com/primitivesystemsdev/nextjs-background-jobs#break-the-connection-after-acceptance).

## Add jobs to an existing project

| If you already use | Try |
| --- | --- |
| TypeScript or Node.js | [Submit a job and verify a download with the SDK](https://github.com/primitivesystemsdev/typescript-sdk) |
| Next.js and PostgreSQL | [Use signed sessions to protect a 100,000-row CSV](https://github.com/primitivesystemsdev/examples/tree/main/saas-starter) |
| FastAPI | [Start a TypeScript forecast from Python and reject stale results](https://github.com/primitivesystemsdev/examples/tree/main/python) |
| A queue or a scheduled worker | [Check whether a retry wrote the same export twice](https://github.com/primitivesystemsdev/examples/blob/main/docs/retry-report.md) |
| A coding agent | [Review the workload skills](https://github.com/primitivesystemsdev/examples/tree/main/skills) or [connect the read-only MCP tools](https://github.com/primitivesystemsdev/examples/blob/main/docs/mcp-clients.md) |

Primitive jobs work best when a small input drives a long calculation. The worker has no general internet access. Keep source reads and access checks in your app. If the database query itself is slow, [compare worker options](https://github.com/primitivesystemsdev/examples/blob/main/docs/compare.md) first.

[Documentation](https://primitivesystems.dev/docs) · [Runtime limits](https://primitivesystems.dev/limits) · [Pricing](https://primitivesystems.dev/pricing) · [Try a hosted retry](https://primitivesystems.dev/try) · [Support](https://primitivesystems.dev/support)
