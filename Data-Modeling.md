### IDs in Surreal
- Integer IDs (1, 2, 3)
- Any string for an ID (any text or a UUID)
- Auto-generated IDs (these look like person:dxbebreslfp0er668y7k)

The auto-generated IDs are similar to UUIDv6 in that they sort nicely, but are also URL/SQL friendly. So therefore in SurrealDB I can write 
```sql
SELECT * FROM person:dxbebreslfp0er668y7k

``` 
without needing to quote the id using backticks or angular brackets... 
```sql
SELECT * FROM person:⟨30d5bc81-e837-4b6d-83b3-39cd1c8892b7⟩
```
But for flexibility you can create a record with any text for the ID ... 
```sql
SELECT * FROM person:⟨this is my record id⟩
```
**Ascending Integer Ids**

you can't do ascending integer ids in SurrealDB yet. So you could specify a number, but not have that auto-increment. Maybe something like this would work though
```sql
BEGIN;
-- Set the date
LET $date = "2022-10-05";
-- Increase the counter
LET $counter = (UPDATE counter:[$date] SET value += 1);
-- Create the event
CREATE event:[$date, $counter.value];
-- Commit all changes
COMMIT;
```