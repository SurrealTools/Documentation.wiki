### Delete TABLE
```sql
DELETE FROM type::table(tbl_page);
```
### Rename Table
you can't rename a table in SurrealDB. The primary reason is that all record IDs store the table with the ID itself (allowing for the record pointer links, and the graph edge connections). You are able to copy records to another table...
```sql
INSERT INTO recordings_san_francisco (SELECT * FROM temperature WHERE city = 'San Francisco');
```
which will add all of those records, with the new table name. However it's not quite the same, as any pointer (temperature:1341039) within the database will still point at the temperature table...

### Cache CORS request
https://httptoolkit.tech/blog/cache-your-cors/