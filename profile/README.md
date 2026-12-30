<img alt="" src="https://raw.githubusercontent.com/primitivesystemsdev/.github/main/profile/primitive.png" width="56" height="56">

# Primitive

A 90-second sales report won’t fit a 10-second request. Keep fast work inline. If a queue already meets your deadline, keep it.

**Already sent a request?** Keep the original folder and queue. [Check a Node.js function, invoice or forecast](https://github.com/primitivesystemsdev/examples/blob/main/docs/first-worker.md#did-my-request-save) with its original ID, owner, input and job version. For the hosted sample, [check the original tab](https://github.com/primitivesystemsdev/examples/blob/a184462daf968d8c5d5f2649591c5abed664de59/docs/hosted-export.md#keep-the-csv-or-recover-a-lost-reply). Don’t rerun setup or resubmit.

## Add your first worker

**Already have a Next.js page at `/reports`?** Check where to add a monthly report on live PostgreSQL orders. Run this in your Next.js 16 TypeScript package (for example, `apps/web`) with npm 11 and Node 24.24+ on 24.x or 26.15.1+ on 26.x. npm may download the tool.

```sh
npx --workspaces=false --ignore-scripts --yes @primitivesystemsdev/first-worker@0.71.0 --plan-next-report
```

The planner reads names only. It writes no project files, runs no app code and opens no database. With `src/app/reports/page.tsx`, expect `PLAN_API_REPORTS` and `src/app/api/reports/[[...path]]/route.ts`. Your page stays at `/reports`. Without a reports page, `PLAN_REPORTS` suggests `/reports` itself.

Stop on `REFUSED_*` or any error. If the worker is `found`, keep it and skip setup. If it’s `missing`, review rewrites, middleware and existing callers before [fitting the templates and testing the handler offline](https://github.com/primitivesystemsdev/examples/blob/90ed2565560fe498006668e585691fa108d04f45/examples/first-worker-package/README.md#add-a-background-worker-to-nextjs). This local check needs no account. A paid run of your own code on Primitive requires separate approval.

**See a worker crash and recover.** Open [Try](https://primitivesystems.dev/try). With approval to use one shared trial slot, [run a 200-row export](https://github.com/primitivesystemsdev/examples/blob/2a85953e83088ad21a8db16c72d52fe0e602933b/docs/hosted-export.md#run-one-hosted-export-in-your-browser). The worker saves the CSV, then crashes. Check that the retry leaves one confirmed write. No install or signup.

**Keep a CSV with Node.js and SQLite.** For a new export, start in an empty private folder outside your app on a persistent disk. Use macOS or Linux, Node 24.24+ on 24.x and npm 11. npm may download the CLI.

```sh
npm exec --workspaces=false --ignore-scripts --package=@primitivesystemsdev/first-worker@0.68.0 -- primitive-first-worker --init
```

Follow the printed steps to request a synthetic report, close the terminal and then save 100,000 rows to `first-export/november.csv`.

Already requested it? Skip setup. Run `node worker.mjs status november` inside the original `first-export/`. Stop on error or if the ID and month don’t match `november` and `2026-11`.

**Just testing the GitHub checkout?** In the root of the [CSV starter](https://github.com/primitivesystemsdev/node-background-worker#start-here), run `node --test first-export/demo.test.mjs` with Node 24.24+ on 24.x. A new process finishes 100,000 rows while an older request stays pending. The test removes its queue. No npm install.

**Preview the Node guide** for [Codex](https://primitivesystemsdev.github.io/examples/skills/#first-node-csv-worker/codex) or [GitHub Copilot](https://primitivesystemsdev.github.io/examples/skills/#first-node-csv-worker/github-copilot). Check for an existing copy first. Both can share `.agents/skills/first-node-csv-worker/`. To install offline, [copy the verified ZIP](https://github.com/primitivesystemsdev/examples/blob/588347fca0b261956c5527a62e6ede044da877cd/docs/offline-skills.md#choose-one-guide). Installing the guide starts no worker.

**Using Claude Code?** [Preview the Node guide](https://primitivesystemsdev.github.io/examples/skills/#first-node-csv-worker/claude-code) or use the [Claude Code Templates walkthrough](https://www.aitmpl.com/component/skills/development/first-node-csv-worker) for First Worker 0.1.1 in a separate folder. Both guides use the name `first-node-csv-worker`. Choose one per project.

> My November CSV takes 90 seconds and the request times out after 10. Can I close the tab and get the file later? Check whether I need live rows and whether the app and worker can share a private disk that survives a restart. Plan a test with synthetic data and a lost reply. Run nothing.

**Python 3.11+ with SQLite.** Use uv and Git to [match a 125-cent payment](https://github.com/primitivesystemsdev/sqlite-report-worker/blob/6d78b58daa409078eb16ed3fee4e5f51ae4bd0bb/README.md). Save `november` on private, persistent disk and close the terminal.

In the original `late-reports/` folder, run `uv run python -m late_reports check november sample.json`. [Finish the report](https://github.com/primitivesystemsdev/sqlite-report-worker/blob/6d78b58daa409078eb16ed3fee4e5f51ae4bd0bb/README.md#check-the-request) only if it’s pending and no worker is running. Expect `"minimumInvoices": 2`.

**Your own Python code?** [Verify and unpack the ZIP](https://github.com/primitivesystemsdev/examples/blob/f11b8df7f038584145dcc21c6dcc898d51ce3b90/python/first_worker/README.md#run-a-batch-without-http). [Total two shifts with a local helper](https://github.com/primitivesystemsdev/examples/blob/f11b8df7f038584145dcc21c6dcc898d51ce3b90/python/first_worker/README.md#try-a-package-from-your-source-tree) (150 minutes) or [keep separate daily totals with Injex](https://github.com/primitivesystemsdev/examples/blob/f11b8df7f038584145dcc21c6dcc898d51ce3b90/python/first_worker/README.md#try-an-existing-function-with-its-python-packages). Review the files, approve once and finish in the same folder.

Lost a batch reply? Run `python3 -EBS -m first_worker receipt` in the original batch folder. [Check the saved revision](https://github.com/primitivesystemsdev/examples/blob/f11b8df7f038584145dcc21c6dcc898d51ce3b90/python/first_worker/BATCH.md#if-a-reply-is-lost-or-a-command-fails) instead of approving again.

**TypeScript.** In your app package, substitute your pure export and a small synthetic `sample.json`. Use Node 24.24+ (24.x) or 26.15.1+ (26.x) and npm 11. npm may download First Worker.

```sh
npx --workspaces=false --ignore-scripts --yes @primitivesystemsdev/first-worker@0.69.1 --try-function './src/report.ts#buildReport' < sample.json
```

**Is the function in a Next.js route folder?** Keep the quotes and use the [literal path](https://github.com/primitivesystemsdev/examples/blob/4b6175a9889d5f2763d133d74bfabd4d3c24fe33/examples/first-worker-package/README.md#nextjs-route-folders), for example `'./app/(dashboard)/reports/[id]/report.mts#buildReport'`. Put a sample ID in the JSON. The function needs to work outside Next.js.

Look for `"mode":"review"`. No app code runs. The digest covers only the entry file. Read the function and its imports. [Time one call](https://github.com/primitivesystemsdev/examples/blob/4b6175a9889d5f2763d133d74bfabd4d3c24fe33/examples/first-worker-package/README.md#try-your-function-before-choosing-a-queue) only if you trust the code with file and network access. The trial prints the answer and discards its queue.

**Two customers click at once.** If both reports take 90 seconds, one worker needs 180 seconds to finish the second. [Check a 100-second deadline with two timed trials](https://github.com/primitivesystemsdev/examples/blob/2a85953e83088ad21a8db16c72d52fe0e602933b/examples/first-worker-package/README.md#can-two-customers-run-this-report-at-once). The trials run one after the other. Only repeat a pure calculation you trust.

[Try 200 sales batches](https://github.com/primitivesystemsdev/nextjs-background-jobs/blob/0a6621a522b8d97851e7816aba9731b82c20a476/sales/README.md) without installing Next.js. Expect 97,059 cents.

**React with Vite?** [Try a CSV export](https://github.com/primitivesystemsdev/vite-react-csv-worker) with `node check.mjs` before installing anything. It discards the reply, reopens the request and verifies 100,000 rows in a temporary folder. [Add it to an existing app](https://github.com/primitivesystemsdev/examples/blob/4555d745f8ab9403411e9f73d7c814dbddc21e0a/examples/vite-export/README.md#start-fresh) with a Node API and worker on one persistent disk. A static Vite build serves only the frontend.

Already tried to save November? Keep `first-export/` intact. Reopen the preview from the original parent folder and choose **Check November**. Don’t save again.

**[No persistent disk in production?](https://primitivesystemsdev.github.io/examples/where/#stateless)** [Check a forecast against a standalone copy](https://github.com/primitivesystemsdev/examples/blob/76b5d1f24ed4f32bfc712283b8158550d59bfb78/examples/first-worker-package/README.md#forecast-stock-for-a-serverless-app) on your development machine before uploading anything. Primitive runs TypeScript on small, non-sensitive JSON snapshots without network access.

<details>
<summary>Where should the job run?</summary>

- [Compare a saved answer locally](https://github.com/primitivesystemsdev/examples/blob/a184462daf968d8c5d5f2649591c5abed664de59/examples/first-worker-package/README.md#take-a-finished-calculation-to-a-serverless-app) or [check a stock forecast with GitHub CLI](https://github.com/primitivesystemsdev/gh-first-worker/blob/6269849f904953b29aa432a115b5796867ec4911/README.md#check-a-stock-forecast) before any upload or spend. Keep paid receipts in PostgreSQL.
- **[One machine](https://primitivesystemsdev.github.io/examples/where/#report).** [Use SQLite](https://github.com/primitivesystemsdev/examples/blob/56ffaeda9bc0e33572aca7dd6cb044dc7f556d0d/examples/first-worker-package/README.md#run-a-function-from-your-app) on private persistent disk. Close the terminal and check the same ID before pickup.
- **[Live rows](https://primitivesystemsdev.github.io/examples/where/#orders).** Share one PostgreSQL primary. [Bring a query](https://github.com/primitivesystemsdev/examples/blob/56ffaeda9bc0e33572aca7dd6cb044dc7f556d0d/examples/first-worker-package/README.md#bring-your-own-postgresql-query) or [try overdue bills in Docker](https://github.com/primitivesystemsdev/examples/releases/tag/overdue-bills-c057225c). Stay well under five minutes. Try monthly orders in [Next.js](https://github.com/primitivesystemsdev/examples/blob/90ed2565560fe498006668e585691fa108d04f45/examples/next-postgres/README.md#add-one-app-router-route), [TanStack Start](https://github.com/primitivesystemsdev/examples/blob/56ffaeda9bc0e33572aca7dd6cb044dc7f556d0d/examples/first-worker-package/README.md#run-a-background-job-in-tanstack-start) or [Node.js](https://github.com/primitivesystemsdev/examples/blob/56ffaeda9bc0e33572aca7dd6cb044dc7f556d0d/examples/first-worker-package/README.md#start-a-postgresql-worker).

</details>

## See what a retry saves

Save the request and owner before returning `202`. Simulate a lost reply and restart. Check the same ID. Only the owner should see a result.

<details>
<summary>Try a crash or a lost Next.js reply offline</summary>

[Local crash demo](https://github.com/primitivesystemsdev/examples/blob/56ffaeda9bc0e33572aca7dd6cb044dc7f556d0d/examples/first-worker-package/README.md#test-a-crash-without-creating-a-project). Add `--json` for counts.

```sh
npx --workspaces=false --ignore-scripts --yes @primitivesystemsdev/first-worker@0.57.0
```

The worker crashes after saving a 100,000-row CSV. **Same ID, one record. New ID, two.** The demo deletes its queue.

**Next.js.** Check the ZIP’s SHA-256 against its release. Extract outside your app. Keep `node_modules/`. Use Bash or Zsh on macOS or Linux.

[Hosted snapshot ZIP](https://github.com/primitivesystemsdev/examples/releases/tag/next-rehearsal-da4f39ba) · Run in `next-rehearsal/` with either Node version above.

```sh
unset NEXT_REPORT_TEST_SOCKET
node examples/next-hosted-report/report.test.mjs --rehearse
```

Two approvals send one request. The SDK uses simulated replies. A fresh Server Action reads `pending`, then `matched`.

[PostgreSQL ZIP](https://github.com/primitivesystemsdev/examples/releases/tag/next-offline-c1dea2ef) · Run in `next-offline/` on Node 24.24+ (24.x).

```sh
node --test examples/next-postgres/client.test.mjs
```

A new page checks the original ID after a simulated lost reply.

</details>

[Find your framework](https://github.com/primitivesystemsdev/examples/blob/c7da0975d0c1cba9930a697e60c85416a9a27dcc/WORKER-EXAMPLES.md#frameworks-and-tools).

<details>
<summary>Recover an existing request</summary>

Keep the original folder, queue and input. A fresh setup can have the same IDs. [Recover a Next.js report](https://github.com/primitivesystemsdev/examples/blob/a184462daf968d8c5d5f2649591c5abed664de59/docs/nextjs.md). If a PostgreSQL deploy stopped halfway, [check the stopped worker](https://github.com/primitivesystemsdev/examples/blob/56ffaeda9bc0e33572aca7dd6cb044dc7f556d0d/examples/postgres-report/README.md#check-a-worker-after-an-interrupted-deploy) before restarting it.

- [Confirm an invoice POST](https://github.com/primitivesystemsdev/examples/blob/a184462daf968d8c5d5f2649591c5abed664de59/docs/first-worker.md#recover-a-lost-http-reply), [recover an older CSV](https://github.com/primitivesystemsdev/examples/blob/a184462daf968d8c5d5f2649591c5abed664de59/docs/first-worker.md#save-a-csv-from-an-older-starter) or [check a saved forecast](https://github.com/primitivesystemsdev/examples/blob/ec9f7388ad5b97fbdb5bd1f9b4cb69041d7020ba/docs/worker-after-restart.md).
- For your own TypeScript job, [read the original trial records](https://github.com/primitivesystemsdev/examples/blob/a184462daf968d8c5d5f2649591c5abed664de59/examples/bring-a-job/TERMINAL.md#read-the-original-records) or [check a finished report](https://github.com/primitivesystemsdev/gh-first-worker/blob/cdd682e43a14cb068c5e7c52433508fc19ce5dd9/README.md#try-a-finished-report-as-a-primitive-job).
- [Read the original FastAPI v1.5.0 receipt](https://github.com/primitivesystemsdev/gh-fastapi-worker/blob/3789c8b9b9c66c3bdfd0923bd7bbc9ff6f4e3f0d/README.md#read-the-sample-receipt) without starting a worker.
- [Recover an MCP task](https://github.com/primitivesystemsdev/examples/tree/main/examples/mcp-tasks), [a tool approval](https://github.com/primitivesystemsdev/examples/blob/ec9f7388ad5b97fbdb5bd1f9b4cb69041d7020ba/ai-sdk-worker/README.md#what-if-the-app-stops-after-approval), [a chat](https://github.com/primitivesystemsdev/examples/releases/tag/pydantic-chat-3120bf31) or [an Epic Stack restock request](https://github.com/primitivesystemsdev/epic-stack-with-primitive#check-recovery-without-installing-packages).
- **Monthly CSV from the Node guide.** In the original `first-export/`, run `node worker.mjs status november` with your ID. [Check the month and saved fields](https://github.com/primitivesystemsdev/examples/blob/c61a24f63b6d7fa58e99e22439ad52ece924ffad/skills/first-node-csv-worker/SKILL.md#check-the-monthly-csv) before pickup. Stop on an error or mismatch.
- The [Agent Skill Exchange exercise](https://github.com/agentskillexchange/skills/blob/8a69d804cb278561c5909ecd5784e16d0e17712c/skills/recover-a-node-csv-export-after-a-lost-reply/SKILL.md) uses a TypeScript function and `first-job/requests.sqlite`. Keep the original input bytes.

</details>

<details>
<summary>Try a worker with GitHub CLI, shadcn or OpenCode</summary>

For a new install on macOS or Linux, [use gh-first-worker v1.34.0](https://github.com/primitivesystemsdev/gh-first-worker/blob/7594388b3f35a19d61ee5e58b3fc5f02722bb250/README.md#install). Run `gh first-worker demo` in a temporary directory outside your project. It recovers a 250-cent invoice total and removes the temporary queue. [Keep the files and try two terminals](https://github.com/primitivesystemsdev/gh-first-worker/blob/7594388b3f35a19d61ee5e58b3fc5f02722bb250/README.md#run-the-waiting-worker-yourself).

For your own SQL, [generate a worker from a single query](https://github.com/primitivesystemsdev/gh-first-worker/blob/7594388b3f35a19d61ee5e58b3fc5f02722bb250/README.md#run-your-own-postgresql-query). If you already started the bills report in Next.js, reopen that statement and choose **Check overdue bills**.

For the [monthly orders example](https://github.com/primitivesystemsdev/gh-first-worker/blob/7594388b3f35a19d61ee5e58b3fc5f02722bb250/README.md#nextjs-or-tanstack-start), skip setup if `postgres-worker/` exists or you’ve already sent a request. Keep the original route and database for saved reports.

In Next.js, `gh first-worker plan-next-report` does the same check as the npm command above. Choose one. Stop on any refusal or error.

- Next.js 16 with `app/` or `src/app/` — with v1.34.0, review the plan, then run `gh first-worker postgres --nextjs --fit-app` once in the same package. Keep the fitted imports and route. Never add a second `app/`.
- TanStack Start with React and `src/routes/` — `gh first-worker postgres --tanstack`

Review the inactive templates. Run `node --test postgres-worker/server/route.test.mjs` with simulated storage. Before copying, connect your session, owner, permission and origin checks. Never overwrite existing files.

[Search the shadcn registry](https://github.com/primitivesystemsdev/examples/blob/5b6e0083eed59ceae1a80ebfab051212764c758c/docs/shadcn.md#search-github-without-changing-the-project) at [v1.5.2](https://github.com/primitivesystemsdev/examples/releases/tag/registry-v1.5.2) before installing files. [Choose a worker in OpenCode](https://github.com/primitivesystemsdev/examples/blob/5b6e0083eed59ceae1a80ebfab051212764c758c/docs/check-job-input.md#choose-a-worker-in-opencode).

</details>

<details>
<summary>Try FastAPI, Django or Flask</summary>

[Restart a FastAPI app](https://primitivesystemsdev.github.io/examples/fastapi/#lost-202) or [compare BackgroundTasks with a saved request](https://github.com/primitivesystemsdev/gh-fastapi-worker/blob/19a2dcc2516bd5aa5dd9660cc4bb528f311860c2/README.md#what-happens-if-the-process-stops-after-fastapi-sends-202). In [the recovery demo](https://github.com/primitivesystemsdev/gh-fastapi-worker/blob/19a2dcc2516bd5aa5dd9660cc4bb528f311860c2/README.md#recover-one-report-after-a-lost-202), two customers pick the same ID and only the approved report runs.

[Keep your FastAPI handlers](https://github.com/primitivesystemsdev/fastapi-background-worker/tree/8f8b6b38da1ecfeb0f85db525a946b983bfd946f#already-have-the-invoices-on-your-server), [mount a router](https://github.com/primitivesystemsdev/examples/blob/main/python/first_worker/app_jobs/README.md#connect-your-existing-app), [check when Django enqueue blocks](https://github.com/primitivesystemsdev/examples/blob/main/python/django_invoice/request.md) or [return 202 from Flask](https://github.com/primitivesystemsdev/examples/blob/main/python/README.md#how-can-flask-return-202-before-the-worker-starts).

</details>

<details>
<summary>Check a stalled, repeated or missing job</summary>

[Check BullMQ lock renewals](https://github.com/primitivesystemsdev/worker-delay#which-bullmq-error-did-you-see), [count committed writes](https://github.com/primitivesystemsdev/examples/blob/main/docs/retry-report.md), [verify the reporting date](https://github.com/primitivesystemsdev/examples/blob/main/docs/daily-inventory.md#why-did-cron-succeed-when-todays-report-is-missing) or [find missing runs in Nushell](https://github.com/nushell/nu_scripts/tree/bcc1b2328fb1fa20340951701c1fe9cf3f9e1c24/modules/primitive). [Replay your timings](https://github.com/primitivesystemsdev/gh-first-worker/blob/cdd682e43a14cb068c5e7c52433508fc19ce5dd9/README.md#will-one-worker-be-enough) before adding workers.

</details>

[Documentation](https://primitivesystems.dev/docs) · [Runtime limits](https://primitivesystems.dev/limits) · [Pricing](https://primitivesystems.dev/pricing) · [Support](https://primitivesystems.dev/support)
