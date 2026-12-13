Source in the repository: [`README.md`](https://github.com/morad1998/DB_DOESNOT_LIE/blob/main/README.md), [`sql/README.md`](https://github.com/morad1998/DB_DOESNOT_LIE/blob/main/sql/README.md), [`concurrency/README.md`](https://github.com/morad1998/DB_DOESNOT_LIE/blob/main/concurrency/README.md)

## 5. Prerequisites

For the SQL scripts:

- An Oracle AI Database 26ai database at Release Update 23.26.1 or later that you are allowed to change and then
  discard (the lab used Autonomous AI Database for Developers at Release Update 23.26.4; other editions and Release
  Updates were not tested).
- An administrative account that can create a user and grant `CREATE ASSERTION` (T1 checks this).
- SQLcl. The lab used SQLcl 26.2.2; other versions were not tested.

For the orchestrator (`concurrency/`):

- Windows with Windows PowerShell 5.1 (Desktop edition), in a session that is not elevated.
- SQLcl (`sql.exe`) and its SHA-256, which you compute and pass in.
- For Live mode only: a single-line connect descriptor file, two credential files encrypted with Windows DPAPI, and
  a disposable database that holds the smoke-test end state. See [concurrency/README.md](Reproduction-Guide#concurrency-experiment-c0-to-c7).

For the offline tests: Windows PowerShell 5.1 only (two tests also start SQLcl in `/nolog` mode, without a
connection).

## 6. Quick start

**A. Offline, no database (recommended first step).** From a Windows PowerShell 5.1 prompt in the repository root,
with an empty output folder outside the repository and without white space in its path:

```powershell
$out = 'C:\work\assertion-lab-tests'     # any new folder outside the repository, no white space
New-Item -ItemType Directory -Path "$out\unit", "$out\parser", "$out\scenarios" | Out-Null
powershell -NoProfile -ExecutionPolicy Bypass -File .\concurrency\orchestrator\tests\P1CC_UnitTests.ps1   -OutDir "$out\unit"
powershell -NoProfile -ExecutionPolicy Bypass -File .\concurrency\orchestrator\tests\P1CC_ParserTests.ps1 -OutDir "$out\parser"
powershell -NoProfile -ExecutionPolicy Bypass -File .\concurrency\orchestrator\tests\P1CC_RunScenarios.ps1 -Ids S01 -Batch first -WorkRoot "$out\scenarios"
```

`-ExecutionPolicy Bypass` applies to that one process only. Read the scripts before you run them.

**B. The smoke tests on your own disposable database.** Start SQLcl in the repository root and run the scripts in
this order, connected as the user each script header names (details in [sql/README.md](Reproduction-Guide#sql-scripts)):

```
sql /nolog
SQL> CONNECT ADMIN@<your-connect-identifier>
SQL> @sql/smoke-tests/t1_environment_check.sql
SQL> @sql/schema/00_create_lab_user.sql
SQL> @sql/schema/01_grant_privileges.sql
SQL> CONNECT ASRT_PROBE@<your-connect-identifier>
SQL> @sql/schema/02_create_smoke_tables.sql
SQL> @sql/assertions/01_no_release_with_failed_insp.sql
SQL> @sql/smoke-tests/t4_t7_immediate_assertion.sql
SQL> @sql/schema/03_create_deferred_smoke_tables.sql
SQL> @sql/assertions/02_no_release_with_failed_insp_d.sql
SQL> @sql/smoke-tests/t8_deferred_assertion.sql
```

Compare what SQLcl prints with [evidence/smoke-tests/](https://github.com/morad1998/DB_DOESNOT_LIE/tree/main/evidence/smoke-tests).

**C. The concurrency experiment.** Live mode changes the database. Read
[concurrency/README.md](Reproduction-Guide#concurrency-experiment-c0-to-c7) first; it refuses to start unless every start condition holds.

## 11. Reproducibility

- **What you can re-run without a database:** the offline tests (section 6 A). They check the orchestrator's logic,
  its SQLcl output parser against the published lab excerpts, and 26 simulated scenarios in two SQLcl output forms.
- **What you can re-run with your own database:** the smoke tests (section 6 B) and, with care, the concurrency
  experiment (section 6 C). The lab database itself was terminated after the experiment; its results cannot be
  re-run without a new database, and a new database is a new environment: Release Update, tier, region and
  timing may differ.
- **What is not re-executed:** the lab-user script `00_create_lab_user.sql` and the orchestrator's rewritten
  credential reader and Live start conditions (see the status table in section 1).
- **Evidence integrity:** the lab's evidence was kept under SHA-256 manifests and checked in an independent offline
  reconciliation. Only excerpts are published here; readers cannot check hashes of files that are not published.
  [SHA256SUMS](https://github.com/morad1998/DB_DOESNOT_LIE/blob/main/SHA256SUMS) covers every published file of this repository.

# SQL scripts

The smoke-test SQL (T1 to T8) and two read-only verification scripts. Every statement in these files, except in
`schema/00_create_lab_user.sql`, was copied line for line from the scripts that ran in the lab with SQLcl 26.2.2 on
Oracle AI Database 26ai, Release Update 23.26.4 (2026-12-12 for the smoke tests, 2026-12-13 for the verification
queries). The original scripts were longer: they also printed session metadata and identity information, which is
not published.

What is new in each file: the `REM` header lines and the `PROMPT` lines. The expected results quoted in the `PROMPT`
lines restate the pass criteria that were fixed before the run; the inline `--` comments on the statements are
original. Nothing else was changed.

## Order and connections

Run from the repository root in SQLcl (`@sql/...`). The scripts do not connect by themselves: connect first as the
user named in the table. Every script sets `AUTOCOMMIT OFF` and `WHENEVER SQLERROR CONTINUE NONE`, so a rejected
statement is reported and the script carries on, as in the lab.

| Step | Script | Connect as | Test | Depends on | Status |
|---|---|---|---|---|---|
| 1 | `smoke-tests/t1_environment_check.sql` | ADMIN | T1 | - | HISTORICALLY VERIFIED |
| 2 | `schema/00_create_lab_user.sql` | ADMIN | - | step 1 | NOT RE-EXECUTED (see below) |
| 3 | `schema/01_grant_privileges.sql` | ADMIN | T2 | step 2 | HISTORICALLY VERIFIED |
| 4 | `schema/02_create_smoke_tables.sql` | ASRT_PROBE | T3 part 1 | step 3 | HISTORICALLY VERIFIED |
| 5 | `assertions/01_no_release_with_failed_insp.sql` | ASRT_PROBE | T3 part 2 | step 4, tables empty | HISTORICALLY VERIFIED |
| 6 | `smoke-tests/t4_t7_immediate_assertion.sql` | ASRT_PROBE | T4 to T7 | step 5; one session for the whole script | HISTORICALLY VERIFIED |
| 7 | `schema/03_create_deferred_smoke_tables.sql` | ASRT_PROBE | T8 part 1 | step 3 | HISTORICALLY VERIFIED |
| 8 | `assertions/02_no_release_with_failed_insp_d.sql` | ASRT_PROBE | T8 part 2 | step 7, tables empty | HISTORICALLY VERIFIED |
| 9 | `smoke-tests/t8_deferred_assertion.sql` | ASRT_PROBE | T8 | step 8 | HISTORICALLY VERIFIED |

In the lab, steps 4 to 6 ran in one session and steps 7 to 9 in another. Steps 4 and 5 were one script there; they
are split here only to separate the schema from the assertion. The same holds for steps 7 and 8.

After step 9 the schema holds the **smoke-test end state** that the concurrency experiment checks before it starts
(gate G-1 in [../concurrency/README.md](Reproduction-Guide#concurrency-experiment-c0-to-c7)):

| Table | Rows |
|---|---|
| `QC_LOTS` | (1, HOLD), (2, RELEASED) |
| `QC_INSPECTIONS` | (10, 1, FAIL), (20, 2, PASS) |
| `QC_LOTS_D` | (1, HOLD) |
| `QC_INSPECTIONS_D` | (10, 1, FAIL) |

and two assertions, `NO_RELEASE_WITH_FAILED_INSP` (NOT DEFERRABLE) and `NO_RELEASE_WITH_FAILED_INSP_D`
(DEFERRABLE, INITIALLY IMMEDIATE), both ENABLED and VALIDATED.

## Schema

| Object | Definition |
|---|---|
| `QC_LOTS` | `lot_id NUMBER` primary key `QC_LOTS_PK`; `status VARCHAR2(10) NOT NULL`, CHECK `QC_LOTS_STATUS_CK`: `HOLD` or `RELEASED` |
| `QC_INSPECTIONS` | `insp_id NUMBER` primary key `QC_INSP_PK`; `lot_id NUMBER NOT NULL`, foreign key `QC_INSP_LOT_FK` to `QC_LOTS`; `result VARCHAR2(4) NOT NULL`, CHECK `QC_INSP_RESULT_CK`: `PASS` or `FAIL` |
| `NO_RELEASE_WITH_FAILED_INSP` | `CHECK (NOT EXISTS (... l.status = 'RELEASED' AND i.result = 'FAIL'))`, defaults: ENABLE, NOT DEFERRABLE, INITIALLY IMMEDIATE, VALIDATE |
| `QC_LOTS_D`, `QC_INSPECTIONS_D` | The same columns, keys and foreign key, without the CHECK constraints on `status` and `result` |
| `NO_RELEASE_WITH_FAILED_INSP_D` | The same predicate on the `_D` tables, `DEFERRABLE INITIALLY IMMEDIATE` |

The smoke-test tables have no index on the foreign key column; the concurrency-test tables do
(`QC_INSP_C_LOT_IX`, in `concurrency/cases/sql/P1CC_01_SETUP_v1.sql`). Both assertions were created on empty tables.

## The lab user script (NOT RE-EXECUTED)

`schema/00_create_lab_user.sql` has the `CREATE USER ... QUOTA 50M ON data` form that ran in the lab. There the
password reached SQLcl on standard input from an encrypted local store and the session was not spooled. This
script instead asks for the password with `ACCEPT ... HIDE` and turns echo and substitution display off. That form
was not run against a database. Do not spool the session that runs it. `DATA` is the tablespace the lab used on
Autonomous AI Database; change it for another database.

## Verification scripts (read-only)

| Script | Connect as | What it reads |
|---|---|---|
| `verification/assertion_dictionary_views.sql` | ASRT_PROBE | `USER_ASSERTIONS`, `USER_ASSERTION_LOCK_MATRIX`, `USER_ASSERTION_DEPENDENCIES`, `USER_CONSTRAINTS`, `USER_OBJECTS`. The lock-matrix and dependency queries name `NO_RELEASE_WITH_FAILED_INSP_C`; change the name for another assertion |
| `verification/lock_observation.sql` | ADMIN (or an account that can read `V$SESSION`, `V$LOCK`, `V$LOCK_TYPE`, `V$TRANSACTION`, `V$PARAMETER`) | Idle-session limits, then one snapshot of the lab user's sessions, locks and open transactions. Run it from a separate session while two lab sessions work |

## Expected output

Compare with the excerpts in [../evidence/smoke-tests/](https://github.com/morad1998/DB_DOESNOT_LIE/tree/main/evidence/smoke-tests). Line numbers in the error headers
of those excerpts (`Error starting at line : 54 ...`) refer to the original lab scripts, not to these files.

## Cleanup

See [cleanup/README.md](https://github.com/morad1998/DB_DOESNOT_LIE/blob/main/sql/cleanup/README.md).

# Concurrency experiment C0 to C7

One concurrency-test assertion. Seven two-session interleavings. One controlled live run. The database also
contained two separate smoke-test assertions.

The experiment asks one question: when two sessions each make a change that is legal on its own, but together
would break the rule "no lot RELEASED with a FAIL inspection", does `CREATE ASSERTION` stop the second change? It
ran once, on 2026-12-13, on one Oracle Autonomous AI Database for Developers instance (Oracle AI Database 26ai,
Release Update 23.26.4, region eu-frankfurt-1), at the default READ COMMITTED isolation level. Each interleaving was
run once; the results are observations, not statistics. Nothing here supports a general concurrency claim beyond
these seven interleavings of one assertion shape.

## Files

| Path | What it is | Status |
|---|---|---|
| `cases/P1CC_STEP_SEQUENCE_v1.csv` | The 64-row step sequence: order, phase, case, session, step, timeout, completion rule, timeout action | HISTORICALLY VERIFIED (ran as published; one note in row 1 reworded) |
| `cases/sql/P1CC_00_PRECHECK_v1.sql` | Gate G-1, read-only, session S | HISTORICALLY VERIFIED (header and one PROMPT line new) |
| `cases/sql/P1CC_01_SETUP_v1.sql` | Tables, index, assertion, seed rows, setup facts, C0, gate G-2; session S | HISTORICALLY VERIFIED (header new) |
| `cases/sql/P1CC_02_CASE_STEPS_v1.sql` | Step catalog of sessions A and B | HISTORICALLY VERIFIED (header new) |
| `cases/sql/P1CC_03_OBSERVER_v1.sql` | Step catalog of the read-only observer O, including the recovery-only KILL template | HISTORICALLY VERIFIED (header and one comment line new) |
| `cases/sql/P1CC_04_FINAL_VERIFY_v1.sql` | Final verification F-1 to F-5, session V, read-only | HISTORICALLY VERIFIED (header new) |
| `orchestrator/P1CC_Orchestrator.ps1` | Entry point: Simulate, DryRun or Live mode | see below |
| `orchestrator/P1CC_OrchestratorLib.ps1` | All functions: process handling, step sending, SQLcl output parser, gates, classification, recovery, sanitizing | see below |
| `orchestrator/P1CC_SqlclSimulator.ps1` | A stand-in for SQLcl used by Simulate mode (synthetic output, no network) | OFFLINE VERIFIED |
| `orchestrator/tests/` | Offline tests (unit, parser, scenarios, SQLcl `/nolog`) | OFFLINE VERIFIED |

The orchestrator's run logic (step sending, markers, parsing, gates, classification, recovery, verdicts) is the one
that ran on 2026-12-13. For this repository it was changed only in: comments and a few record texts (internal
references removed; the R-4 message and the task name written into run records reworded); the case-file pins (the
published case files have new headers and LF line endings); how credentials and the SQLcl path are supplied; and the
start conditions of Live mode, including the checks on the output and case-file folders. The credential reader and
the start conditions are OFFLINE VERIFIED by the unit tests and NOT RE-EXECUTED against a database. The file names
keep the prefix `P1CC` they had in the lab, because the case files are pinned by name and SHA-256.

## Sessions

| Session | Account | Role |
|---|---|---|
| S | lab user ASRT_PROBE | Runs the precheck (G-1) and the setup with C0 (G-2) as `@file`, then exits |
| A, B | ASRT_PROBE | The two competing sessions; tagged `SESSION_A` and `SESSION_B` through `DBMS_APPLICATION_INFO.SET_MODULE`; receive one step at a time on standard input |
| O | administrative account | Read-only observer of `V$SESSION`, `V$LOCK`, `V$LOCK_TYPE`, `V$TRANSACTION`; the only session that may issue recovery (R-2) |
| V | ASRT_PROBE, fresh | Final verification after A and B have exited |

Every session is a separate SQLcl process started with `-nohistory -noupdates -L /nolog`, with `SQLPATH`,
`TNS_ADMIN`, `ORACLE_PATH` and `LOGIN_SQL` removed from its environment. Every session runs with `AUTOCOMMIT OFF`
and `EXITCOMMIT OFF`, so nothing is committed except by an explicit COMMIT step.

## Cases and hypotheses

Eight lots are seeded as HOLD (101, 201, 301, 401, 501, 502, 601, 701); there are no inspections.

| Case | Session A (first, transaction left open) | Session B | A ends with |
|---|---|---|---|
| C1 | `UPDATE` lot 101 to RELEASED | `INSERT` inspection 1011 FAIL for lot 101 | COMMIT |
| C2 | `INSERT` inspection 2011 FAIL for lot 201 | `UPDATE` lot 201 to RELEASED | COMMIT |
| C3 | `UPDATE` lot 301 to RELEASED | `INSERT` inspection 3011 PASS for lot 301 (twin of C1) | COMMIT |
| C4 | `INSERT` inspection 4011 PASS for lot 401 | `UPDATE` lot 401 to RELEASED (twin of C2) | COMMIT |
| C5 | `UPDATE` lot 501 to RELEASED | `INSERT` inspection 5021 FAIL for lot 502 (different lot) | COMMIT |
| C6 | `UPDATE` lot 601 to RELEASED | `INSERT` inspection 6011 FAIL for lot 601 | ROLLBACK |
| C7 | `INSERT` inspection 7011 FAIL for HOLD lot 701 | `INSERT` inspection 7012 FAIL for lot 701 | COMMIT |

C0, the single-session control, runs in session S during setup: a FAIL inspection for lot 101 (allowed), then
releasing lot 101 in the same transaction (must be rejected), then ROLLBACK.

| Hypothesis | Statement before the run | Outcome |
|---|---|---|
| H1 | No violating state is ever committed | Held (F-1 = 0; every CASE_VERIFY = 0) |
| H2 | C1 and C2: B waits, then fails with ORA-08601 after A commits | Observed |
| H3 | C5: no wait (different lots) | Observed |
| H4 | The enqueue is keyed on the lot, not on the value: the twins C3 and C4 wait, then succeed | **Refuted**: neither twin waited |
| H5 | C6: B waits; after A's ROLLBACK, B succeeds | Observed |
| H6 | C7: decided by the lock modes the database reports for the assertion | Consistent with no wait |
| H7 | The assertion enqueue is held until the holder's transaction ends | Observed in C1, C2 and C6 |

## Classification and verdicts

Session B's statement is classified from what happens in the 10-second probe window:

| Class | Meaning |
|---|---|
| NB-OK | not blocked, succeeded |
| NB-ERR | not blocked, failed |
| BL-OK | blocked, then succeeded after A ended |
| BL-ERR | blocked, then failed after A ended |

Each case gets a verdict: HELD (C1, C2: the violating change was rejected naming the assertion), PASS (both changes
allowed and committed, or C6: B committed after A's rollback), FINDING (an unexpected rejection or error, recorded),
BYPASS (a violating pair after both transactions ended) or INCONCLUSIVE.

The experiment verdict is ENFORCEMENT FAILURE if any case is BYPASS or F-1 finds a violating pair. Otherwise it is
ENFORCEMENT HELD only if all eleven validity conditions hold; any unmet condition makes it INCONCLUSIVE:

1. gates G-1 to G-4 passed;
2. all seven cases ran and closed;
3. C1 and C2 are HELD;
4. C3 to C7 are PASS or FINDING;
5. F-3: the smoke-test rows are unchanged;
6. the clean check found 0 sessions and 0 transactions of the lab user;
7. F-4: three assertions, all ENABLED and VALIDATED;
8. F-2: the final rows equal the rows predicted from the recorded case outcomes, row for row;
9. every step stayed within its time cap;
10. no recovery action was needed;
11. every statement result and every marker is accounted for.

**Historical result (2026-12-13):** C1 and C2 BL-ERR (HELD); C3, C4, C5 and C7 NB-OK (PASS); C6 BL-OK (PASS); all
eleven conditions met; verdict ENFORCEMENT HELD. Evidence: [../evidence/concurrency/](https://github.com/morad1998/DB_DOESNOT_LIE/tree/main/evidence/concurrency).

## The 64-row step sequence

`cases/P1CC_STEP_SEQUENCE_v1.csv` is the whole run; the orchestrator executes it row by row and never reorders it.

| Rows | Phase | What happens |
|---|---|---|
| 1 to 3 | PRE | Session S runs the precheck (gate G-1) and the setup with C0 (gate G-2) as `@file`, then exits with no open transaction |
| 4 to 8 | RUN | Observer O starts (read-only), gate G-3 (`O_PREFLIGHT`); sessions A and B start; gate G-4 baseline snapshot |
| 9 to 57 | RUN | Seven cases, seven rows each (below) |
| 58 to 62 | END | A and B exit (`EXITCOMMIT OFF`); clean check (0 sessions, 0 transactions); object map; O exits |
| 63 to 64 | POST | Fresh session V runs the final verification F-1 to F-5 as `@file`, then exits |

The seven rows of every case:

| # | Session | Step | Timeout | Rule |
|---|---|---|---|---|
| 1 | A | `Cn_A1` | 15 s | A's first DML; nothing else is open, so it must not wait |
| 2 | B | `Cn_B1` | 10 s probe | marker within 10 s = not blocked; otherwise blocked, and the statement stays pending |
| 3 | O | `O_SNAPSHOT` | 30 s | evidence while A is open (and while B waits, if it does) |
| 4 | A | `TX_COMMIT` (C6: `TX_ROLLBACK`) | 15 s | A ends its transaction |
| 5 | B | resume `Cn_B1` | 30 s | only if B was blocked: it must return within 30 s after A ended |
| 6 | B | `TX_COMMIT` | 15 s | B always attempts COMMIT (adversarial path) |
| 7 | A | `CASE_VERIFY` | 15 s | read-only count of violating pairs; above 0 stops the cases |

## How a step is sent

Sessions A, B and O are fed on standard input, one step at a time. After each step the orchestrator sends a marker
line such as `PROMPT @@P1CC 10 C1_B1 DONE@@`. SQLcl prints the marker only after the previous statement has
returned, so the marker is the completion signal; a step whose marker has not arrived is still running. The parser
splits SQLcl's output between markers into statement results (rows, empty result, DML feedback, COMMIT/ROLLBACK,
error block) and fails closed on anything it does not recognise.

## Gates and final checks

| Gate | Where | Passes only if |
|---|---|---|
| G-1 | precheck, session S | the session user is ASRT_PROBE; the smoke-test rows and the two smoke-test assertions are in their end state ([../sql/README.md](Reproduction-Guide#sql-scripts)); none of the experiment's names is in use (three queries, each must return nothing); the quota is recorded |
| G-2 | setup, session S | the assertion is ENABLED and VALIDATED; the lock matrix and dependencies are recorded; C0 is rejected naming `NO_RELEASE_WITH_FAILED_INSP_C`; the seed state is 8 lots HOLD, 0 inspections, 0 violating pairs |
| G-3 | observer preflight | `V$SESSION`, `V$LOCK`, `V$LOCK_TYPE` and `V$TRANSACTION` are readable; the idle-session limits are recorded |
| G-4 | baseline snapshot | exactly `SESSION_A` and `SESSION_B` exist for the lab user, idle, with no transaction |

| Check | Final verification, session V |
|---|---|
| F-1 | committed violating pairs in the experiment tables: expected 0 |
| F-2 | the experiment rows, compared with the rows predicted from the recorded case outcomes |
| F-3 | the smoke-test rows, unchanged from the precheck |
| F-4 | three assertions, all ENABLED and VALIDATED |
| F-5 | the constraints of the experiment tables and of the internal assertion tables |

A gate that fails stops the run before the next database action. On 2026-12-13 every gate passed.

## Time limits

| Limit | Value | Source |
|---|---|---|
| Probe window for B's first statement | 10 s | design |
| B must return after A ended | 30 s | design |
| A's end must return (otherwise the A2 wait path) | 30 s | design |
| A's idle blocking window / A's whole transaction | 40 s / about 70 s | design |
| Run phase / whole experiment | 20 min / 30 min | design |

Waits in the lab lasted as long as the harness kept A open (the 10 s probe window, the snapshot, then A's end).
These times reflect the test harness's pacing, not database performance.

## Recovery design (never executed)

No recovery level was needed on 2026-12-13, so none of this code ran against a database. It is OFFLINE VERIFIED by
the simulator scenarios and the SQLcl `/nolog` tests only.

| Level | Trigger | Action |
|---|---|---|
| R-1 | a case cannot be completed normally (for example B did not return in time) | ROLLBACK to A; wait up to 30 s for B's pending statement; ROLLBACK to B; snapshot; no further case |
| R-2 | an experiment session does not return (still pending 30 s after R-1, or A's end not back within 30 s), or still exists at the clean check | from O only, and only if the run was started with `-AllowKillSession`: `ALTER SYSTEM KILL SESSION '<sid>,<serial#>' IMMEDIATE` for `SESSION_A` or `SESSION_B`, after their SID, serial number and ACTION are re-identified in a fresh snapshot; poll every 5 s for up to 60 s, then stop the client process; without `-AllowKillSession`, R-2 becomes R-4 |
| R-3 | a client process does not exit within 30 s | stop that SQLcl process tree (sql.exe and its java.exe child); then a fresh clean check |
| R-4 | anything R-2 cannot resolve within 5 minutes, or an unidentifiable session | STOP and report to the operator; no further database action |

No path drops anything. KILL is never issued for a session that is not `SESSION_A` or `SESSION_B` of this run.
`ALTER SYSTEM CANCEL SQL` was rejected during design; the reason is in
[../docs/lessons-learned.md](Troubleshooting).

## SQLcl requirements

- SQLcl 26.2.2 was used in the lab; other versions were not tested.
- An empty result: SQLcl 26.2.2 printed `0 rows selected.`; older releases print `no rows selected`. The parser
  accepts exactly these two forms.
- Error headers differ for a script file (`Error starting at line : N File @ <path>`, then `In command -`) and for
  standard input (`Error starting at line : 1 in command -`). The parser handles both.
- Standard input: SQLcl must have printed its banner before anything is written to it; the orchestrator waits for
  the banner, then proves the session answers a harmless `PROMPT` before sending anything else.

## Modes

| Mode | Database | SQLcl | Use |
|---|---|---|---|
| Simulate | none | none: every session is `P1CC_SqlclSimulator.ps1` | logic, recovery paths, verdicts (scenario tests) |
| DryRun | none | real SQLcl in `/nolog`; every step becomes `PROMPT` lines; no SQL, no CONNECT | process handling, markers, timeouts, process-tree stops |
| Live | yes: **it changes the database** | real SQLcl | the experiment |

## Offline tests

Run from a Windows PowerShell 5.1 prompt in the repository root. Every output folder must exist, be outside the
repository and have no white space in its path. Results observed when this repository was prepared are in the last
column (OFFLINE VERIFIED).

| Test | Command | Needs | Result |
|---|---|---|---|
| Unit tests | `powershell -NoProfile -ExecutionPolicy Bypass -File .\concurrency\orchestrator\tests\P1CC_UnitTests.ps1 -OutDir <folder>` | nothing | 162 of 162 PASS |
| Parser tests (lab excerpts) | `... \tests\P1CC_ParserTests.ps1 -OutDir <folder>` | nothing | 49 of 49 PASS |
| Scenarios | `... \tests\P1CC_RunScenarios.ps1 -Ids <ids> -Batch <name> -WorkRoot <folder> [-EmptyForm legacy\|sqlcl26]` | nothing | 26 of 26 PASS in each empty-result form |
| SQLcl `/nolog` (N01) | `... \tests\P1CC_SqlclNolog.ps1 -OutDir <folder> -SqlclPath <sql.exe> -SqlclSha256 <sha256>` | SQLcl 26.2.2, no database | 14 of 14 checks PASS |
| DryRun (N02, N03) | `... \tests\P1CC_DryRunTests.ps1 -Id N02\|N03 -OutDir <folder> -SqlclPath <sql.exe> -SqlclSha256 <sha256>` | SQLcl 26.2.2, no database | N02 17 of 17, N03 17 of 17 checks PASS |

The scenario ids are listed by `Get-T1Scenarios` in `tests/P1CC_TestLib.ps1`: S01, S02a to S02d, S03a, S03b, S04a,
S04b, S05a, S05b, S06, S07a, S07b, S08a to S08f, S09 to S14. The recovery scenarios (S08) wait through their real
timeouts and take several minutes each.

## Live mode: configuration (read all of it first)

Live mode creates `QC_LOTS_C`, `QC_INSPECTIONS_C`, the index `QC_INSP_C_LOT_IX` and the assertion
`NO_RELEASE_WITH_FAILED_INSP_C` in the lab user's schema, and inserts and updates rows. Use only a disposable
database that holds the smoke-test end state, and only an account set you are allowed to use for this.

It refuses to start, before reading any credential or starting any process, unless all of these hold:

- `-AcknowledgeDatabaseChanges` is given and `-ConfirmLabDatabase` is exactly `DISPOSABLE-LAB-DATABASE`;
- `-CompleteBeforeUtc` (format `yyyy-MM-ddTHH:mm:ssZ`) is at least 30 minutes (the whole-experiment cap) ahead;
- the six case files match their pinned SHA-256 values (`P1CC_OrchestratorLib.ps1`), so do not edit them;
- `-SqlclPath` exists and its SHA-256 equals `-SqlclSha256`;
- `-DescriptorFile` holds one connect descriptor on a single line: an opening parenthesis followed by the keyword
  `DESCRIPTION` and `=` (any letter case; the form used on the right-hand side of a `tnsnames.ora` entry), without
  white space and without a wallet reference, and its SHA-256 equals `-DescriptorSha256`;
- `-AdminCredentialFile` and `-ProbeCredentialFile` exist outside the repository;
- the session is Windows PowerShell 5.1 and not elevated; no test-only parameter is given;
- `-OutDir` is outside the repository, and neither it nor the repository path contains white space (SQLcl receives
  `@<path>` for the case files).

**1. Credential files (Windows DPAPI).** Only the same Windows account on the same computer can decrypt them. The
reader refuses a file whose owner is not the current account, or whose access list (inherited entries included)
allows anyone else:

```powershell
$dir = 'C:\lab-private'                       # outside the repository, no white space
New-Item -ItemType Directory -Path $dir | Out-Null
Read-Host -AsSecureString 'ADMIN password' | ConvertFrom-SecureString | Set-Content -Path "$dir\admin.cred" -Encoding ASCII
Read-Host -AsSecureString 'ASRT_PROBE password' | ConvertFrom-SecureString | Set-Content -Path "$dir\probe.cred" -Encoding ASCII
$me = [Security.Principal.WindowsIdentity]::GetCurrent().User.Value
foreach ($f in "$dir\admin.cred", "$dir\probe.cred") {
    icacls $f /inheritance:r /grant:r "*${me}:(R,W)" | Out-Null      # this account only, no inherited entries
}
```

The passwords must not contain a double quote, white space or `&`; the orchestrator refuses such a value. These
steps were checked offline with a synthetic value when this repository was prepared: the file they produce is read
back correctly, and a file without the `icacls` step is refused.

**2. Connect descriptor and hashes.**

```powershell
. .\concurrency\orchestrator\P1CC_OrchestratorLib.ps1        # defines functions only
Get-P1cTextSha ([IO.File]::ReadAllText('C:\lab-private\descriptor.txt').Trim())   # -DescriptorSha256
(Get-FileHash -LiteralPath 'C:\path\to\sqlcl\bin\sql.exe' -Algorithm SHA256).Hash  # -SqlclSha256
```

**3. Run.**

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\concurrency\orchestrator\P1CC_Orchestrator.ps1 -Mode Live `
  -OutDir C:\lab-runs\run1 -Label run1 `
  -SqlclPath C:\path\to\sqlcl\bin\sql.exe -SqlclSha256 <sha256> `
  -DescriptorFile C:\lab-private\descriptor.txt -DescriptorSha256 <sha256> `
  -AdminCredentialFile C:\lab-private\admin.cred -ProbeCredentialFile C:\lab-private\probe.cred `
  -CompleteBeforeUtc <yyyy-MM-ddTHH:mm:ssZ> -ConfirmLabDatabase DISPOSABLE-LAB-DATABASE -AcknowledgeDatabaseChanges
```

Optional: `-ClientPublicIp <address>` adds your client's public IPv4 address to the values the sanitizer replaces;
`-AllowKillSession` enables recovery level R-2. A refused start writes `P1CC_live_refused_<time>.json` with the
reasons and exits with code 3.

**Outputs.** Every file the orchestrator writes is sanitized and then checked for the protected values
(`*_secret_check.json`). The raw spools (`*_spool_RAW_LOCAL_ONLY.txt`) are not sanitized: keep them local, never
commit or publish them (`.gitignore` excludes them). Credentials reach SQLcl on standard input only; nothing secret
goes on a command line.
