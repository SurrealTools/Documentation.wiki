### IDs in Surreal
- Integer IDs (1, 2, 3)
- Any string for an ID (any text or a UUID)
- Auto-generated IDs (these look like person:dxbebreslfp0er668y7k)

Records IDs appear as strings, but are not stored as strings.However you can also use backticks...
```sql
SELECT * FROM `123`;
OR angle brackets...
SELECT * FROM ⟨123⟩;
SELECT * FROM ⟨123⟩:⟨456⟩;
```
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
### Single and Polymorphic Types
```sql
DEFINE FIELD author ON TABLE book TYPE record (author); -- single type
DEFINE FIELD author ON TABLE book TYPE record (author, person); -- polymorphic types
DEFINE FIELD author ON TABLE book TYPE record (author) ASSERT $value != NONE; -- ensure a value is set
```
### Record Pointers
SurrealDB, the record pointers point directly to a record. There is no table lookup, scans, or index lookups. So the 1:N, N:1, or N:M is pretty efficient. In regular SQL, you do have to have the child id on the parent record, and the parent id on the child record
```sql
DEFINE EVENT author ON TABLE book WHEN true THEN (UPDATE $after.author SET books += $this);
```
### Future
The <future> is useful if you are calculating or comparing to something that changes (time::now() for instance).
```sql
-- Re-computed every time the data is selected...
DEFINE FIELD difference ON metrics VALUE <future> { expected_sales - previous_sales };
-- Calculated only once, when the record is updated...
DEFINE FIELD difference ON metrics TYPE int VALUE $this.expected_sales - $this.previous_sales;
```
```sql
DEFINE FIELD difference ON metrics TYPE any VALUE <future> { expected_sales - previous_sales };
-- or just
DEFINE FIELD difference ON metrics VALUE <future> { expected_sales - previous_sales };
DEFINE FIELD difference ON metrics VALUE <future> { expected_sales - previous_sales };

### Assert/Validation
-- if it has to be a positive number
DEFINE FIELD previous_sales ON metrics TYPE INT ASSERT $value > 0;
-- or if the number should only ever increase
DEFINE FIELD previous_sales ON metrics TYPE INT ASSERT $after >= $before;
```
you also have access to the current record/document with the $this variable. So you could do...
```sql
DEFINE FIELD previous_sales ON metrics TYPE int ASSERT
    IF $this.rank > 10 THEN
         $value > 100
    ELSE
        $value > 10 
    END
;
```

