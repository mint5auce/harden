# Example hardening report - warehouse stock import

This example uses a small Python command-line importer and disposable SQLite databases.
The audit and the subsequent fixes were separate runs.

## Read-only audit

**Hold the rollout.**
Two overlapping exports left the database showing 17 pens when the event ledger totalled 7.
Both existing tests passed.

Each adjustment has a unique event ID and should affect stock exactly once, regardless of row order or file boundaries.
An invalid quantity should cause the whole file to be rejected.

### 1. Overlapping files can inflate stock

**High priority** - Overlapping exports are part of the warehouse's daily workflow.

The first file adds 10 pens.

```csv
event_id,sku,delta
101,pens,10
```

The second file removes 3 pens and repeats the original adjustment.

```csv
event_id,sku,delta
102,pens,-3
101,pens,10
```

| Second import | Expected stock | Recorded stock |
| --- | ---: | ---: |
| New event first | 7 | 17 |
| Repeated event first | 7 | 7 |
| Retry after the incorrect total | 7 | 17 |

In `stock.py`, `sync()` checked `db.total_changes`, which counts writes across the connection.
Once event 102 was inserted, that count stayed positive even when SQLite skipped the duplicate event 101.
The importer applied the extra 10 pens to stock anyway.

The existing replay test used a fresh connection and a file containing only duplicates, so its change count stayed at zero.
Check the individual insert's `rowcount` before updating stock and test both orders, retries and duplicates within a file.

### 2. An extra comma can silently change a quantity

**Medium priority** - The importer accepted `103,pads,1,000` as a single pad.
The CSV reader put the extra field aside and the importer ignored it.
Reject rows with the wrong field count and check that earlier changes in the same batch roll back.
Retry the corrected file and confirm each adjustment is applied once.

### 3. Large totals can lose precision

**Low priority** - At the signed 64-bit integer limit, adding one caused SQLite to store the result as a floating-point number.
This is unlikely at normal warehouse volumes.
Reject updates outside the supported range and verify rollback at both limits.

## Verification after fixes

The fixes check each insert separately, validate the CSV field count and reject totals outside the integer range.
All seven tests passed, including the original two.

| Check | Before | After |
| --- | --- | --- |
| New event followed by a duplicate | 17 pens | 7 pens |
| Same 10-pen adjustment twice in one file | 20 pens | 10 pens |
| Malformed quantity after a valid row | Partial quantity accepted | Whole batch rejected |
| Total exceeds the integer range | Floating-point total | Whole batch rejected |

For a separate ordering check, I added a third event worth 5 pens and tried all six orders of the three rows against a database that already held event 101.
I then retried each file in reverse order.
The expected total of 12 survived both imports in **2 of 6 cases before the fix and 6 of 6 afterwards**.

### Remaining work

The fix prevents new duplicate adjustments.
It leaves existing incorrect totals untouched, so reconcile those against the event ledger before relying on them.
Concurrent imports and live warehouse data were outside this test.
