<img alt="" src="https://raw.githubusercontent.com/primitivesystemsdev/.github/main/profile/primitive.png" width="56" height="56">

# Primitive

Your report takes 90 seconds. The request times out after 10. Give the report to a background worker and let the customer close the tab.

**Already started or lost the reply?** [Find your original request](#find-your-original-request) before setup. A fresh download has no saved jobs.

Try one locally without a Primitive account.

- [Next.js CSV export](https://github.com/primitivesystemsdev/examples/blob/6bb6b5885d6001e511ac422dca4cf3951d2e5eee/docs/nextjs.md#create-a-new-app-with-request-links) · Save the December link. Once you have the receipt, close the tab. Reopen the link in the same browser session and choose **Verify and download** when ready.
- [FastAPI hours report (ZIP)](https://github.com/primitivesystemsdev/fastapi-background-worker/blob/14d63f385423052aeb5037c7766bf3994724401a/README.md#reopen-a-report-without-a-checkout) · Simulate closing the page at HTTP 202. Run the worker and check that it rounds three time entries to seven 15-minute units.
- [Streamlit invoice match (ZIP)](https://github.com/primitivesystemsdev/streamlit-worker-receipt/blob/5e7e2f7e2b08cc250019f38d256081cb397f61d8/README.md#use-it-in-your-app) · Follow `START.md` to save a report. Close the tab and return to see how many invoices match a payment of 125 cents.

## Node.js

Crash a worker after it saves 200 synthetic rows. Does the retry write the CSV twice? For a calculation you can reopen, [try Python](#python).

Use an empty private folder, npm 11 and Node 24.24+ on 24.x or 26.15.1+ on 26.x. Run this only if you approve the npm download.

```sh
npx --workspaces=false --ignore-scripts @primitivesystemsdev/first-worker@0.90.1 --local-sample
```

Expect `"attempts":[42,0]`, `"writes":1` and `"hosted":false`. The first worker exits with code 42 after saving the CSV. The retry skips the write. The command removes its temporary database.

To [keep the CSV](https://github.com/primitivesystemsdev/examples/blob/6bb6b5885d6001e511ac422dca4cf3951d2e5eee/examples/first-worker-package/README.md#export-200-rows-offline) on macOS or Linux, append `--save-csv local-200.csv` with permission to write a new file. Choose an unused filename on a filesystem with hard links. After exit code 0, the last line should be `200,2000`. [Add a worker to your app](#add-your-first-worker).

## Python

The right document moves from second to first in two searches. Calculate the change in mean reciprocal rank and reopen the result after closing your terminal.

**Already started?** Skip setup and [check the original result](#reopen-the-python-result).

[Download `python-calculation-trial.zip`](https://primitivesystemsdev.github.io/examples/trials/e458b07f4e7c/python-calculation-trial.zip) to a new private folder outside your app and source control. On macOS or Linux, use `shasum` and a trusted CPython 3.11+ virtual environment with SQLite, FastAPI, Pydantic 2 and HTTPX already installed. In the download folder, verify and extract once. Stop on any error.

```sh
printf '%s  %s\n' 'e458b07f4e7c566346feae36a3af7cbdaecb4ab89567d66fd150190e8aaa477f' python-calculation-trial.zip |
  shasum -a 256 -c - &&
  mkdir -m 700 calculation-lab &&
  python3 -ISB -m zipfile -e python-calculation-trial.zip calculation-lab &&
  cd ./calculation-lab/python-calculation-trial
```

Review the source first. The tests and worker run with your permissions. If approved, run the eight offline setup tests.

```sh
python3 -EsB -m unittest -v report_jobs.test_jobs
```

Only if all eight pass and `rank-trial` doesn’t exist, run this once.

```sh
python3 -IB trial.py run score.py ranks.json rank-trial
```

Expect `"change": 0.5` and a saved receipt in `rank-trial/trial.json`.

### Reopen the Python result

In the original extracted folder beside `trial.py`, run only this check for the ranking example. It uses the standard library and never imports your function.

```sh
python3 -ISB trial.py check score.py ranks.json rank-trial
```

For another case, use its original module, JSON file and trial folder. If the check fails, keep the files and stop. Don’t repeat the run.

**Have your own `calculate(batch)`?** Follow “Your own function” in the extracted README for a standalone, synchronous function. Use one synthetic case with a known answer.

## Try the 200-row CSV on Primitive

No signup. If you want to use one shared trial slot, choose [the terminal](https://github.com/primitivesystemsdev/examples/blob/main/docs/hosted-export.md#start-a-new-hosted-trial) or [the browser](https://primitivesystems.dev/try). In the browser, leave **Private trial / Remote** at 200 rows and choose **Run worker crash** once. Keep the tab open and [check your run ID and save both files](https://github.com/primitivesystemsdev/examples/blob/main/docs/hosted-export.md#save-both-files). The browser fixture can show `one_confirmed` without a hosted run.

**HTTP 429 or trial full?** Stop submitting. The [local CSV command](#nodejs) or [browser sample](https://primitivesystemsdev.github.io/examples/retry/#sample) can give you the rows. Check the original receipt to confirm a hosted run.

## Add your first worker

Keep fast work inline. If a queue already meets your deadline, keep it.

**Already requested November?** Skip setup. In the original `first-export/`, run `node worker.mjs status november`. Stop on error or if the ID and month don’t match `november` and `2026-11`. [Check the November request](https://github.com/primitivesystemsdev/examples/blob/6bb6b5885d6001e511ac422dca4cf3951d2e5eee/examples/first-worker-package/README.md#check-the-november-request) before pickup. If you may have saved the CSV, run `node save-csv.mjs --check november 2026-11 november.csv` there after `succeeded`. Expect `verified`.

**Can the app and worker share one machine’s private, persistent disk?** Try a November CSV with Node.js and SQLite. For a new export, start in an empty private folder outside your app. Use macOS or Linux with hard link support, npm 11 and Node 24.24+ on 24.x or 26.15.1+ on 26.x. npm may download the CLI.

```sh
npm exec --workspaces=false --ignore-scripts --package=@primitivesystemsdev/first-worker@0.90.1 -- primitive-first-worker --init
```

Setup creates `first-export/` and starts no job. Run `pwd -P` and keep the path private. Follow the printed step 1 to request November once. Close the terminal. Return to that parent folder and pick up at step 2. Expect `saved` and 100,000 rows in `first-export/november.csv`.

**No shared disk?** If you can take a small, non-sensitive snapshot when the customer clicks, [try your TypeScript calculation locally before choosing Primitive](https://github.com/primitivesystemsdev/examples/blob/0c74e6cad665ad3282c6379816f591fbaaf98f22/docs/first-worker.md#try-your-90-second-report-on-primitive). It must run without network or file access. Allow up to 256 KiB for the wrapped JSON input and 64 KiB for the inline answer. The 100,000-row CSV won’t fit inline. Uploads and paid runs need separate approval.

**Should a 90-second report include orders added after the click?** [Try both totals](https://github.com/primitivesystemsdev/examples/blob/9881c96687dbbf6ce576a080f4397c97dfd64b3e/docs/nextjs.md#choose-where-to-start). A snapshot keeps the approved 1,250 cents. Reading live orders at pickup gives 1,550.

<details>
<summary>Plan a PostgreSQL worker for live orders in Next.js</summary>

Plan the PostgreSQL route in the Next.js 16 TypeScript package serving the signed-in page. A separate API package can pass the same check. Use npm 11 and Node 24.24+ on 24.x or 26.15.1+ on 26.x. Run only if you approve the download.

```sh
npx --workspaces=false --ignore-scripts --yes @primitivesystemsdev/first-worker@0.90.1 --plan-next-report
```

The planner reads names only. It writes no project files, runs no app code and opens no database. With `src/app/reports/page.tsx`, expect `PLAN_API_REPORTS` and `src/app/api/reports/[[...path]]/route.ts`. Your page stays at `/reports`. Without a reports page, `PLAN_REPORTS` suggests `/reports` itself.

Stop on `REFUSED_*` or any error. If the worker is `found`, keep it and skip setup. If it’s `missing`, review rewrites, middleware and existing callers before [fitting the templates and testing the handler offline](https://github.com/primitivesystemsdev/examples/blob/6bb6b5885d6001e511ac422dca4cf3951d2e5eee/examples/first-worker-package/README.md#add-a-background-worker-to-nextjs). This local check needs no account.

</details>

**Have a standalone Python function?** [Test your `calculate(batch)` through FastAPI](https://github.com/primitivesystemsdev/fastapi-background-worker/blob/c153384ed2938e04562bc271e4f766cdcf40352c/README.md#check-your-edited-worker) in a fresh copy of the starter with Python 3.11+ and uv. A separate worker picks up the request from a temporary SQLite queue. The sales example checks that the owner gets `{"total":33}` and another user gets `404`.

<details>
<summary>Test the CSV starter or use a coding agent</summary>

**Just testing the GitHub checkout?** In the root of the [CSV starter](https://github.com/primitivesystemsdev/node-background-worker#start-here), run `node --test first-export/demo.test.mjs` with Node 24.24+ on 24.x. A new process finishes 100,000 rows while an older request stays pending. The test removes its queue. No npm install.

**Preview the Node guide** for [Codex](https://primitivesystemsdev.github.io/examples/skills/#first-node-csv-worker/codex) or [GitHub Copilot](https://primitivesystemsdev.github.io/examples/skills/#first-node-csv-worker/github-copilot). Check for an existing copy first. Both can share `.agents/skills/first-node-csv-worker/`. To install offline, [copy the verified ZIP](https://github.com/primitivesystemsdev/examples/blob/938769038ea9746668af7d5336f31bd1954a99dd/docs/offline-skills.md#choose-one-guide). Installing the guide starts no worker.

**Using Claude Code?** [Preview the Node guide](https://primitivesystemsdev.github.io/examples/skills/#first-node-csv-worker/claude-code) or use the [Claude Code Templates walkthrough](https://www.aitmpl.com/component/skills/development/first-node-csv-worker) for First Worker 0.1.1 in a separate folder. Both guides use the name `first-node-csv-worker`. Choose one per project.

> My November CSV takes 90 seconds and the request times out after 10. Can I close the tab and get the file later? Check whether I need live rows and whether the app and worker can share a private disk that survives a restart. Plan a test with synthetic data and a lost reply. Run nothing.

[Try Worker Planner in Copilot CLI, VS Code or Codex CLI](https://github.com/primitivesystemsdev/examples/blob/94035b3f1820b5bd00f31a117ddb940d25f98921/examples/planner-plugin/README.md). In the guide’s sample prompt, put the Python worker on a second machine with no shared disk. The recommendation changes from `local_worker` to `database_queue`.

</details>

<details>
<summary>Run a Python worker on one machine</summary>

**Python 3.11+ with SQLite.** Use uv and Git to [match a 125-cent payment](https://github.com/primitivesystemsdev/sqlite-report-worker/blob/6d78b58daa409078eb16ed3fee4e5f51ae4bd0bb/README.md). Save `november` on private, persistent disk and close the terminal.

In the original `late-reports/` folder, run `uv run python -m late_reports check november sample.json`. [Finish the report](https://github.com/primitivesystemsdev/sqlite-report-worker/blob/6d78b58daa409078eb16ed3fee4e5f51ae4bd0bb/README.md#check-the-request) only if it’s pending and no worker is running. Expect `"minimumInvoices": 2`.

**Your own Python code?** [Verify and unpack the ZIP](https://github.com/primitivesystemsdev/examples/blob/f11b8df7f038584145dcc21c6dcc898d51ce3b90/python/first_worker/README.md#run-a-batch-without-http). [Total two shifts with a local helper](https://github.com/primitivesystemsdev/examples/blob/f11b8df7f038584145dcc21c6dcc898d51ce3b90/python/first_worker/README.md#try-a-package-from-your-source-tree) (150 minutes) or [keep separate daily totals with Injex](https://github.com/primitivesystemsdev/examples/blob/f11b8df7f038584145dcc21c6dcc898d51ce3b90/python/first_worker/README.md#try-an-existing-function-with-its-python-packages). Review the files, approve once and finish in the same folder.

Lost a batch reply? Run `python3 -EBS -m first_worker receipt` in the original batch folder. [Check the saved revision](https://github.com/primitivesystemsdev/examples/blob/f11b8df7f038584145dcc21c6dcc898d51ce3b90/python/first_worker/BATCH.md#if-a-reply-is-lost-or-a-command-fails) instead of approving again.

</details>

<details>
<summary>Try your own TypeScript function or a React export</summary>

In your app package, substitute your pure export and a small synthetic `sample.json`. Use Node 24.24+ (24.x) or 26.15.1+ (26.x) and npm 11. npm may download First Worker.

```sh
npx --workspaces=false --ignore-scripts --yes @primitivesystemsdev/first-worker@0.90.1 --try-function './src/report.ts#buildReport' < sample.json
```

**Is the function in a Next.js route folder?** Keep the quotes and use the [literal path](https://github.com/primitivesystemsdev/examples/blob/dcb5381e81655affd2b3ca6744919e1565a7f959/examples/first-worker-package/README.md#nextjs-route-folders), for example `'./app/(dashboard)/reports/[id]/report.mts#buildReport'`. Put a sample ID in the JSON. The function needs to work outside Next.js.

Look for `"mode":"review"`. No app code runs. The digest covers only the entry file. Read the function and its imports. [Time one call](https://github.com/primitivesystemsdev/examples/blob/6bb6b5885d6001e511ac422dca4cf3951d2e5eee/examples/first-worker-package/README.md#try-your-function-before-choosing-a-queue) only if you trust the code with file and network access. The trial prints the answer and discards its queue.

**Does the report import a workspace package?** A rebuilt pricing file can turn a 2,500-cent preview into a 2,600-cent invoice while the report source stays the same. [Check the build before pickup](https://github.com/primitivesystemsdev/examples/blob/dcb5381e81655affd2b3ca6744919e1565a7f959/examples/first-job.md#when-a-workspace-package-changes) and keep it available until the queue drains.

**Two customers click at once.** If both reports take 90 seconds, one worker needs 180 seconds to finish the second. [Check a 100-second deadline with two timed trials](https://github.com/primitivesystemsdev/examples/blob/dcb5381e81655affd2b3ca6744919e1565a7f959/examples/first-worker-package/README.md#can-two-customers-run-this-report-at-once). The trials run one after the other. Only repeat a pure calculation you trust.

[Try 200 sales batches](https://github.com/primitivesystemsdev/nextjs-background-jobs/blob/0a6621a522b8d97851e7816aba9731b82c20a476/sales/README.md) without installing Next.js. Expect 97,059 cents.

**React with Vite?** [Try a CSV export](https://github.com/primitivesystemsdev/vite-react-csv-worker) with `node check.mjs` before installing anything. It discards the reply, reopens the request and verifies 100,000 rows in a temporary folder. [Add it to an existing app](https://github.com/primitivesystemsdev/examples/blob/4555d745f8ab9403411e9f73d7c814dbddc21e0a/examples/vite-export/README.md#start-fresh) with a Node API and worker on one persistent disk. A static Vite build serves only the frontend.

Already tried to save November? Keep `first-export/` intact. Reopen the preview from the original parent folder and choose **Check November**. Don’t save again.

</details>

**[No persistent disk in production?](https://primitivesystemsdev.github.io/examples/where/#stateless)** [Check a forecast against a standalone copy](https://github.com/primitivesystemsdev/examples/blob/dcb5381e81655affd2b3ca6744919e1565a7f959/examples/first-worker-package/README.md#forecast-stock-for-a-serverless-app) on your development machine before uploading anything. Primitive runs TypeScript on small, non-sensitive JSON snapshots without network access.

<details>
<summary>Where should the job run?</summary>

**Using OpenDock in OpenCode V2?** [Check that First Worker is loaded](https://github.com/primitivesystemsdev/examples/blob/e3a64274c87a34a7e6dab7148f1033bff1b59981/docs/check-job-input.md#choose-a-worker-in-opencode). Try this with your own timings. Keep customer data out of the prompt.

> My report reads live orders and takes 90 seconds. Requests time out after 10 seconds. The report must finish if I close the tab. Ask me for any missing facts, then call `primitive_choose_worker` once. Show the path and next check. Don’t read files, run commands or start a job.

Expect `existing_queue` if your queue meets the deadline. Otherwise, expect `local_worker` if both processes can write to the same private, persistent disk on one machine, or `database_queue` if they can’t.

- [Compare a saved answer locally](https://github.com/primitivesystemsdev/examples/blob/dcb5381e81655affd2b3ca6744919e1565a7f959/examples/first-worker-package/README.md#take-a-finished-calculation-to-a-serverless-app) or [check a stock forecast with GitHub CLI](https://github.com/primitivesystemsdev/gh-first-worker/blob/6269849f904953b29aa432a115b5796867ec4911/README.md#check-a-stock-forecast) before any upload or spend. Keep paid receipts in PostgreSQL.
- **[One machine](https://primitivesystemsdev.github.io/examples/where/#report).** [Use SQLite](https://github.com/primitivesystemsdev/examples/blob/dcb5381e81655affd2b3ca6744919e1565a7f959/examples/first-worker-package/README.md#run-a-function-from-your-app) on private persistent disk. Close the terminal and check the same ID before pickup.
- **[Live rows](https://primitivesystemsdev.github.io/examples/where/#orders).** Share one PostgreSQL primary. [Bring a query](https://github.com/primitivesystemsdev/examples/blob/dcb5381e81655affd2b3ca6744919e1565a7f959/examples/first-worker-package/README.md#bring-your-own-postgresql-query) or [try overdue bills in Docker](https://github.com/primitivesystemsdev/examples/releases/tag/overdue-bills-c057225c). Stay well under five minutes. Try monthly orders in [Next.js](https://github.com/primitivesystemsdev/examples/blob/90ed2565560fe498006668e585691fa108d04f45/examples/next-postgres/README.md#add-one-app-router-route), [TanStack Start](https://github.com/primitivesystemsdev/examples/blob/dcb5381e81655affd2b3ca6744919e1565a7f959/examples/first-worker-package/README.md#run-a-background-job-in-tanstack-start) or [Node.js](https://github.com/primitivesystemsdev/examples/blob/dcb5381e81655affd2b3ca6744919e1565a7f959/examples/first-worker-package/README.md#start-a-postgresql-worker).

</details>

## See what a retry saves

In the [100,000-row browser simulation](https://primitivesystemsdev.github.io/examples/retry/), choose **Run both retries**. Keeping the request ID leaves one record. Changing it leaves two, even though the CSVs match. No install or signup. [Repeat with Node.js and SQLite](https://github.com/primitivesystemsdev/examples) and compare `records` in the JSON.

Save the request and owner before returning `202`. Simulate a lost reply and restart. Check the same ID. Only the owner should see a result.

<details>
<summary>Try a crash or a lost Next.js reply offline</summary>

[Local crash demo](https://github.com/primitivesystemsdev/examples/blob/dcb5381e81655affd2b3ca6744919e1565a7f959/examples/first-worker-package/README.md#test-a-crash-without-creating-a-project). Add `--json` for counts.

```sh
npx --workspaces=false --ignore-scripts --yes @primitivesystemsdev/first-worker@0.90.1
```

The worker crashes after saving a 100,000-row CSV. **Same ID, one record. New ID, two.** The demo deletes its queue.

**Next.js.** Check the ZIP’s SHA-256 against its release. Extract outside your app. Keep `node_modules/`. Use Bash or Zsh on macOS or Linux.

[Server Action rehearsal ZIP](https://github.com/primitivesystemsdev/examples/releases/tag/next-rehearsal-d89b4eea) · Run in `next-rehearsal/` with either Node version above.

```sh
unset NEXT_REPORT_TEST_SOCKET
node examples/next-hosted-report/report.test.mjs --rehearse
```

Expect nine passing tests. Two approval attempts send one request to a local stub. A fresh action checks `report-1` and sees `pending`, then `matched`. Compare the simulated hold of 1.8 US cents with the settled cost of 0.6 cents. Nothing is charged. The [earlier eight-test ZIP](https://github.com/primitivesystemsdev/examples/releases/tag/next-rehearsal-da4f39ba) skips the cost check.

[PostgreSQL ZIP](https://github.com/primitivesystemsdev/examples/releases/tag/next-offline-c1dea2ef) · Run in `next-offline/` on Node 24.24+ (24.x).

```sh
node --test examples/next-postgres/client.test.mjs
```

A new page checks the original ID after a simulated lost reply.

</details>

[Find your framework](https://github.com/primitivesystemsdev/examples/blob/c7da0975d0c1cba9930a697e60c85416a9a27dcc/WORKER-EXAMPLES.md#frameworks-and-tools).

## Find your original request

Keep the original folder, queue, owner, ID, input and job version. Skip setup and check before sending anything again.

- **Next.js** · Reopen the saved link in the same browser session. Check `2026-12` before downloading. If you lost the link, check **Recent exports**.
- **FastAPI hours** · In the original `fastapi-hours/`, [read the saved request](https://github.com/primitivesystemsdev/fastapi-background-worker/blob/14d63f385423052aeb5037c7766bf3994724401a/README.md#reopen-a-report-without-a-checkout) with `python3 -EB hours.py read`. Stop even if it says `pending`.
- **Streamlit** · [Check the saved answer](https://github.com/primitivesystemsdev/streamlit-worker-receipt/blob/5e7e2f7e2b08cc250019f38d256081cb397f61d8/examples/save-report/README.md#check-an-existing-report) in the original folder. Skip **Save report**.
- [Node.js app](https://github.com/primitivesystemsdev/examples/blob/main/docs/first-worker.md#did-my-request-save) · [Python trial](#reopen-the-python-result) · [Hosted trial](https://github.com/primitivesystemsdev/examples/blob/main/docs/hosted-export.md#keep-the-csv-or-recover-a-lost-reply) in the same browser profile or with the original CLI output.

<details>
<summary>Other requests and interrupted deployments</summary>

A fresh setup can have the same IDs. [Recover a Next.js report](https://github.com/primitivesystemsdev/examples/blob/a184462daf968d8c5d5f2649591c5abed664de59/docs/nextjs.md). If a PostgreSQL deploy stopped halfway, [check the stopped worker](https://github.com/primitivesystemsdev/examples/blob/56ffaeda9bc0e33572aca7dd6cb044dc7f556d0d/examples/postgres-report/README.md#check-a-worker-after-an-interrupted-deploy) before restarting it.

- [Confirm an invoice POST](https://github.com/primitivesystemsdev/examples/blob/a184462daf968d8c5d5f2649591c5abed664de59/docs/first-worker.md#recover-a-lost-http-reply), [recover an older CSV](https://github.com/primitivesystemsdev/examples/blob/a184462daf968d8c5d5f2649591c5abed664de59/docs/first-worker.md#save-a-csv-from-an-older-starter) or [check a saved forecast](https://github.com/primitivesystemsdev/examples/blob/ec9f7388ad5b97fbdb5bd1f9b4cb69041d7020ba/docs/worker-after-restart.md).
- For your own TypeScript job, [check the saved trial against your approval](https://github.com/primitivesystemsdev/examples/blob/0c74e6cad665ad3282c6379816f591fbaaf98f22/examples/bring-a-job/TERMINAL.md#read-the-original-records) or [check a finished report](https://github.com/primitivesystemsdev/gh-first-worker/blob/cdd682e43a14cb068c5e7c52433508fc19ce5dd9/README.md#try-a-finished-report-as-a-primitive-job).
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

[Search the shadcn registry](https://github.com/primitivesystemsdev/examples/blob/5b6e0083eed59ceae1a80ebfab051212764c758c/docs/shadcn.md#search-github-without-changing-the-project) at [v1.5.2](https://github.com/primitivesystemsdev/examples/releases/tag/registry-v1.5.2) before installing files.

</details>

<details>
<summary>Try FastAPI, Django or Flask</summary>

**CSV taking too long?** Preview the guide to [import invoices in Django with SQLite](https://primitivesystemsdev.github.io/examples/skills/#first-django-worker) or [resume a FastAPI export from PostgreSQL](https://primitivesystemsdev.github.io/examples/skills/#first-fastapi-worker). For offline use, [choose the matching 1.57.0 ZIP](https://github.com/primitivesystemsdev/examples/blob/938769038ea9746668af7d5336f31bd1954a99dd/docs/offline-skills.md#choose-one-guide). If you already submitted, check the original request ID instead of sending it again.

[Restart a FastAPI app](https://primitivesystemsdev.github.io/examples/fastapi/#lost-202) or [compare BackgroundTasks with a saved request](https://github.com/primitivesystemsdev/gh-fastapi-worker/blob/19a2dcc2516bd5aa5dd9660cc4bb528f311860c2/README.md#what-happens-if-the-process-stops-after-fastapi-sends-202). In [the recovery demo](https://github.com/primitivesystemsdev/gh-fastapi-worker/blob/19a2dcc2516bd5aa5dd9660cc4bb528f311860c2/README.md#recover-one-report-after-a-lost-202), two customers pick the same ID and only the approved report runs.

[Keep your FastAPI handlers](https://github.com/primitivesystemsdev/fastapi-background-worker/tree/8f8b6b38da1ecfeb0f85db525a946b983bfd946f#already-have-the-invoices-on-your-server), [mount a router](https://github.com/primitivesystemsdev/examples/blob/main/python/first_worker/app_jobs/README.md#connect-your-existing-app), [check when Django enqueue blocks](https://github.com/primitivesystemsdev/examples/blob/main/python/django_invoice/request.md) or [return 202 from Flask](https://github.com/primitivesystemsdev/examples/blob/main/python/README.md#how-can-flask-return-202-before-the-worker-starts).

</details>

<details>
<summary>Check a stalled, repeated or missing job</summary>

[Check BullMQ lock renewals](https://github.com/primitivesystemsdev/worker-delay#which-bullmq-error-did-you-see), [count committed writes](https://github.com/primitivesystemsdev/examples/blob/main/docs/retry-report.md), [verify the reporting date](https://github.com/primitivesystemsdev/examples/blob/main/docs/daily-inventory.md#why-did-cron-succeed-when-todays-report-is-missing) or [find missing runs in Nushell](https://github.com/nushell/nu_scripts/tree/bcc1b2328fb1fa20340951701c1fe9cf3f9e1c24/modules/primitive). [Replay your timings](https://github.com/primitivesystemsdev/gh-first-worker/blob/cdd682e43a14cb068c5e7c52433508fc19ce5dd9/README.md#will-one-worker-be-enough) before adding workers.

</details>

[Documentation](https://primitivesystems.dev/docs) · [Runtime limits](https://primitivesystems.dev/limits) · [Pricing](https://primitivesystems.dev/pricing) · [Support](https://primitivesystems.dev/support)
