### Pagination
You can use select for that. Live queries could hypothetically be paginated, but then they aren't live.
If you want live updates on paginated data, then you can do a live query on the IDs.
```sql
let vals = select * from table WHERE.. START.. LIMIT...
let ids = vals.id
driver.query("LIVE SELECT * from $ids")
```