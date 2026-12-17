# Testing history: monopoly

Last updated 17 Dec 2026.

Repository: FChecklist/monopoly (product code MON; default branch `main`, not archived). Repo HEAD when this file was written: `8ada2199c6b1a937a6c99ad4079003cbd66a9a46`.

## 1. Scope and sources

- **Window:** 18 Oct 2026 to 17 Dec 2026. GitHub run times are UTC and were filtered by their UTC date.
- **Master note:** https://github.com/FChecklist/ops-register/blob/docs/testing-60-days-2026-12-17/portfolio/TESTING-COMMON-2026-12-17.md (this repo is in section 14, "Other repositories").
- **Registry:** `C:/ct/ops-reg-testing/tests.csv`, line 141 (the only registry row for this repo, dated 25 Nov 2026).
- **CI source:** GitHub Actions run list collected 17 Dec 2026 (68 runs fetched, all 68 in window).
- **Repo test commands:** `npm test` (from `package.json`), plus the CI checks in `.github/workflows/test.yml`. Section 7 lists them.

## 2. Dated test and check runs

Counts are workflow runs, not test cases. Test case counts for this repo are `unverified` in every source.

| Date (UTC) | Layer | What | Count or result | Commit | Source |
|---|---|---|---|---|---|
| 2026-11-25 11:50 | unit, plus security (secret scan) and static checks | "tests" workflow (`test.yml`), latest run, branch `p1/mark-139-2026-11-25` | success. In window: 34 of 34 passed | b040363ace32d4a34d2d23a3c09859c922f279c9 | https://github.com/FChecklist/monopoly/actions/runs/45608166944 ; `tests.csv` line 141 |
| 2026-11-19 15:52 | simulation (not one of the listed kinds) | "simulation" workflow (`sim.yml`), latest run, branch `main` | success. In window: 25 of 34 passed, 9 failed (17 to 19 Nov 2026) | b79d7c3085b506894c4b5b1c1d07642e70df9d66 | https://github.com/FChecklist/monopoly/actions/runs/44559715222 |

Layers not recorded for this repo in the window (integration, e2e, browser/UI, API, performance, independent audit, live smoke check): none in the sources. The `npm test` glob includes `test/contract-live.test.js`, but no run record shows whether it ran against a live provider: `unverified`.

## 3. CI run counts per workflow (in window)

| Workflow (file) | Runs in window | success | failure | cancelled or skipped | Oldest to newest (UTC) |
|---|---|---|---|---|---|
| tests (`test.yml`) | 34 | 34 | 0 | 0 | 2026-11-17 to 2026-11-25 |
| simulation (`sim.yml`) | 34 | 25 | 9 | 0 | 2026-11-17 to 2026-11-19 |
| **Total** | **68** | **59** | **9** | **0** | |

## 4. Latest run per workflow

| Workflow | Date and time (UTC) | Branch | Commit | Result | Run URL |
|---|---|---|---|---|---|
| tests | 2026-11-25 11:50 | p1/mark-139-2026-11-25 | b040363ace32d4a34d2d23a3c09859c922f279c9 | success | https://github.com/FChecklist/monopoly/actions/runs/45608166944 |
| simulation | 2026-11-19 15:52 | main | b79d7c3085b506894c4b5b1c1d07642e70df9d66 | success | https://github.com/FChecklist/monopoly/actions/runs/44559715222 |

## 5. Known failures and flaky results

- **"simulation": 9 of 34 runs failed** between 17 and 19 Nov 2026. The master note (section 14) records the count. The cause is `unverified`: no job log was read. The latest simulation run passed.
- **Flaky results:** none recorded in the sources. GitHub re-run history is not exposed by the run list, so reruns are not counted.
- **Owner-named failures (master note section 15):** none for this repo.

## 6. Gaps and open owner steps

- **Not live.** The README says no company may hold real data until Corporate Moneypenny is live and `test/contract-live.test.js` passes against it. No record in the window shows that test passing against a live provider. The demo provider is refused for a live company, per the README.
- **Security.** No SAST, DAST or pen-test record exists for this repo. The only secret and word scans recorded are the `test.yml` steps listed in section 2.
- **Performance.** No performance or load record exists for this repo in the window.
- **Independent audit.** No audit report for this repo is in the master note sections 16 or 21.
- **Owner steps (master note section 19):** none of T1 to T5, M1 to M7, A1, A2 or A6 names this repo.

## 7. How to run each suite

From the repo root (Node 22.5 or newer, per `package.json`):

- **All tests:** `npm test` (runs `node --test --test-concurrency=1 "test/*.test.js"`).
- **Word scan (words that belong to someone else's game):** `npm run scan` (runs `node scripts/scan-words.js`).
- **Secret scan:** `npm run secrets` (runs `node scripts/scan-secrets.js`).
- **Local server for manual checks:** `npm run dev` (runs `node scripts/dev-server.js`), then open http://localhost:8788.
- **CI extra checks (in `test.yml`, not in `package.json`):** `node scripts/scan-words.js`, `node scripts/scan-secrets.js`, `node scripts/make-openapi.js --check`, then `npm test`.
- **Simulation:** started from the `sim.yml` workflow (manual trigger, `workflow_dispatch`). Its exact command is in `.github/workflows/sim.yml` and was not read for this file.

## 8. Links

- Master note: https://github.com/FChecklist/ops-register/blob/docs/testing-60-days-2026-12-17/portfolio/TESTING-COMMON-2026-12-17.md
- Registry row: `C:/ct/ops-reg-testing/tests.csv`, line 141.
