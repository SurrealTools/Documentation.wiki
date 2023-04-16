- When sending multiple queries in the same request, If one query failed then all queries failed.

- I want to stop making so many null and none assertions, so what i propose is that types are non-nullable/none-able by default when types are defined, but that you're able to explicitly choose multiple types (e.g. DEFINE FIELD field ON table TYPE string OR none) instead of asserting (DEFINE FIELD field ON table TYPE string ASSERT $value != NULL). and it's especially worse when you want people to be able to input the string "NULL", since that equals null with the != operator, so you'd have to do this: ASSERT IF ($value == NULL) THEN false ELSE true END to be able to invert the stricter == operator

- Info for table user //Returing ok for non-existing table.

### Params For /SQL endpoint
There is not currently a way to send params to the sql endpoint. Most of the client libraries use the WebSockets. The /sql endpoint is designed more for sending single queries and testing. 

### Missing Features

* Start <recordID> or After <recordID> clause for cursor based pagination.
* For loop.
* Cancel transaction in IF.
* Link statement for automatically updating removing linked records.
```sql
DEFINE LINKS BETWEEN 
  user ON email (REJECT UPDATE, REJECT DELETE) 
  AND 
  emails ON user (REJECT UPDATE, REJECT DELETE)
;
```
* Prostgres like Comment command.
* <SET> data type for records links.
* Sore table record count in table meta data
* EXPORT CLI command must export record fields with default values. UPDATE "table" must not be required.
TWO INFO FOR TABLE statements and Two select statements in same query.

