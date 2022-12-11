### time::floor 
**Why does time::floor round down to the previous thursday?**

Because the 1970-1-1 is a thursday. This is just how it is implemented. As UnixTime is used. To round to sunday you can do
```sql
time::floor(date - 3d, 1w) + 3d
```
### meta::id
```sql
SELECT * FROM meta::id(person:tobie);
SELECT meta::id(id) FROM person:tobie;
```