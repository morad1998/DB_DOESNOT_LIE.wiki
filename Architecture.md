Source in the repository: [`docs/architecture/README.md`](https://github.com/morad1998/DB_DOESNOT_LIE/blob/main/docs/architecture/README.md), [`docs/diagrams/README.md`](https://github.com/morad1998/DB_DOESNOT_LIE/blob/main/docs/diagrams/README.md)

# Architecture

## Lab environment

| Item | Value |
|---|---|
| Database | Oracle Autonomous AI Database for Developers; Oracle AI Database 26ai, Release Update 23.26.4 |
| Region | eu-frankfurt-1 |
| Isolation | default READ COMMITTED |
| Client | SQLcl 26.2.2 on Windows, driven by Windows PowerShell 5.1 |
| Connection | one-way TLS (TCPS) with password authentication to the LOW service; access limited to the client's address |
| Lifetime | created for the experiment and terminated after it (December 2026) |

All observations in this repository come from this one environment.

## Accounts

| Account | Used for | Privileges used |
|---|---|---|
| ADMIN | T1, T2 (environment and grants); the read-only observer O | the administrative account of the database |
| ASRT_PROBE | every table, assertion and DML statement | `CREATE SESSION`, `CREATE TABLE`, `CREATE ASSERTION`; quota 50M on `DATA` |

## Schema: three separate table pairs

| Pair | Assertion | Used by |
|---|---|---|
| `QC_LOTS`, `QC_INSPECTIONS` | `NO_RELEASE_WITH_FAILED_INSP` (NOT DEFERRABLE) | T3 to T7 |
| `QC_LOTS_D`, `QC_INSPECTIONS_D` | `NO_RELEASE_WITH_FAILED_INSP_D` (DEFERRABLE INITIALLY IMMEDIATE) | T8 |
| `QC_LOTS_C`, `QC_INSPECTIONS_C` + index `QC_INSP_C_LOT_IX` | `NO_RELEASE_WITH_FAILED_INSP_C` (NOT DEFERRABLE) | C0 to C7 |

The three assertions have the same predicate, each over its own pair:

```sql
NOT EXISTS (
  SELECT 'released lot with a failed inspection'
  FROM   qc_lots_c l, qc_inspections_c i
  WHERE  i.lot_id = l.lot_id
  AND    l.status = 'RELEASED'
  AND    i.result = 'FAIL')
```

Keeping the pairs apart meant the concurrency run could not disturb the smoke-test results, and the final
verification could prove it (F-3: smoke-test rows unchanged; F-4: all three assertions ENABLED and VALIDATED).

## Concurrency harness

```
                         +-------------------------------+
                         |  P1CC_Orchestrator.ps1        |
                         |  reads the 64-row sequence    |
                         |  and the five case files      |
                         +---+------+------+------+------+
          @file              |      |      |      |       @file
      +----------------------+      |      |      +----------------------+
      |                    stdin    |      |    stdin                    |
      v                             v      v                             v
  +--------+               +--------+  +--------+  +--------+       +--------+
  |   S    |               |   A    |  |   B    |  |   O    |       |   V    |
  | setup, |               |SESSION_|  |SESSION_|  |observer|       | final  |
  | C0     |               |   A    |  |   B    |  |  (RO)  |       | checks |
  +--------+               +--------+  +--------+  +--------+       +--------+
   ASRT_PROBE              ASRT_PROBE   ASRT_PROBE    ADMIN         ASRT_PROBE
```

- Each box is its own SQLcl process with its own database session.
- S and V run whole files (`@file`); A, B and O receive one step at a time on standard input, each followed by a
  completion marker.
- The orchestrator writes no secret to any file or command line; every written file is sanitized and then checked.
- Gates G-1 to G-4 fail closed before the next database action; recovery levels R-1 to R-4 are designed but were
  never needed.

Details: [../../concurrency/README.md](Reproduction-Guide#concurrency-experiment-c0-to-c7). Diagrams of the case flow and the lock meeting
point: [../diagrams/README.md](Architecture#diagrams).

## Operational controls around the database

The database existed only for the experiment. Its cost was watched by scheduled reminders and a scripted cost
check, and it was terminated by a guarded, scripted command: see [../finops/README.md](Cloud-FinOps).

# Diagrams

Mermaid diagrams (GitHub renders them in place). They describe the lab design and the observed C1 run; scope as in
the main README.

## Schema

```mermaid
erDiagram
    QC_LOTS ||--o{ QC_INSPECTIONS : "lot_id (FK)"
    QC_LOTS {
        NUMBER lot_id PK
        VARCHAR2 status "HOLD or RELEASED"
    }
    QC_INSPECTIONS {
        NUMBER insp_id PK
        NUMBER lot_id FK
        VARCHAR2 result "PASS or FAIL"
    }
```

The assertion `NO_RELEASE_WITH_FAILED_INSP` spans both tables: no pair (lot RELEASED, inspection FAIL) may exist. The
`_D` and `_C` pairs have the same structure (the `_D` pair without the CHECK constraints, the `_C` pair with an index
on the foreign key).

## Concurrency run: phases

```mermaid
flowchart LR
    PRE["PRE: session S<br/>G-1 precheck<br/>setup + C0, G-2"] --> RUN["RUN: O, A, B<br/>G-3, G-4<br/>C1 to C7"]
    RUN --> END["END: A, B exit<br/>clean check<br/>object map"]
    END --> POST["POST: session V<br/>F-1 to F-5"]
    PRE -. "gate fails" .-> STOP["STOP before the next database action"]
    RUN -. "case cannot complete" .-> REC["Recovery R-1 to R-4<br/>(designed, never needed)"]
```

## One case: C1 as observed on 2026-12-13

```mermaid
sequenceDiagram
    participant A as Session A
    participant B as Session B
    participant O as Observer O (read-only)
    A->>A: UPDATE qc_lots_c SET status = 'RELEASED' WHERE lot_id = 101
    Note over A: transaction stays open
    B->>B: INSERT inspection 1011 FAIL for lot 101
    Note over B: no marker within 10 s: classified as waiting (enq: AN)
    O->>O: snapshot of V$SESSION and V$LOCK
    Note over O: B requests one AN resource that A holds (same ID2)
    A->>A: COMMIT
    Note over B: B's INSERT returns: ORA-08601
    B->>B: COMMIT (nothing of the rejected INSERT is committed)
    A->>A: CASE_VERIFY: violating pairs = 0
```

## Where the two sessions met (C1, C2, C6)

```mermaid
flowchart TB
    subgraph Holder["Session A (holder, idle)"]
        H["AN resource: ID1 = assertion OBJECT_ID, ID2 = same value<br/>LMODE 4, BLOCK 1"]
    end
    subgraph Waiter["Session B (waiting: enq: AN - Assertion DDL/DML)"]
        W["AN resource: ID1 = assertion OBJECT_ID, ID2 = same value<br/>LMODE 0, REQUEST 3"]
    end
    W -- "waits until A's COMMIT or ROLLBACK" --> H
```

The numbers are as observed; their names (3 = SX, 4 = S) are our reading of the `V$LOCK` reference, see
[../oracle-assertion-locks.md](Oracle-Assertion-Locks).
