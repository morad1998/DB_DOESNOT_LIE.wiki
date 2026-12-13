Source in the repository: [`README.md`](https://github.com/morad1998/DB_DOESNOT_LIE/blob/main/README.md)

## 7. T1 to T8: smoke tests

Run on 2026-12-12 (HISTORICALLY VERIFIED). The pass criteria were fixed before the run; all eight tests passed.

| Test | Purpose | Expected | Observed |
|---|---|---|---|
| T1 | Release new enough; can the administrator grant the privilege? | Release Update 23.26.1 or later | Oracle AI Database 26ai Enterprise Edition, Release Update 23.26.4; `CREATE ASSERTION` among the administrator's privileges |
| T2 | Grant the lab user's privileges | `Grant succeeded.` | `Grant succeeded.`; the lab user held CREATE ASSERTION, CREATE SESSION, CREATE TABLE |
| T3 | Create the tables and the assertion | `Assertion ... created.`; one `USER_ASSERTIONS` row | ENABLED, NOT DEFERRABLE, IMMEDIATE, VALIDATED |
| T4 | Valid data commits | 4 rows inserted, `Commit complete.` | lot 1 HOLD with inspection 10 FAIL; lot 2 RELEASED with inspection 20 PASS |
| T5a | Release lot 1, which has a FAIL inspection | ORA-08601 naming the assertion | ORA-08601 |
| T5b | Add a FAIL inspection to released lot 2 | ORA-08601 naming the assertion | ORA-08601 |
| T6 | Twin controls in the same transaction: inspection 21 PASS for lot 2; new lot 3 HOLD, then RELEASED | all succeed | all three statements succeeded |
| T7 | ROLLBACK, then read both tables | the T4 rows only | the T4 rows only |
| T8 | Deferrable assertion, `SET CONSTRAINT ... DEFERRED`, release lot 1, COMMIT | UPDATE succeeds; COMMIT fails; lot 1 still HOLD | `1 row updated.`; COMMIT failed with `ORA-02091: transaction rolled back` and ORA-08601; lot 1 HOLD |

T6 is the control for T5: the twin statements use the same keys with an allowed value and succeed, so the T5
rejections came from the assertion, not from a key or a datatype. In T7, the transaction had carried on after the
two rejected statements; the rejected changes were absent from the final data. In T8 the deferred check ran at
COMMIT, and nothing of that transaction was committed. Excerpts: [evidence/smoke-tests/](https://github.com/morad1998/DB_DOESNOT_LIE/tree/main/evidence/smoke-tests).
