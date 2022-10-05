### Ingest records
It's quicker to ingest records in a transaction.
```sql
BEGIN;
CREATE person;
CREATE person;
CREATE person;
COMMIT;
```