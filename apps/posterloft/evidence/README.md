# Posterloft 0.1.0: evidence index

Scope of this version: the five workflows over MCP. The four attendee pages and the evaluation dataset for 2025 and 2026 are not in this version, so the GUI and date-report columns below are "not in this version".

Checked on 2026-12-08 at repository revision `4d815e7c733d100a6783b1d59048c7eb0e450af6` (runtime 1.6.0, Core API 1.2.0) with Node.js v25.6.1 on macOS. Every command runs from a clean checkout with no credentials and no network.

## Commands and results

| Command | What it exercises | Result |
| :--- | :--- | :--- |
| `cd apps/posterloft && npm test` | 104 App-only business tests: contract (8), seed rules (27), reads (15), agenda and calendar export (15), author files (9), presenter and requests (9), events (21) | 104 passed, 0 failed |
| `cd apps/posterloft && npm run example` | A walk-through on fresh synthetic data: take over a co-authored poster, upload its e-poster, export the agenda, revision 3 | Ends with the moved entry at SEQUENCE 1 |
| `npm run app:verify -- --app apps/posterloft` | The public verifier: package load, standalone tests, real MCP read, authority, seed load and rejection, event commit, deduplication, reset, restart | Passed: 49 checks and both stages (business tests, event example) |
| `node --test apps/posterloft/tests/runtime.integration.cjs` | Real Core over stdio with separate Agent and Infra connections; the real Calendar and Files packages | 8 passed, 0 failed |
| `npm test` (repository root) | The repository's own 22 stages, with Posterloft present and the root registry unchanged | 22 of 22 stages passed |
| `cd apps/posterloft && npm run contracts:check` and `node dev/build-fixture.cjs --check` | Generated contract files and the smoke fixture equal their sources | No drift |

## Workflow to test

| Workflow / requirement | Scope | Reference and implemented screenshots | Business tests | Real MCP tests | Dependency result | Verdict and remaining gap |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Program: search, session, paper, changes between revisions, earlier revisions, withdrawn papers | Required | Not in this version | `suite-reads.cjs` | `runtime.integration.cjs`: reads report the version they observed and change nothing | None | Passed over MCP |
| Personal agenda: star, unstar, moved until acknowledged, withdrawn stars | Required | Not in this version | `suite-agenda.cjs`, `suite-events.cjs` (revision moves and withdrawals) | `runtime.integration.cjs`: commit, receipt, idempotent retry, stale version, refused write | None | Passed over MCP |
| Author files: checklist from the rule, upload, replace, withdraw, lock at the deadline | Required | Not in this version | `suite-files.cjs`, `suite-reads.cjs` (checklist, virtual list, no rule) | `runtime.integration.cjs`: upload from Files, tampered upload refused | Files 1.0.0, see below | Passed over MCP |
| Presenter and slot: name the presenter, cutoff, requests, review | Required | Not in this version | `suite-presenter.cjs`, `suite-events.cjs` (review: approved, three decline reasons, filing order) | `runtime.integration.cjs`: the cutoff follows the supplied time; a Task policy that withholds `presenter.set` | None | Passed over MCP |
| Policies and announcements: version in force, `as_of`, by number, `no_policy` | Required | Not in this version | `suite-reads.cjs`, `suite-events.cjs` (publish, backdated, duplicate) | Covered by the event and clock test | None | Passed over MCP |
| Six events, each accepted and rejected | Required | N/A | `suite-events.cjs` (21 tests); the six examples of the proposal validate against the event schema in `suite-contract.cjs` | `runtime.integration.cjs`: event time, duplicate event, rejected event rolls the clock back, reset | None | Passed |
| Posterloft to Calendar | Delivered, through separate Agent calls | N/A | `suite-agenda.cjs`: text form, folding, UID and SEQUENCE | `runtime.integration.cjs`, two tests: every exported text imports into the real Calendar with the same UID, times, title, location and sequence; after a revision the second export updates the same events; an entry that left by a revision or an unstar imports as cancelled; the same text twice is a no-op; an older text is refused with `stale_event`; two posters of one session exported per paper give `calendar_overlap` with Calendar unchanged; Posterloft is unchanged by an import | Passed. Carried by the agent: no message is sent between the Apps. |
| Files to Posterloft | Delivered, through separate Agent calls | N/A | `suite-files.cjs`: bytes built in the test, including a file object that carries `media` | `runtime.integration.cjs`, test "Files to Posterloft": a PDF put into the real Files package, read back with `files.read` and uploaded as returned; digest, size, name and type on the slot equal the file's; the `media` schema equals the one in `files.put`; a tampered upload is refused and writes nothing; Files is unchanged | Passed |
| Mail notices | Deferred | N/A | None | None | None | Not delivered, not claimed |
| GUI: four attendee pages, reference screenshots, layout comparison | Not in this version | Not in this version | None | None | None | Open |
| Evaluation data, 2025-01-01 to 2026-12-31, and its coverage report | Not in this version | N/A | None | None | None | Open. The smoke fixture (`fixtures/minimal.json`, one edition, 40 papers) is generated and checked for drift. |

## Remaining for a reviewer or a later version

- The four attendee pages with their browser tests, reference captures and layout report.
- The evaluation dataset for 2025 and 2026 with its anchor and coverage report.
- Human review of the workflow against the reference site.
- Publishing hub notices to Mail.
