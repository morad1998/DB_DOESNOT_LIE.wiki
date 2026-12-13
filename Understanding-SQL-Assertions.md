Source in the repository: [`docs/understanding-sql-assertions.md`](https://github.com/morad1998/DB_DOESNOT_LIE/blob/main/docs/understanding-sql-assertions.md)

# Understanding SQL Assertions

What the lab showed about `CREATE ASSERTION`, and what it only read in the documentation. Observations: one Oracle
Autonomous AI Database for Developers instance (Oracle AI Database 26ai, Release Update 23.26.4, region
eu-frankfurt-1), December 2026, default READ COMMITTED isolation. Documentation statements are marked
**[documentation]**: they were read on the pages listed in the main README (December 2026, not re-checked since) and
were not tested here.

## The statement

```sql
CREATE ASSERTION no_release_with_failed_insp CHECK (
  NOT EXISTS (
    SELECT 'released lot with a failed inspection'
    FROM   qc_lots l, qc_inspections i
    WHERE  i.lot_id = l.lot_id
    AND    l.status = 'RELEASED'
    AND    i.result = 'FAIL'))
/
```

- The privilege is `CREATE ASSERTION` (granted in T2). The administrator also held `CREATE ANY ASSERTION`,
  `ALTER ANY ASSERTION` and `DROP ANY ASSERTION` (T1).
- `USER_ASSERTIONS.DEFINITION_SQL` printed the stored definition with the defaults spelled out: `ENABLE`,
  `NOT DEFERRABLE`, `INITIALLY IMMEDIATE`, `VALIDATE` (excerpt `evidence/smoke-tests/t3_create_assertion_excerpt.txt`).
- The predicate is one `NOT EXISTS` over a comma join with literal filters. **[documentation]** ANSI joins, outer
  joins, aggregates, set operators and `WITH` are not allowed in an assertion, and nesting is limited to three
  levels. The lab stayed inside these restrictions and did not test them.

## Enforcement

| Situation | Observed |
|---|---|
| Immediate assertion, violating statement (T5a parent side, T5b child side, C0) | The statement fails with `ORA-08601: Assertion (<owner>.<name>) violated.`; no primary key, foreign key or CHECK constraint is named |
| Same keys, allowed value (T6 twins) | Succeeds: the rejection comes from the assertion, not from a key or a datatype |
| The transaction after a rejected statement (T7) | It carried on; the rejected changes were absent from the final data |
| Deferrable assertion, `SET CONSTRAINT ... DEFERRED`, violating UPDATE, COMMIT (T8) | The UPDATE succeeds; the COMMIT fails with `ORA-02091: transaction rolled back`, then ORA-08601; nothing of the transaction is committed |

**[documentation]** The Concepts guide describes the mechanism behind T7: "If the constraint or assertion is
violated, then the statement rolls back."

## Dictionary

| View | What the lab saw |
|---|---|
| `USER_ASSERTIONS` | One row per assertion: `ASSERTION_NAME`, `OBJECT_ID`, `STATUS`, `DEFERRABLE`, `DEFERRED`, `VALIDATED`, `INVALID`, `DEFINITION_SQL`. All three lab assertions read ENABLED and VALIDATED at the end |
| `USER_CONSTRAINTS` | Does not list the assertion itself |
| `USER_ASSERTION_DEPENDENCIES` | For `NO_RELEASE_WITH_FAILED_INSP_C`: both tables, `VALIDATION_TYPE` `FAST`, `VALIDATION_EVENT` `ROWS INSERTED OR UPDATED` |
| `USER_ASSERTION_LOCK_MATRIX` | Four rows for the two-table assertion, all with scope `JOIN_COLUMN_VALUES`, modes `S` and `SX` (see [oracle-assertion-locks.md](Oracle-Assertion-Locks)) |

Each assertion also produced an internal table `ORA$SA$VC_<assertion>` carrying a system CHECK constraint, listed in
`USER_CONSTRAINTS`; during DML the observer saw TM and TO locks on internal tables `ORA$SA$TE_<table>`. Observed only;
their purpose or meaning is not documented and was not determined.

## What this page does not claim

- **Isolation levels.** **[documentation]** The CREATE ASSERTION documentation states that assertions are not
  validated under SERIALIZABLE isolation. The lab ran at READ COMMITTED only.
- **Existing data.** Every lab assertion was created on empty tables. What happens when an assertion is created over
  data that already violates it was not tested.
- **Other shapes.** One two-table NOT EXISTS with an equijoin and literal predicates was tested; nothing here
  generalises to other predicates.
- **Performance.** No overhead was measured.
