Source in the repository: [`README.md`](https://github.com/morad1998/DB_DOESNOT_LIE/blob/main/README.md)

## 8. C0 to C7: the concurrency experiment

Run once on 2026-12-13 (HISTORICALLY VERIFIED), on a third table pair `QC_LOTS_C` / `QC_INSPECTIONS_C` with an
index on the foreign key and the assertion `NO_RELEASE_WITH_FAILED_INSP_C` (same predicate). Eight lots were seeded
as HOLD. C0, a single-session control, came first: inserting a FAIL inspection for lot 101 succeeded, and releasing
lot 101 in the same transaction was then rejected with ORA-08601 naming the concurrency-test assertion.

In each case session A makes its change and keeps its transaction open; session B then makes its change. If B's
statement did not return within a 10-second probe window, B was classified as waiting, and the observer took a
snapshot during the wait. A then ended its transaction, B always attempted a COMMIT, and a read-only check counted
violating pairs.

| Case | Session A | Session B | Predicted | B waited? | Outcome |
|---|---|---|---|---|---|
| C1 | releases lot 101, COMMIT | inserts inspection 1011 FAIL for lot 101 | wait, then error | yes | B: ORA-08601 after A committed |
| C2 | inserts inspection 2011 FAIL for lot 201, COMMIT | releases lot 201 | wait, then error | yes | B: ORA-08601 after A committed |
| C3 | releases lot 301, COMMIT | inserts inspection 3011 PASS for lot 301 | wait, then succeed | **no** | both committed |
| C4 | inserts inspection 4011 PASS for lot 401, COMMIT | releases lot 401 | wait, then succeed | **no** | both committed |
| C5 | releases lot 501, COMMIT | inserts inspection 5021 FAIL for lot 502 | no wait | no | both committed |
| C6 | releases lot 601, ROLLBACK | inserts inspection 6011 FAIL for lot 601 | wait, then succeed | yes | B continued and committed |
| C7 | inserts inspection 7011 FAIL for HOLD lot 701, COMMIT | inserts inspection 7012 FAIL for lot 701 | no wait (from the lock modes) | no | both committed |

The run had exactly three ORA-08601 errors: C0, C1 and C2. The final verification found no violating pair, and the
nine final rows matched the predicted final state row for row. The orchestrator's verdict was ENFORCEMENT HELD, with
all eleven of its validity conditions met; no recovery action was needed. The 64-row step sequence, the gates and
the recovery design are described in [concurrency/README.md](Reproduction-Guide#concurrency-experiment-c0-to-c7).

## 10. The H4 refutation

Before the run, hypothesis H4 said: the enqueue is keyed on the lot, not on the tested value, so the twins C3 and C4
wait, then succeed.

Neither twin waited, and both transactions committed. In both cases the session that inserted the PASS inspection
held no AN lock, while the session that updated the lot held five, so the two sessions never met on a lock. Each
case was run once, and only this INSERT form was observed; other harmless forms (for example, updating a lot to
HOLD) were not tested. H4 stays in the record as written: a refuted prediction is a result.
[docs/oracle-assertion-locks.md](Oracle-Assertion-Locks) separates the observation from our interpretation.
