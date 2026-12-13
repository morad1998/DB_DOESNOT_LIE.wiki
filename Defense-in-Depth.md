Source in the repository: [`docs/defense-in-depth.md`](https://github.com/morad1998/DB_DOESNOT_LIE/blob/main/docs/defense-in-depth.md)

# Defense in depth: `FOR UPDATE WAIT 5` and `CREATE ASSERTION`

Two ways to protect the rule "a lot must never be RELEASED while it has an inspection marked FAIL". They work at
different levels and answer different questions, so they are best used together.

The SQL on this page is **illustrative and NOT EXECUTED** in this project; it shows a design pattern on the lab's
table names. Only the assertion side was tested (T1 to T8, C0 to C7; see the main README for the scope). Nothing in
this repository was deployed to, or changes, any production application.

## The analogy: Queue Ticket and Strict Gatekeeper

- **Queue Ticket** (`SELECT ... FOR UPDATE WAIT 5`). Like taking a numbered ticket at a service counter: you wait
  your turn, up to five seconds, and when you reach the counter your papers are checked again against the current
  situation. It keeps people in an orderly line, but only people who take a ticket are in the line.
- **Strict Gatekeeper** (`CREATE ASSERTION`). Like a guard at the warehouse exit who checks every lot that leaves
  against the rule, whoever brings it. The guard does not organise any queue and does not explain alternatives;
  whatever breaks the rule is refused.

## Queue Ticket: application-level serialization

Every code path that can affect the rule first locks the parent lot row, then re-reads the current state, then
decides:

```sql
-- Release path (illustrative; NOT EXECUTED)
DECLARE
  l_status qc_lots.status%TYPE;
  l_fails  PLS_INTEGER;
BEGIN
  SELECT status INTO l_status FROM qc_lots WHERE lot_id = :lot_id FOR UPDATE WAIT 5;        -- take the ticket
  SELECT COUNT(*) INTO l_fails FROM qc_inspections
   WHERE lot_id = :lot_id AND result = 'FAIL';                                               -- reconcile
  IF l_fails = 0 THEN
    UPDATE qc_lots SET status = 'RELEASED' WHERE lot_id = :lot_id;
  END IF;
END;
/

-- Inspection path (illustrative; NOT EXECUTED)
DECLARE
  l_status qc_lots.status%TYPE;
BEGIN
  SELECT status INTO l_status FROM qc_lots WHERE lot_id = :lot_id FOR UPDATE WAIT 5;        -- same ticket
  IF :result = 'FAIL' AND l_status = 'RELEASED' THEN
    RAISE_APPLICATION_ERROR(-20001, 'lot is released; record the failure through the recall process');
  END IF;
  INSERT INTO qc_inspections (insp_id, lot_id, result) VALUES (:insp_id, :lot_id, :result);
END;
/
```

What it gives:

- **Serialization.** Both paths lock the same parent row, so a release and a FAIL inspection for the same lot cannot
  interleave; the second waits for the first transaction to end.
- **Active state reconciliation.** After the lock is obtained, the code re-reads the state it depends on, so it
  decides on committed, current data rather than on what it read earlier.
- **A bounded wait.** `WAIT 5` turns an indefinite wait into an error after five seconds, which the application can
  turn into a clear message or a retry. Check the exact error your release raises before you handle it.

Its limit: it protects only the paths that follow the protocol. An ad hoc `UPDATE`, a batch job or a second
application that does not lock the lot row first can still create the violating state.

## Strict Gatekeeper: mandatory invariant enforcement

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

What the lab showed (one environment, each interleaving run once, one assertion shape):

- every violating statement in the smoke tests was rejected with ORA-08601, on both sides of the relationship;
- in both tested write-skew interleavings, the second session waited on `enq: AN - Assertion DDL/DML` and was
  rejected after the first committed; no violating state was committed;
- work on different lots (C5), two FAIL inspections for the same HOLD lot (C7), and a PASS inspection together with
  a release of the same lot (C3, C4; only this INSERT form was observed) did not wait.

Its limits: it refuses, it does not coordinate. The application still has to handle ORA-08601 (and ORA-02091 at
COMMIT for a deferred assertion) and tell the user what happened. Its locking behaviour was observed for one shape,
at READ COMMITTED, and is not documented in detail (see [oracle-assertion-locks.md](Oracle-Assertion-Locks)).

## Side by side

| Question | Queue Ticket (`FOR UPDATE WAIT 5`) | Strict Gatekeeper (`CREATE ASSERTION`) |
|---|---|---|
| Where is the rule? | In every code path that changes lots or inspections | Once, in the database |
| Who is protected? | Paths that follow the protocol | Statements on the tables are checked by the database itself, not by the calling code (the lab tested statements from SQLcl sessions only) |
| What happens on conflict? | The second transaction waits up to 5 s, then re-checks or gets an error | The violating statement is rejected (ORA-08601); in the tested write-skew cases the second session waited first |
| User experience | The application controls the message and the retry | The application must translate the database error |
| Evidence in this project | None (not executed) | T1 to T8, C0 to C7 |

## Use them together

- Use the **Queue Ticket** for the workflow: orderly waiting, current-state checks, clear messages, retries.
- Use the **Strict Gatekeeper** as the backstop that does not depend on every code path being written correctly.
- Treat an ORA-08601 in production logs as a signal that some path bypassed the workflow, not as normal control
  flow.

Introducing an assertion into an existing application is a change of its own: test it on the release you run, with
your data, your isolation level and your code paths. This project tested none of that.
