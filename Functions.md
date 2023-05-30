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
### type::point() function
The type::point() function expects 2 arguments (both floats).
If you pass 1 argument, then it returns a NULL value.
If you pass 2 arguments, then it converts each of them into a .
When converting null to a it is 0.0.

### Get table info
```sql
DEFINE FUNCTION fn::getTableInfo($tb: string) {
    LET $result = INFO FOR TABLE type::table($tb);
    RETURN $result;
};
```
