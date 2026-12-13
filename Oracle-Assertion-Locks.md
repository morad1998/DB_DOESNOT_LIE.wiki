Source in the repository: [`docs/oracle-assertion-locks.md`](https://github.com/morad1998/DB_DOESNOT_LIE/blob/main/docs/oracle-assertion-locks.md)

# Oracle assertion locks: what the observer saw

This page separates three things:

- **Observed**: printed by the database in the lab and shown in
  [../evidence/concurrency/observer_snapshots_excerpt.txt](https://github.com/morad1998/DB_DOESNOT_LIE/blob/main/evidence/concurrency/observer_snapshots_excerpt.txt).
- **Documented**: read in the Oracle documentation (December 2026, not re-checked since; not tested here).
- **Interpretation**: our reading of the observations; Oracle does not document it.

Scope: one Oracle Autonomous AI Database for Developers instance (Oracle AI Database 26ai, Release Update 23.26.4,
region eu-frankfurt-1), December 2026, default READ COMMITTED isolation. Each interleaving was run once; the results
are observations, not statistics. One assertion shape: a two-table NOT EXISTS with an equijoin and literal
predicates.

## How the snapshots were taken

The read-only observer O ran these queries (in `sql/verification/lock_observation.sql`) while A's transaction was
open, and while B's statement was pending if B waited:

```sql
SELECT s.action, s.sid, s.serial#, s.status, s.state, s.event, s.wait_class, s.wait_time_micro,
       s.blocking_session_status, s.blocking_session, s.final_blocking_session, s.row_wait_obj#, s.sql_id
  FROM v$session s
 WHERE s.username = 'ASRT_PROBE'
 ORDER BY s.action, s.sid;

SELECT s.action, l.sid, l.type, t.name AS lock_type_name, t.id1_tag, t.id2_tag, l.id1, l.id2,
       l.lmode, l.request, l.ctime, l.block
  FROM v$lock l
  JOIN v$session s ON s.sid = l.sid
  LEFT JOIN v$lock_type t ON t.type = l.type
 WHERE s.username = 'ASRT_PROBE'
 ORDER BY s.action, l.type, l.id1, l.id2;
```

Sessions A and B were told apart by `ACTION` (`SESSION_A`, `SESSION_B`), set with
`DBMS_APPLICATION_INFO.SET_MODULE`.

## Observed

**The AN lock.** `V$LOCK_TYPE` named type `AN` "Assertion", with ID1 tag `param1` and ID2 tag `param2`. In all seven
snapshots, every AN row had ID1 equal to the `OBJECT_ID` that `USER_ASSERTIONS` gives for
`NO_RELEASE_WITH_FAILED_INSP_C`. A waiting session's event was `enq: AN - Assertion DDL/DML` (wait class
Application).

**The waits (C1, C2, C6).** In each, B requested one AN resource and A held the same resource (same ID2):

| Case | ID2 of the shared resource | A: LMODE / BLOCK | B: LMODE / REQUEST | `BLOCKING_SESSION_STATUS` of B |
|---|---|---|---|---|
| C1 | 595794648 | 4 / 1 | 0 / 3 | UNKNOWN, `BLOCKING_SESSION` empty |
| C2 | 164355081 | 4 / 1 | 0 / 3 | VALID, `BLOCKING_SESSION` = A |
| C6 | 1600956835 | 4 / 1 | 0 / 3 | VALID, `BLOCKING_SESSION` = A |

A was idle (`SQL*Net message from client`) and still held the resource; B returned only after A's COMMIT (C1, C2) or
ROLLBACK (C6) was sent. The assertion enqueue was held until the holder's COMMIT or ROLLBACK, even while the holder
was idle. Apart from the shared resource, each holder's other AN rows showed BLOCK = 2; this was not investigated.

**No waits.**

| Case | What the sessions held |
|---|---|
| C3 (twin of C1) | B, which inserted a PASS inspection, held no AN lock; A, which updated the lot, held five |
| C4 (twin of C2) | A, which inserted a PASS inspection, held no AN lock; B, which updated the lot, held five |
| C5 (different lots) | Five AN locks each; three keys shared, held in mode 4 by both; the other two of each not held by the other |
| C7 (two FAIL inserts, same HOLD lot) | The same five keys in the same modes in both sessions: one (ID2 1409224284) in mode 3, four in mode 4 |

**`BLOCKING_SESSION`.** It was empty in one of the three waits (C1, status UNKNOWN) and pointed at A in the other two.
In all three, `V$LOCK` identified the pair: `REQUEST` on the waiter, `BLOCK` = 1 on the holder, the same ID2. For
assertion waits, read `V$LOCK`, not only `BLOCKING_SESSION`. Why it was empty in C1 is not known.

**The lock matrix.** For the concurrency-test assertion, `USER_ASSERTION_LOCK_MATRIX` printed (excerpt
`setup_and_c0_excerpt.txt`):

```
TABLE_NAME          ADJ_TABLE_NAME      LOCK_SCOPE            LOCK_MODE    JOIN_COLUMNS    LOCK_TEXT
___________________ ___________________ _____________________ ____________ _______________ ______________
QC_INSPECTIONS_C    QC_INSPECTIONS_C    JOIN_COLUMN_VALUES    SX           LOT_ID          T#:1 C#:1:2
QC_INSPECTIONS_C    QC_LOTS_C           JOIN_COLUMN_VALUES    S            INSP_ID         T#:0 C#:1:1
QC_LOTS_C           QC_INSPECTIONS_C    JOIN_COLUMN_VALUES    S            STATUS          T#:1 C#:1:2
QC_LOTS_C           QC_LOTS_C           JOIN_COLUMN_VALUES    SX           LOT_ID          T#:0 C#:1:1
```

The cross-table rows list `INSP_ID` and `STATUS`, which are not join columns of the predicate. Observed only; their
meaning is not explained by the documentation we used.

**Other locks.** TM and TO locks on internal tables `ORA$SA$TE_QC_LOTS_C` and `ORA$SA$TE_QC_INSPECTIONS_C`. Observed
only; their purpose is not documented and was not determined.

## Documented

- **[documentation]** `ALL_ASSERTION_LOCK_MATRIX` (with `USER_` and `DBA_` variants) "displays enqueues acquired to
  manage concurrent DMLs for assertions". With scope `JOIN_COLUMN_VALUES`, "the enqueue(s) are taken against the
  join-column values of the affected rows".
- **Mode numbers.** The numbers above are as observed. Reading 3 as SX (row exclusive), 4 as S (share) and BLOCK = 1
  as "blocking others" follows the Oracle Database Reference entry for `V$LOCK`, which this project did not re-check;
  treat the names as our reading until you have checked that page.

## Interpretation (ours; Oracle does not document it)

- The waits follow the printed lock matrix: S against SX on the same key waits; SX with SX, and S with S, do not.
  This is consistent with C1, C2, C5, C6 and C7.
- In the twins C3 and C4, the session whose row could never be half of a violating pair (a PASS inspection) took no
  AN lock. Our hypothesis is that Oracle skips the assertion enqueue for DML whose row values cannot violate the
  assertion. It was observed for one INSERT form only; other harmless forms, such as updating a lot to HOLD, were not
  tested. It is a hypothesis, not a rule.
- The AN resource is not "per lot" in any documented sense: what was observed is that the competing sessions met on
  one AN resource (the same ID2).

## Timing

The waits lasted as long as the harness kept A open (the probe window, the observer snapshot, then A's end); B
continued within about half a second after A ended. `WAIT_TIME_MICRO` and `CTIME` values in the excerpts reflect the
test harness's pacing, not database performance.
