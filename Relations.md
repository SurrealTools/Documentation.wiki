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
### Q and A
Quick question regarding graph and RELATE statement. Assume CONTENT is properties on the edge. Is the edge bidirectional? Also, can I filter results based on CONTENT in the edge?
https://github.com/orgs/surrealdb/discussions/167#discussioncomment-3732624
```sql
CREATE person:tobie SET name = 'Tobie';
CREATE person:jaime SET name = 'Jaime';
RELATE person:tobie->knows->person:jaime SET settings.created_at = time::now();
-- The edge can be queried bidirectionally, but always has a direction...
SELECT ->knows->person.name FROM person:tobie; -- Following the out connections from person:tobie
SELECT <-knows<-person.name FROM person:jaime; -- Following the in connections from person:jaime
SELECT <->knows<->person.name FROM person:tobie; -- Following either direction from person:tobie
-- You can then select data from the connected edge...
SELECT ->knows.settings.created_at FROM person:tobie;
-- You can then query and filter on the edge fields/data...
SELECT ->(knows WHERE settings.created_at > time::now() - 1w)->person FROM person:tobie;
-- You also don't have to know the type of the edge, or the type of the connected node...
SELECT ->?->? FROM person:tobie;
-- Or filter on an unknown type...
SELECT ->(? WHERE settings.created_at > time::now() - 1w)->? FROM person:tobie;
```
From a query perspective, certain queries are slightly slower than others...
```sql
SELECT ->? FROM person; -- Will select a single edge direction, and all types (one range query over the edges)
SELECT ->knows FROM person; -- Will select a single edge direction, and a single type (one range query over the edges)
SELECT ->(knows, likes) FROM person; -- Will select a single edge direction, and two types (two range queries over the edges)
SELECT <->knows FROM person; -- Will select two edge directions, and a single type (two range queries over the edges)
SELECT <->(knows, likes) FROM person; -- Will select two edge directions, and a two types (four range queries over the edges)
```
```sql
SELECT *, $this->edge->vertex FROM node;

SELECT *, $this->sells->product AS products FROM store;
```

So basically you can improve the query performance by using the correct query that's right for a particular use-case..
```sql
SELECT ->knows->(? AS f1)->knows->(? AS f2)->(knows, likes AS e3 WHERE influencer = true)->(? AS f3) FROM person:tobie;
```