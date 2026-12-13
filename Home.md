Source in the repository: [`README.md`](https://github.com/morad1998/DB_DOESNOT_LIE/blob/main/README.md)

# CREATE ASSERTION under two-session concurrency on Oracle AI Database 26ai

A small, fully traced experiment with SQL Assertions. One manufacturing quality-control rule is declared once as a
`CREATE ASSERTION`, then exercised by eight smoke tests (T1 to T8) and by seven two-session interleavings (C1 to C7,
after a single-session control C0). The SQL ran in SQLcl; the two-session runs were driven by a PowerShell
orchestrator, with a read-only observer session that recorded waits and locks.

> **Scope of every result in this repository.** Observed on one Oracle Autonomous AI Database for Developers
> instance (Oracle AI Database 26ai, Release Update 23.26.4, region eu-frankfurt-1), in December 2026, at the
> default READ COMMITTED isolation level. Each interleaving was run once; the results are observations, not
> statistics. One assertion shape was tested: a two-table NOT EXISTS with an equijoin and literal predicates (no lot
> RELEASED with a FAIL inspection). The lab database was terminated after the experiment, so nothing in this
> repository was re-run against a database when it was prepared.

## 1. Overview

One concurrency-test assertion. Seven two-session interleavings. One controlled live run. The database also
contained two separate smoke-test assertions.

| Part | What it is | Status |
|---|---|---|
| `sql/` | The smoke-test SQL (T1 to T8), copied line for line from the scripts that ran on 2026-12-12, plus read-only verification queries | HISTORICALLY VERIFIED |
| `sql/schema/00_create_lab_user.sql` | Creates the lab user; written for this repository in the form that ran, with a hidden password prompt | NOT RE-EXECUTED |
| `concurrency/cases/` | The step sequence (64 rows) and the five SQL files of the concurrency run of 2026-12-13; new are only the header lines and three reworded text lines (a PROMPT, a comment, a note; see [concurrency/README.md](Reproduction-Guide#concurrency-experiment-c0-to-c7)) | HISTORICALLY VERIFIED |
| `concurrency/orchestrator/` | The PowerShell orchestrator, its SQLcl simulator and its offline tests | OFFLINE VERIFIED; the run logic is the one that ran on 2026-12-13; the credential reader and the start conditions of Live mode were rewritten for this repository and are NOT RE-EXECUTED against a database |
| `evidence/` | Sanitized excerpts of what SQLcl printed in the lab | HISTORICALLY VERIFIED |
| `docs/` | Architecture, lock observations, defense in depth, Cloud FinOps, lessons, limitations | Documentation |

The three status labels are used throughout:

- **HISTORICALLY VERIFIED**: ran in the lab in December 2026; the outputs are in `evidence/`.
- **OFFLINE VERIFIED**: checked without a database when this repository was prepared (PowerShell parsing, unit
  tests, parser tests against the published excerpts, simulator scenarios, SQLcl in `/nolog` mode).
- **NOT RE-EXECUTED**: written or changed for publication and never run against a database.

## 2. The manufacturing QC problem

The business rule:

> A production lot must never be RELEASED while it has an inspection marked FAIL.

The lab models it with two tables: lots (`status` is `HOLD` or `RELEASED`) and inspections (`result` is `PASS` or
`FAIL`, with a foreign key to the lot). The rule lives between rows of two tables, so ordinary constraints cannot
hold it:

- a CHECK constraint sees one row;
- a foreign key ensures that the lot exists, not what state it is in;
- a trigger or an application check can read the other table, but at READ COMMITTED two sessions can each read a
  clean picture, each make a change that is legal on its own, and together commit a state that breaks the rule.
  Session A releases lot 101 while session B records a FAIL inspection for lot 101; neither sees the other's
  uncommitted change. This is write skew.

## 9. Key findings

Observed on one Oracle Autonomous AI Database for Developers instance (Oracle AI Database 26ai, Release Update
23.26.4, region eu-frankfurt-1), December 2026, default READ COMMITTED isolation. Each interleaving was run once;
the results are observations, not statistics. One assertion shape: a two-table NOT EXISTS with an equijoin and
literal predicates.

1. `CREATE ASSERTION` worked and was enforced in every smoke test, on both sides of the relationship, and in deferred
   mode at COMMIT.
2. Enforcement held in all seven tested two-session interleavings. In both tested write-skew interleavings (C1, C2),
   the second session waited on `enq: AN - Assertion DDL/DML` and, after the first session committed, failed with
   ORA-08601; no violating state was ever committed.
3. The assertion enqueue was held until the holder's COMMIT or ROLLBACK, even while the holder was idle.
4. After the first session rolled back (C6), the waiting session continued and committed.
5. Sessions working on different lots (C5) did not block each other.
6. Two sessions adding FAIL inspections to the same HOLD lot (C7) did not block each other; both held the same five
   AN locks.
7. Our prediction H4 (the twins C3 and C4 would wait) was refuted (see [C0 to C7 Concurrency Experiment](C0-to-C7-Concurrency-Experiment#10-the-h4-refutation)).

The waits lasted as long as the harness kept session A open, so their length says nothing about the database; the
second session continued within about half a second after the first committed. These times reflect the test
harness's pacing, not database performance. Lock details: [docs/oracle-assertion-locks.md](Oracle-Assertion-Locks).

## Wiki pages

- [Home](Home)
- [Architecture](Architecture)
- [Understanding SQL Assertions](Understanding-SQL-Assertions)
- [Reproduction Guide](Reproduction-Guide)
- [T1 to T8 Smoke Tests](T1-to-T8-Smoke-Tests)
- [C0 to C7 Concurrency Experiment](C0-to-C7-Concurrency-Experiment)
- [Oracle Assertion Locks](Oracle-Assertion-Locks)
- [Defense in Depth](Defense-in-Depth)
- [Cloud FinOps](Cloud-FinOps)
- [Troubleshooting](Troubleshooting)
- [Scientific Limitations](Scientific-Limitations)
- [References](References)

Repository: https://github.com/morad1998/DB_DOESNOT_LIE
