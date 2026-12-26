<img alt="" src="https://raw.githubusercontent.com/primitivesystemsdev/.github/main/profile/primitive.png" width="56" height="56">

# Primitive

Primitive runs TypeScript jobs after a serverless request ends. Give it a calculation that can run without network access and a small, non-sensitive JSON input.

**Does your first worker need to keep running after the tab closes?**

[Try the weekly stock planner](https://primitive-stockroom.vercel.app/weekly/). Select **Run 5,000 trials**. In the sample, 199 units cover at least 90% of the simulated four-week totals. With 180 units on hand, that leaves a gap of 19.

- **While the tab is open**, a [Web Worker](https://github.com/primitivesystemsdev/nextjs-web-worker/blob/a17f33153bc2af1fb9199b21058cff94216a7529/lib/forecast.worker.ts) runs the forecast on your device. Closing the tab stops it.
- **On one machine**, [save the same sample in SQLite](https://github.com/primitivesystemsdev/typescript-sdk/blob/7e56a8b20ae819c300c5425b9a6d51eed4f985be/examples/forecast/README.md#finish-after-the-app-exits). A separate process can finish it after the app exits. Both need access to the same persistent disk.
- **In a serverless app**, [save the request in PostgreSQL with Next.js](https://github.com/primitivesystemsdev/typescript-sdk/blob/7e56a8b20ae819c300c5425b9a6d51eed4f985be/examples/forecast/next.md#add-the-example). The owner can review the price, approve one Primitive run and [check the saved result](#what-if-my-app-is-serverless) from another device.

## Try a local worker with an invoice

The app saves three amounts and exits before reading the reply. A worker totals them. Check the result without submitting again.

Use GitHub CLI on macOS or Linux and Node 24.24+ on 24.x or 26.15.1+ on 26.x. Check `gh extension list` first. If `primitivesystemsdev/gh-first-worker` is missing, [review v1.7.0](https://github.com/primitivesystemsdev/gh-first-worker/releases/tag/v1.7.0) and install it.

```sh
gh extension install primitivesystemsdev/gh-first-worker --pin v1.7.0
```

With [v1.4.0 through v1.7.0](https://github.com/primitivesystemsdev/gh-first-worker/blob/c5898314fbe5a21f2b78366edaea517e7485e34d/README.md#install) installed, run the demo offline.

```sh
gh first-worker demo
```

Expect `pending`, then `succeeded` and a total of 250 cents. The demo removes its temporary queue.

Want the worker ready before the request arrives? With v1.7.0 (`c5898314`), run `gh first-worker demo --wait`. Look for `"workerReadyBeforeRequest":true` and one completed job. To keep the files, [run it in two terminals](https://github.com/primitivesystemsdev/gh-first-worker/blob/c5898314fbe5a21f2b78366edaea517e7485e34d/README.md#run-the-waiting-worker-yourself) or [try a stock forecast](#run-a-stock-forecast-after-closing-the-terminal).

## Add your first worker

- **Serverless TypeScript** · [Try the two routes](https://github.com/primitivesystemsdev/typescript-sdk/blob/7e56a8b20ae819c300c5425b9a6d51eed4f985be/examples/forecast/routes.md#try-it-in-an-existing-project) with a coding agent or shadcn. Test a double click and a lost reply locally.
- **Coding agent** · [Try one invoice before installing the TypeScript worker guide](https://github.com/primitivesystemsdev/gh-first-worker/blob/58136c3a8e1d1137f574e131f9ab0f7aabcef3a2/README.md#try-a-report-with-a-coding-agent). Or [choose a guide for Node.js, FastAPI, Django, Pydantic AI or Next.js](https://primitivesystemsdev.github.io/examples/skills/). You can also [download the 1.31.0 guides](https://github.com/primitivesystemsdev/examples/releases/tag/skills-v1.31.0). Next.js has a separate download. [Recover an approved tool call](https://github.com/primitivesystemsdev/examples/blob/f04a020fe17afd2e8c4468ddc2bcfb1386189059/ai-sdk-worker/README.md#what-if-the-app-stops-after-approval) after the app closes.
- **Your TypeScript function** · [Try trusted code before setup](https://github.com/primitivesystemsdev/gh-first-worker/blob/c5898314fbe5a21f2b78366edaea517e7485e34d/README.md#try-your-function-before-setup) with `gh first-worker try` in v1.5.0 through v1.7.0. Use synthetic input. The function runs with your permissions. Then [move it out of the request](https://github.com/primitivesystemsdev/examples/blob/main/docs/first-worker.md#move-a-typescript-function-out-of-the-request) on one machine.
- **VS Code** · Run `gh first-worker invoice --vscode` in an empty folder. [Save a job](https://github.com/primitivesystemsdev/gh-first-worker/blob/c5898314fbe5a21f2b78366edaea517e7485e34d/README.md#try-a-worker-in-vs-code), close the editor and check the same invoice later. No npm required.
- **Queue time** · A 15-second report takes 62 seconds if it waits 47 in the queue. [Change the worker count in your browser](https://primitivesystemsdev.github.io/examples/) or [replay your timings](https://github.com/primitivesystemsdev/gh-first-worker/blob/c5898314fbe5a21f2b78366edaea517e7485e34d/README.md#will-one-worker-be-enough) with GitHub CLI. Then [check the estimate against a real run](https://github.com/primitivesystemsdev/examples/blob/f415f17306d16ba444454a58d2aa19ae55582b37/worker-pilot/measure-exports.md).

## Pick your stack

- **Node.js** · [Finish a report in another terminal](https://github.com/primitivesystemsdev/examples/releases/tag/report-worker-10069f7c) with just Node. [Export a CSV](https://github.com/primitivesystemsdev/node-background-worker/tree/eb38b9d9165ba781038dfdf7103ea928cd397c19#start-here) or [test your own function](https://github.com/primitivesystemsdev/node-background-worker/tree/eb38b9d9165ba781038dfdf7103ea928cd397c19#test-your-own-function-without-draining-the-queue) while pending jobs stay in the queue.
- **Python** · [Retry a CSV write after losing the reply](https://primitivesystemsdev.github.io/examples/retry/#python) and count the saved copies. Or [approve a timesheet and finish it after a restart](https://github.com/primitivesystemsdev/examples/releases/tag/python-batch-0e1ad15e) with SQLite.
- **Django** · [Run the Django 6.1.4 request demo](https://github.com/primitivesystemsdev/examples/releases/tag/django-request-434a48f0). See [when `enqueue()` blocks your view](https://github.com/primitivesystemsdev/examples/blob/main/python/django_invoice/request.md) and recover an invoice match after losing the reply.
- **FastAPI** · [See what survives a restart after HTTP 202](https://primitivesystemsdev.github.io/examples/fastapi/). [With the Python extension](https://github.com/primitivesystemsdev/gh-fastapi-worker/blob/a719222ab94e42b4eafa2e36e28f0df45882bdf4/README.md#install), run `gh fastapi-worker demo` without FastAPI. v1.2.0 adds a standalone runner you can [try in two terminals](https://github.com/primitivesystemsdev/gh-fastapi-worker/blob/a719222ab94e42b4eafa2e36e28f0df45882bdf4/README.md#try-it-in-two-terminals). With either v1.1.0 or v1.2.0 plus FastAPI and Pydantic 2, [`gh fastapi-worker compare`](https://github.com/primitivesystemsdev/gh-fastapi-worker/blob/a719222ab94e42b4eafa2e36e28f0df45882bdf4/README.md#what-happens-if-the-process-stops-after-fastapi-sends-202) shows which work survives an interrupted process. [Ask your agent about BackgroundTasks](https://github.com/primitivesystemsdev/gh-fastapi-worker/blob/a719222ab94e42b4eafa2e36e28f0df45882bdf4/README.md#ask-a-coding-agent-about-backgroundtasks).
- **PDF exports** · [Download an invoice report after the FastAPI app restarts](https://github.com/primitivesystemsdev/fastapi-background-worker/tree/b1a64107a73fc765e40ccc5d96467e3bb11a7561/pdf_export). The worker renders the file. The app checks access on each download.
- **Serverless** · Local files can disappear between calls. If you already finished a TypeScript report on your machine, [compare a local Primitive job with your saved result](https://github.com/primitivesystemsdev/gh-first-worker/blob/c5898314fbe5a21f2b78366edaea517e7485e34d/README.md#try-a-finished-report-as-a-primitive-job) before choosing a host. Keep your web app and data on your own infrastructure. For live database or API calls, [choose a networked runtime](https://github.com/primitivesystemsdev/examples/blob/main/docs/compare.md).

For local workers, keep each private SQLite queue on your app's persistent disk and run one worker per queue.

## Run a stock forecast after closing the terminal

How often will demand exceed 350 units in a month? This [TypeScript example](https://github.com/primitivesystemsdev/examples/blob/f04a020fe17afd2e8c4468ddc2bcfb1386189059/examples/first-worker-package/README.md#forecast-stock-for-a-serverless-app) uses a different sample to simulate 10,000 months locally. No clone, account or API key needed.

Start in an empty private folder outside your app with Bash or Zsh and npm 11. Use Node 24.24+ on 24.x or 26.15.1+ on 26.x in every terminal. npm downloads the CLI.

```sh
npx --workspaces=false --ignore-scripts --yes @primitivesystemsdev/first-worker@0.28.0 --init --forecast &&
pwd -P
```

Stop if setup fails. Note the printed path and run every command below from that folder. Read `forecast-worker/forecast.ts`, `forecast-worker/sample.json`, `forecast-worker/package.json` and `forecast-worker/first-job/job.json`. The worker runs with your normal permissions. If you trust the code, save one request.

```sh
node forecast-worker/first-job/worker.mjs request demo-1 < forecast-worker/sample.json
```

Close the terminal. Open a new one at the printed path. **Lost the reply?** Check the ID, exact input bytes and job definition without submitting again.

```sh
node forecast-worker/first-job/worker.mjs confirm demo-1 < forecast-worker/sample.json
```

Keep the original file. Even one additional newline changes the input. Read the returned `status` before continuing. Even `conflict` exits 0, so don’t chain this check to the worker with `&&`.

- If it’s `pending`, run both lines below if no worker is running.
- If it’s `succeeded`, run only the last line.
- If it’s `conflict` or anything else, stop. Check the original queue and input. Don’t submit again.

```sh
node forecast-worker/first-job/worker.mjs work-checked demo-1 < forecast-worker/sample.json &&
node forecast-worker/first-job/worker.mjs result-checked demo-1 < forecast-worker/sample.json
```

On any error, stop and check the [original worker and its input](https://github.com/primitivesystemsdev/examples/blob/f04a020fe17afd2e8c4468ddc2bcfb1386189059/docs/worker-after-restart.md). An older worker may need different commands.

Expect `{"trials":10000,"stockouts":623,"totalShortfall":9774}`. Demand exceeded stock in 623 months.

## What if my app is serverless?

If your app has temporary disk, skip the local queue. [Try the two routes offline](https://github.com/primitivesystemsdev/typescript-sdk/blob/7e56a8b20ae819c300c5425b9a6d51eed4f985be/examples/forecast/routes.md#run-it-offline) with `sh examples/check-routes.sh` from the SDK checkout on macOS or Linux with Node 24.24+ on 24.x. Two approvals arrive together. One simulated job starts. A lost reply leaves the request unresolved.

[Use your PostgreSQL pool](https://github.com/primitivesystemsdev/typescript-sdk/blob/7e56a8b20ae819c300c5425b9a6d51eed4f985be/examples/forecast/postgres.md) to keep the approved input and run ID in your app. The calculation runs without database access. If you use shadcn, `forecast-postgres` includes both routes and the store. Review the SQL before applying it.

Does your own function take more than 30 seconds? [Compare it offline with a longer timeout](https://github.com/primitivesystemsdev/examples/blob/f04a020fe17afd2e8c4468ddc2bcfb1386189059/examples/first-worker-package/README.md#stage-a-job-that-takes-over-30-seconds). Check the estimated credit for one attempt before you deploy.

After `demo-1` succeeds, leave the worker and its queue in place. From the same folder, [stage the finished forecast and compare it locally](https://github.com/primitivesystemsdev/examples/blob/f04a020fe17afd2e8c4468ddc2bcfb1386189059/examples/first-worker-package/README.md#forecast-stock-for-a-serverless-app). Start at `--stage-job` and review the three files before running `--compare-job`. Look for `"matchesSavedResult":true`. This check uploads nothing.

[Hosted TypeScript jobs](https://primitivesystems.dev/limits) run for up to an hour per attempt, take up to 256 KiB of non-sensitive JSON including the `input` wrapper and have no outbound network access. Python and SQLite stay on your machine. Check costs and get approval before deploying or running a job. The separate [free export](https://github.com/primitivesystemsdev/examples/blob/main/docs/hosted-export.md#try-the-export-without-cloning-the-repo) uses real shared capacity.

## Connect your app

[Change the finish time and see when a GET returns the result](https://primitivesystemsdev.github.io/examples/accepted/). Then try the same sequence with the worker you just installed.

The 0.28.0 setup above includes a [Fetch handler](https://github.com/primitivesystemsdev/examples/blob/f04a020fe17afd2e8c4468ddc2bcfb1386189059/examples/first-job.md#let-a-web-request-start-work). Review `forecast-worker/route-demo.mjs` and `forecast-worker/first-job/route.mjs`. From the printed path, save a second forecast once. This POST uses a synthetic account and opens no port.

```sh
(cd forecast-worker && node route-demo.mjs save)
```

After the process exits, even if you lost the reply, check with GET.

```sh
(cd forecast-worker && node route-demo.mjs read)
```

If you see `202` and no worker is running, finish only this request. Expect `200` and the same 623 stockouts. On error, check the original queue. Don’t repeat the POST.

```sh
node forecast-worker/first-job/worker.mjs work-checked route-demo-1 < forecast-worker/sample.json &&
(cd forecast-worker && node route-demo.mjs read)
```

- **Node.js** · [Return HTTP 202 after saving an invoice](https://github.com/primitivesystemsdev/examples/blob/main/docs/first-worker.md#start-without-a-function). Save the owner, ID and original bytes. Check access on each read. [Confirm a lost reply](https://github.com/primitivesystemsdev/examples/blob/main/docs/first-worker.md#did-my-request-save) before running anything.
- **FastAPI** — [Use existing handlers](https://github.com/primitivesystemsdev/fastapi-background-worker/tree/e9dfb4a3edadc94f20eebc136c298b02ba8f0b85#already-have-the-invoices-on-your-server), [add a report router](https://github.com/primitivesystemsdev/examples/blob/main/python/first_worker/app_jobs/README.md#connect-your-existing-app) or [keep the Full Stack FastAPI Template’s sign-in](https://github.com/primitivesystemsdev/examples/blob/main/python/first_worker/full-stack-fastapi.md). If the worker lives in `app/`, import `ReportHandoff` from `app.handoff`.
- **Linux VPS** — [Keep a worker running with systemd](https://github.com/primitivesystemsdev/examples/blob/main/examples/own-function/systemd/README.md) or [use PM2](https://github.com/primitivesystemsdev/examples/blob/main/examples/own-function/pm2/README.md).

**Existing queue?** Keep the original files, IDs and worker. Installing a newer CLI won’t update them. `confirm` needs a function or invoice worker from 0.11.0 or later. Finish 0.6.x requests on patched Node 24 and use a fresh queue for Node 26. The Node template and SDK walkthroughs use Node 24.

| Your stack | Working example |
| --- | --- |
| Epic Stack | [Recover a restock request with one command on Node 22.24](https://github.com/primitivesystemsdev/epic-stack-with-primitive#check-recovery-without-installing-packages). The mock runs without installing packages. |
| Shopify React Router | [Save a product price event and handle a duplicate delivery](https://github.com/primitivesystemsdev/examples/tree/main/examples/shopify-price-event) |
| Streamlit | [Recover the same forecast in a new tab](https://github.com/primitivesystemsdev/examples/blob/main/python/README.md#can-a-streamlit-forecast-finish-after-the-tab-closes) |
| TypeScript or Node.js | [Submit a job and verify a download with the SDK](https://github.com/primitivesystemsdev/typescript-sdk) |
| Railway cron | [Check a daily report in Postgres](https://github.com/primitivesystemsdev/examples/blob/1ff78a498d053ac3b4f5fa9cdf152201daf901b3/docs/daily-inventory.md#run-a-scheduled-report-on-railway) before enabling scheduled runs |
| shadcn CLI and MCP | [Install a report worker](https://github.com/primitivesystemsdev/examples/blob/d648acb13ce97906a2df01b56190656ad9a9d541/examples/own-function/README.md#install-the-report-in-an-existing-app) and check a lost reply, [search the GitHub registry directly](https://github.com/primitivesystemsdev/examples/blob/f04a020fe17afd2e8c4468ddc2bcfb1386189059/docs/shadcn.md#search-github-without-changing-the-project) or [add a CSV recovery test](https://github.com/primitivesystemsdev/typescript-sdk#add-a-private-csv-recovery-test-to-an-existing-node-app) |
| MCP | [Connect read-only MCP tools](https://github.com/primitivesystemsdev/examples/blob/main/docs/mcp-clients.md) · [Reconnect to a worker after a server restart](https://github.com/primitivesystemsdev/examples/tree/main/examples/mcp-tasks) |
| Coding agents | Try First Worker in [Codex](https://github.com/primitivesystemsdev/examples/blob/main/docs/plugins.md#try-a-first-worker-in-codex), [Copilot CLI](https://github.com/primitivesystemsdev/examples/blob/main/docs/plugins.md#try-a-first-worker-in-copilot-cli) or [Claude Code](https://github.com/primitivesystemsdev/examples/blob/main/docs/plugins.md#build-a-worker-in-claude-code) |
| GitHub Actions | [Pass a report ID to a later job and check the result](https://github.com/primitivesystemsdev/examples/tree/main/examples/inventory-action) |
| Express | [Stop the API, finish a CSV in a worker and download it after restart](https://github.com/primitivesystemsdev/examples/tree/main/examples/express-export) |
| Fastify | [Upload a CSV, stop the app and read the completed comparison](https://github.com/primitivesystemsdev/examples/blob/main/examples/fastify-report/README.md#upload-a-csv-from-a-form) |
| Flask | [Return 202 and let a separate CLI process finish the export](https://github.com/primitivesystemsdev/examples/blob/main/python/README.md#how-can-flask-return-202-before-the-worker-starts) |
| Hono | [Save a stock report, check the owner and handle a changed count](https://github.com/primitivesystemsdev/examples/tree/main/examples/stock-report) |
| FastAPI | [Test a restart in the starter](https://github.com/primitivesystemsdev/fastapi-background-worker/tree/e9dfb4a3edadc94f20eebc136c298b02ba8f0b85#try-a-restart), [add the router to your app](https://github.com/primitivesystemsdev/gh-fastapi-worker/blob/3760a1cc0f25b96f3b459fc880df4a7f11cd785f/README.md#add-the-worker-to-your-app) or [run a forecast from a verified wheel](https://github.com/primitivesystemsdev/examples/blob/main/python/first_worker/README.md#start-from-one-verified-wheel) |
| Pydantic AI | [Approve an invoice in chat and recover the result through FastAPI](https://github.com/primitivesystemsdev/examples/releases/tag/invoice-chat-a6cc7652) or [pick up a forecast in a new chat](https://github.com/primitivesystemsdev/examples/releases/tag/pydantic-chat-3120bf31). Both run without a model key. |
| Vercel AI SDK | [Ask for approval and resume a long-running tool in another session](https://github.com/primitivesystemsdev/examples/tree/main/ai-sdk-worker) |
| Vercel Workflow | [Wake a sleeping workflow to check a calculation](https://github.com/primitivesystemsdev/examples/tree/main/workflow-devkit) |
| Genkit | [Approve a forecast, let the chat exit and read the result later](https://github.com/primitivesystemsdev/examples/releases/tag/genkit-forecast-333a8638). The example uses a scripted model. |
| Next.js and Better Auth | [Stop invoice updates on sign-out](https://github.com/primitivesystemsdev/nextjs-background-jobs/tree/6876e98c60e5b7322b6020210204fcf1de6ea67e/invoice/next/better-auth) or [watch a job with server-sent events](https://github.com/primitivesystemsdev/nextjs-background-jobs/blob/6876e98c60e5b7322b6020210204fcf1de6ea67e/invoice/next/EVENTS.md). |
| Next.js App Router | [Use an App Router session in Next.js](https://github.com/primitivesystemsdev/nextjs-background-jobs/tree/6876e98c60e5b7322b6020210204fcf1de6ea67e/invoice/next) · [Build a private CSV export](https://github.com/primitivesystemsdev/nextjs-background-jobs#run-locally) · [Install from the registry](https://github.com/primitivesystemsdev/nextjs-background-jobs/blob/main/registry/README.md) |
| Next.js tests | [Check duplicate deliveries and owner access](https://github.com/primitivesystemsdev/nextjs-background-jobs/blob/main/first-export.mjs) or [give your coding agent the local export guide](https://github.com/primitivesystemsdev/nextjs-background-jobs/blob/main/skills/first-nextjs-export/SKILL.md) |
| Next.js and PostgreSQL | [Use signed sessions to protect a 100,000-row CSV](https://github.com/primitivesystemsdev/examples/tree/main/saas-starter) |

## Troubleshoot an existing worker

| Symptom | First check |
| --- | --- |
| BullMQ reports a stalled job | [Compare timer delays with lock renewal errors](https://github.com/primitivesystemsdev/worker-delay#which-bullmq-error-did-you-see) on the worker that started the job. |
| A retry produced an identical CSV | [Run both retries in your browser](https://primitivesystemsdev.github.io/examples/retry/) and compare the saved IDs. Then [count committed writes](https://github.com/primitivesystemsdev/examples/blob/main/docs/retry-report.md) in your worker. |
| Cron succeeded but today's report is missing | [Check the promised date in Postgres](https://github.com/primitivesystemsdev/examples/blob/main/docs/daily-inventory.md#why-did-cron-succeed-when-todays-report-is-missing). An older report may have finished instead. |

Already running jobs? [Check for missing or repeated runs offline in Nushell](https://github.com/nushell/nu_scripts/tree/bcc1b2328fb1fa20340951701c1fe9cf3f9e1c24/modules/primitive).

[Documentation](https://primitivesystems.dev/docs) · [Runtime limits](https://primitivesystems.dev/limits) · [Pricing](https://primitivesystems.dev/pricing) · [Try a hosted retry](https://primitivesystems.dev/try) · [Support](https://primitivesystems.dev/support)
