Source in the repository: [`docs/limitations.md`](https://github.com/morad1998/DB_DOESNOT_LIE/blob/main/docs/limitations.md)

# Scientific limitations

What the results in this repository do not show. All observations: one Oracle Autonomous AI Database for Developers
instance (Oracle AI Database 26ai, Release Update 23.26.4, region eu-frankfurt-1), December 2026, default READ
COMMITTED isolation.

## Scope of the experiment

- **Repetition.** Each interleaving was run once; the results are observations, not statistics.
- **Environment.** One instance, one Release Update, one tier, one region. Other Release Updates, editions, tiers or
  regions were not tested.
- **Isolation.** READ COMMITTED only. According to the Oracle documentation for CREATE ASSERTION, assertions are not
  validated under SERIALIZABLE isolation; this was not tested.
- **Shape.** One two-table NOT EXISTS with an equijoin and literal predicates. No deeper nesting, more tables, other
  predicates or larger data.
- **Sessions.** Two competing sessions. Three or more were not tested.
- **Deferred checking.** Tested in one session only (T8). The concurrency experiment used a NOT DEFERRABLE assertion.
- **Statement forms.** Single-row `INSERT` and `UPDATE` statements with literals. No `DELETE`, `MERGE`, multi-row or
  bulk DML; no PL/SQL.
- **Existing data.** Every assertion was created on empty tables. Creating an assertion over data that already
  violates it was not tested.
- **Performance.** None measured. Waits and client-side times reflect the test harness's pacing, not database
  performance.

## Documentation statements (not tested here)

Read on the Oracle documentation pages in the main README in December 2026, not re-checked since. Check the current
pages before relying on them:

- assertions are not validated under SERIALIZABLE isolation (CREATE ASSERTION);
- ANSI joins, outer joins, aggregates, set operators and `WITH` are not allowed in an assertion, and nesting is
  limited to three levels (CREATE ASSERTION);
- the descriptions of `ALL_ASSERTION_LOCK_MATRIX` and of the `JOIN_COLUMN_VALUES` scope;
- the behaviour of `ALTER SYSTEM KILL SESSION` and `ALTER SYSTEM CANCEL SQL`, and the `MAX_IDLE_BLOCKER_TIME` limit on
  Autonomous AI Database;
- the names of the `V$LOCK` lock modes (3, 4) and of `BLOCK` values.

## Open observations

Observed only; their purpose or meaning is not documented and was not determined. With the lab database terminated,
they cannot be followed up there:

- the internal objects `ORA$SA$VC_<assertion>` (with a system CHECK constraint) and `ORA$SA$TE_<table>` (TM and TO
  locks during DML);
- the `JOIN_COLUMNS` values `INSP_ID` and `STATUS` in the two cross-table rows of the lock matrix;
- why `V$SESSION.BLOCKING_SESSION` was empty in C1 but set in C2 and C6;
- `BLOCK` = 2 on the holders' other AN rows;
- whether Oracle skips the assertion enqueue for every kind of DML that cannot violate the assertion (observed for
  one INSERT form only; a hypothesis, not a rule).

## Tooling

- **Not re-executed against a database:** `sql/schema/00_create_lab_user.sql` in its published form, and the
  orchestrator's credential reader and Live start conditions as rewritten for this repository. They are checked
  offline only.
- **Recovery** (R-1 to R-4, including `KILL SESSION`) never ran against a database; it is tested offline only.
- **Platform.** The orchestrator needs Windows and Windows PowerShell 5.1, and was used with SQLcl 26.2.2 only.

## Evidence

- Only excerpts are published. The lab's complete spools and run records are not, and readers cannot check hashes of
  files that are not published.
