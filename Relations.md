### Graph Edges
The graph edges (created using RELATE) can have metadata set on them, as they are themselves records. In addition, they can be traversed both ways when querying. So you can follow all edges 'out' or follow all edges 'in' (or both ways too).

Record links on the other hand, only point out...the record that it points to has no idea that it is being linked to.

We do have plans to create record link constraints (so when adding a record pointer link between records, it gets added to the record, and can then update the foreign record), but it doesn't do that yet.

Relations are bi-directional, and allow single, single-to-many, or many-to-many relationships. However they do have more overhead because of this...

- There is a reference added to the start record.
- There is a node record added (the edge).
- There is a reference added to the edge record (pointing to the start record).
- There is a reference added to the edge record (pointing to the end record).
- There is a reference added to the end record.

But it depends on how you want to be able to query the data later.
On another note, we have a new feature on our roadmap.
```sql
DEFINE LINKS BETWEEN user ON TABLE email (REJECT UPDATE, REJECT DELETE) AND emails ON TABLE user (REJECT UPDATE, REJECT DELETE);
/*
WHEN email IS DELETED
    -> UPDATE user REMOVE emails.$this
    -> PREVENT

WHEN user IS DELETED
    -> UPDATE emails.* REMOVE user
    -> DELETE emails.* WHERE user
    -> PREVENT
*/
```
### Filter graph edge

```sql 
SELECT
  ->connected->(sensor WHERE type = "fridge")->emit->(reading AS reading)
FROM
  printer:dtrtbz3427wi8431510l
FETCH
  sensor, reading
```
### UnRelate records
```sql
DELETE interested_in WHERE in.username = 'user_male' AND out = gender:female
```