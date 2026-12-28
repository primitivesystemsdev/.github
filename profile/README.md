<img alt="" src="https://raw.githubusercontent.com/primitivesystemsdev/.github/main/profile/primitive.png" width="56" height="56">

# Primitive

A customer clicks **Export** and closes the tab. Your report takes 90 seconds. The request times out in 10. Where should the worker run?

**Already sent a request?** [Check the original ID](https://github.com/primitivesystemsdev/examples/blob/main/docs/first-worker.md#did-my-request-save), owner, input and job version. For the hosted sample, [check the original tab](https://github.com/primitivesystemsdev/examples/blob/a184462daf968d8c5d5f2649591c5abed664de59/docs/hosted-export.md#keep-the-csv-or-recover-a-lost-reply). Don’t resubmit to check.

## Add your first worker

**[No persistent disk on the app host?](https://primitivesystemsdev.github.io/examples/where/#stateless)** Compare a hosted job with a worker that polls your database. With approval, [try a 200-row CSV on Primitive](https://primitivesystems.dev/try) without an account. Look for one confirmed write on your run ID after the retry.

- **Can you read the data up front?** [Check a stock forecast with GitHub CLI](https://github.com/primitivesystemsdev/gh-first-worker/blob/6269849f904953b29aa432a115b5796867ec4911/README.md#check-a-stock-forecast). Use a private folder on your computer’s persistent disk. Compare answers without uploading anything.
- **One machine with private, persistent storage.** [Try your TypeScript function](https://primitivesystemsdev.github.io/examples/where/#report) or [follow the SQLite steps](https://github.com/primitivesystemsdev/examples/blob/56ffaeda9bc0e33572aca7dd6cb044dc7f556d0d/examples/first-worker-package/README.md#run-a-function-from-your-app). Save one request, close the terminal and check the same ID before pickup.
- **Live rows at pickup.** Your [app and worker](https://primitivesystemsdev.github.io/examples/where/#orders) need the same PostgreSQL primary. [Bring your own query](https://github.com/primitivesystemsdev/examples/blob/56ffaeda9bc0e33572aca7dd6cb044dc7f556d0d/examples/first-worker-package/README.md#bring-your-own-postgresql-query) or try [overdue bills with Docker Compose](https://github.com/primitivesystemsdev/examples/releases/tag/overdue-bills-c057225c). Keep the report well under five minutes. For monthly orders, choose [Next.js](https://github.com/primitivesystemsdev/examples/blob/56ffaeda9bc0e33572aca7dd6cb044dc7f556d0d/examples/first-worker-package/README.md#add-a-background-worker-to-nextjs), [TanStack Start](https://github.com/primitivesystemsdev/examples/blob/56ffaeda9bc0e33572aca7dd6cb044dc7f556d0d/examples/first-worker-package/README.md#run-a-background-job-in-tanstack-start) or [Node.js](https://github.com/primitivesystemsdev/examples/blob/56ffaeda9bc0e33572aca7dd6cb044dc7f556d0d/examples/first-worker-package/README.md#start-a-postgresql-worker).

## See what a retry saves

[Run locally](https://github.com/primitivesystemsdev/examples/blob/56ffaeda9bc0e33572aca7dd6cb044dc7f556d0d/examples/first-worker-package/README.md#test-a-crash-without-creating-a-project) with npm 11 and Node 24.24+ on 24.x or 26.15.1+ on 26.x. npm may download the package. No sign-in.

```sh
npx --workspaces=false --ignore-scripts --yes @primitivesystemsdev/first-worker@0.57.0
```

The worker crashes after saving a 100,000-row CSV. **Reusing the ID leaves one record. Changing it leaves two.** The demo removes its temporary SQLite files.

<details>
<summary>Rehearse a lost Next.js reply offline without signing in</summary>

Choose one ZIP. Check its SHA-256 against the release. Extract it outside your app and keep the included `node_modules/`. Use Bash or Zsh on macOS or Linux.

**Hosted snapshot.** Get the [rehearsal ZIP](https://github.com/primitivesystemsdev/examples/releases/tag/next-rehearsal-da4f39ba). Use Node 24.24+ on 24.x or 26.15.1+ on 26.x. Run this in `next-rehearsal/`.

```sh
unset NEXT_REPORT_TEST_SOCKET
node examples/next-hosted-report/report.test.mjs --rehearse
```

The rehearsal uses SQLite and the real SDK with simulated hosted replies. It runs eight checks. Two approvals send one submission. A fresh Server Action checks the saved ID and sees `pending`, then `matched`. No account or npm install needed.

**PostgreSQL.** Get the [offline ZIP](https://github.com/primitivesystemsdev/examples/releases/tag/next-offline-c1dea2ef). Use Node 24.24+ on 24.x. Run this in `next-offline/`.

```sh
node --test examples/next-postgres/client.test.mjs
```

The five checks simulate the queue. One drops the reply and opens a new page to read the original request. No database or npm install needed.

</details>

Keep your queue if it meets the deadline. [Find your framework](https://github.com/primitivesystemsdev/examples/blob/a184462daf968d8c5d5f2649591c5abed664de59/README.md#which-example-should-i-run). For a Node.js report, preview the project skill for [Codex](https://primitivesystemsdev.github.io/examples/skills/#first-node-csv-worker/codex), [Claude Code](https://primitivesystemsdev.github.io/examples/skills/#first-node-csv-worker/claude-code) or [GitHub Copilot](https://primitivesystemsdev.github.io/examples/skills/#first-node-csv-worker/github-copilot). Review **Take these answers to a coding agent** in the chooser before sharing the prompt.

> Use synthetic data locally. Save the request and owner before returning `202`. Lose the reply and restart the app. Check the same ID. Show that the owner sees one result and another customer can’t read it.

Primitive runs TypeScript on small, non-sensitive JSON snapshots without network access. [Compare the saved answer locally](https://github.com/primitivesystemsdev/examples/blob/a184462daf968d8c5d5f2649591c5abed664de59/examples/first-worker-package/README.md#take-a-finished-calculation-to-a-serverless-app) or [rehearse a lost Next.js reply](https://github.com/primitivesystemsdev/examples/releases/tag/next-rehearsal-da4f39ba) before approving any upload or spend. Keep the receipt in PostgreSQL for paid runs.

<details>
<summary>Recover an existing request</summary>

Keep the original folder, queue and input. A fresh setup can have the same IDs. [Recover a Next.js report](https://github.com/primitivesystemsdev/examples/blob/a184462daf968d8c5d5f2649591c5abed664de59/docs/nextjs.md). If a PostgreSQL deploy stopped halfway, [check the stopped worker](https://github.com/primitivesystemsdev/examples/blob/56ffaeda9bc0e33572aca7dd6cb044dc7f556d0d/examples/postgres-report/README.md#check-a-worker-after-an-interrupted-deploy) before restarting it.

- [Confirm an invoice POST](https://github.com/primitivesystemsdev/examples/blob/a184462daf968d8c5d5f2649591c5abed664de59/docs/first-worker.md#recover-a-lost-http-reply), [recover an older CSV](https://github.com/primitivesystemsdev/examples/blob/a184462daf968d8c5d5f2649591c5abed664de59/docs/first-worker.md#save-a-csv-from-an-older-starter) or [check a saved forecast](https://github.com/primitivesystemsdev/examples/blob/ec9f7388ad5b97fbdb5bd1f9b4cb69041d7020ba/docs/worker-after-restart.md).
- For your own TypeScript job, [read the original trial records](https://github.com/primitivesystemsdev/examples/blob/a184462daf968d8c5d5f2649591c5abed664de59/examples/bring-a-job/TERMINAL.md#read-the-original-records) or [check a finished report](https://github.com/primitivesystemsdev/gh-first-worker/blob/cdd682e43a14cb068c5e7c52433508fc19ce5dd9/README.md#try-a-finished-report-as-a-primitive-job).
- [Read the original FastAPI v1.5.0 receipt](https://github.com/primitivesystemsdev/gh-fastapi-worker/blob/3789c8b9b9c66c3bdfd0923bd7bbc9ff6f4e3f0d/README.md#read-the-sample-receipt) without starting a worker.
- [Recover an MCP task](https://github.com/primitivesystemsdev/examples/tree/main/examples/mcp-tasks), [a tool approval](https://github.com/primitivesystemsdev/examples/blob/ec9f7388ad5b97fbdb5bd1f9b4cb69041d7020ba/ai-sdk-worker/README.md#what-if-the-app-stops-after-approval), [a chat](https://github.com/primitivesystemsdev/examples/releases/tag/pydantic-chat-3120bf31) or [an Epic Stack restock request](https://github.com/primitivesystemsdev/epic-stack-with-primitive#check-recovery-without-installing-packages).
- For a local CSV, use [the Agent Skill Exchange recovery guide](https://github.com/agentskillexchange/skills/blob/8a69d804cb278561c5909ecd5784e16d0e17712c/skills/recover-a-node-csv-export-after-a-lost-reply/SKILL.md).

</details>

<details>
<summary>Try a worker with GitHub CLI, shadcn or OpenCode</summary>

For machine-readable retry counts, append `--json` to the npm command above.

For a new install on macOS or Linux, [use gh-first-worker v1.25.2](https://github.com/primitivesystemsdev/gh-first-worker/blob/6269849f904953b29aa432a115b5796867ec4911/README.md#install). Run `gh first-worker demo` in a temporary directory outside your project. It recovers a 250-cent invoice total and removes the temporary queue. [Keep the files and try two terminals](https://github.com/primitivesystemsdev/gh-first-worker/blob/6269849f904953b29aa432a115b5796867ec4911/README.md#run-the-waiting-worker-yourself).

For your own SQL, [generate a worker from a single query](https://github.com/primitivesystemsdev/gh-first-worker/blob/6269849f904953b29aa432a115b5796867ec4911/README.md#run-your-own-postgresql-query). If you already started the bills report in Next.js, reopen that statement and choose **Check overdue bills**.

For the [monthly orders example](https://github.com/primitivesystemsdev/gh-first-worker/blob/6269849f904953b29aa432a115b5796867ec4911/README.md#nextjs-or-tanstack-start), run one command from your app root. Stop if `postgres-worker/` exists. If `/reports` is taken, see **Keep an existing reports page** before copying files.

- Next.js 16 with a root `app/` directory — `gh first-worker postgres --nextjs`
- TanStack Start with React and `src/routes/` — `gh first-worker postgres --tanstack`

Review the inactive templates before copying them. Test the handler with simulated storage using `node --test postgres-worker/server/route.test.mjs`.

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
