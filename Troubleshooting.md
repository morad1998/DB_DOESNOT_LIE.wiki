Source in the repository: [`docs/lessons-learned.md`](https://github.com/morad1998/DB_DOESNOT_LIE/blob/main/docs/lessons-learned.md), [`concurrency/README.md`](https://github.com/morad1998/DB_DOESNOT_LIE/blob/main/concurrency/README.md)

# Lessons learned

Engineering lessons from building and running the experiment. The database facts are from one Oracle Autonomous AI
Database for Developers instance (Oracle AI Database 26ai, Release Update 23.26.4, region eu-frankfurt-1), December
2026, default READ COMMITTED isolation.

## 1. Parse SQLcl 26.2.2 output against the real tool

The orchestrator's first Live-mode start never reached a case. Gate G-1 runs three dictionary checks that must
return nothing. They returned nothing, and SQLcl 26.2.2 printed each empty result as:

```
0 rows selected.
```

The parser accepted only a line starting `no rows selected`, the form older SQLcl releases print. The simulator used
in testing printed the old form; no earlier spool of the project contained an empty result in either form, so the
difference was invisible until the real tool printed it. G-1 failed closed after only the read-only precheck, and
nothing in the database changed.

The fix accepts the whole line `0 rows selected.` (trailing blanks allowed) and nothing else, such as
`10 rows selected.`, and the error-block reader runs before it. It was regression-tested, including deliberately
wrong variants of the fix that the tests had to catch, before the next run. The scenario tests in this repository run
every scenario in both forms (`-EmptyForm legacy` and `-EmptyForm sqlcl26`).

A second detail surfaced later, during offline re-verification: the error header depends on where the statement came
from.

| Source | Header |
|---|---|
| script file (`@file`) | `Error starting at line : N File @ <path>`, then `In command -` on the next line |
| standard input | `Error starting at line : 1 in command -` on one line |

If you parse SQLcl output, test against output the real tool printed, in every input mode you use.

## 2. Fail closed, cheaply

Every gate (G-1 to G-4) checks a precondition and stops the run before the next database action if it does not hold.
The parser defect above cost one stopped start and no database change. The Live start conditions in this repository
follow the same rule: every condition is checked before a credential is read or a process started, and a refused
start writes its reasons and exits.

## 3. Read idle-session semantics before choosing a recovery command

A blocked test can leave an idle session holding a lock. Autonomous AI Database allows both
`ALTER SYSTEM KILL SESSION` and `ALTER SYSTEM CANCEL SQL`. CANCEL SQL looked gentler until the documentation was
read: "If the session is idle (no actively running SQL statement), the next SQL statement will be canceled."
[documentation, December 2026, not re-checked]. Here the blocker is idle by design, so CANCEL SQL would have cancelled
the harness's next statement and silently changed the experiment. It was rejected.

The bounded fallback was `ALTER SYSTEM KILL SESSION '<sid>,<serial#>' IMMEDIATE`, documented as rolling back ongoing
transactions and releasing all session locks, restricted to `SESSION_A` and `SESSION_B` of the run after a fresh
identity check, enabled only by `-AllowKillSession`, with no DROP in any path.

`MAX_IDLE_BLOCKER_TIME` read 5 on this database (observed in gate G-3). According to the Autonomous AI Database
documentation, the value is in minutes and values above 5 act as 5 on Autonomous AI Database
(https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/autonomous-initialization-parameters.html;
December 2026, not re-checked). The harness capped session A's idle blocking window at 40 seconds (a design limit,
never exceeded: no recovery was needed), far below five minutes, so we infer it could not have ended session A
during a case.

None of the recovery levels R-1 to R-4 was needed and no session was killed, so the recovery code never ran against a
database. It is tested offline only; we cannot claim it works on a database.

## 4. Write predictions down first

Hypotheses H1 to H7 and the predicted class of every case were written before the run, and the final rows were
predicted from the recorded outcomes. That made the H4 refutation visible and turned the final check into a row
comparison instead of a judgement.

## 5. For assertion waits, read `V$LOCK`, not only `BLOCKING_SESSION`

`V$SESSION.BLOCKING_SESSION` was empty in one of the three waits. `V$LOCK` (REQUEST on the waiter, BLOCK on the
holder, the same ID2) identified the pair in all three. See [oracle-assertion-locks.md](Oracle-Assertion-Locks).

## 6. Drive SQLcl on standard input carefully

Offline tests with SQLcl in `/nolog` mode showed that SQLcl reads a kept-open standard input line by line, but only if
nothing is written before its banner has been printed; input written earlier left SQLcl stuck in all three trials. The
orchestrator waits for the banner, settles, proves that the session answers a harmless `PROMPT`, and only then sends
anything else. `sql.exe` starts `java.exe` as a child process, so stopping a session means stopping the verified
process tree, and nothing else: other SQLcl or Java processes on the same machine are never touched.

## 7. Reproducibility has limits you should state

Each interleaving ran once, on one database that no longer exists. A new database is a new environment. The
repository therefore separates HISTORICALLY VERIFIED output from OFFLINE VERIFIED tooling and from NOT RE-EXECUTED
code, file by file.

## 8. Evidence integrity

- Every file the orchestrator wrote was sanitized when it was written and then checked for the protected values;
  raw spools stayed local.
- The evidence was kept under SHA-256 manifests, and an independent offline reconciliation after the database was
  terminated re-derived T1 to T8 and C0 to C7 from the sanitized records; it found no contradiction.
- One verification report had a formatting defect (a hash printed where a folder name belonged, and a wrong file
  count for that folder); the manifest itself was correct. The report was left unchanged and the defect recorded
  separately: evidence is corrected by addition, never by overwriting.
- Readers cannot check hashes of files that are not published. This repository publishes excerpts and a
  [SHA256SUMS](https://github.com/morad1998/DB_DOESNOT_LIE/blob/main/SHA256SUMS) for its own files.

## 9. Terminate the lab on purpose

A short-lived cloud database needs a deadline, reminders, a cost check and a guarded termination, all decided before
it exists. See [finops/README.md](Cloud-FinOps).

## SQLcl requirements

- SQLcl 26.2.2 was used in the lab; other versions were not tested.
- An empty result: SQLcl 26.2.2 printed `0 rows selected.`; older releases print `no rows selected`. The parser
  accepts exactly these two forms.
- Error headers differ for a script file (`Error starting at line : N File @ <path>`, then `In command -`) and for
  standard input (`Error starting at line : 1 in command -`). The parser handles both.
- Standard input: SQLcl must have printed its banner before anything is written to it; the orchestrator waits for
  the banner, then proves the session answers a harmless `PROMPT` before sending anything else.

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
