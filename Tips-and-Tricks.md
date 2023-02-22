### Cache CORS request
https://httptoolkit.tech/blog/cache-your-cors/

### RocksDB Memory Issue
  
It could be related to RocksDB compaction or max_open_files. There has also been some talk over on rocksdb that the default options are bad and can lead to OOM https://github.com/facebook/rocksdb/issues/4112
But afaik Surrealdb does currently not currently expose rocksdb options, so idk if there's an easy fix.
It may help to set the environment variable MALLOC_ARENA_MAX=2 according to that thread though.

https://docs.rs/rocksdb/latest/rocksdb/struct.Options.html#method.set_max_open_files

### SurQL Client
If using the command-line SQL client, then each line (technically each block) is essentially a separate context and variables only persist for that duration.

So this works:
```sql
LET $friend = (CREATE person SET name = 'Jaime'); SELECT * FROM $friend;
```
But this doesn't if entered as separate lines:
```sql
LET $friend = (CREATE person SET name = 'Jaime');
SELECT * FROM $friend;
```
**Note:** if you paste multiple lines in one go they will be sent in a single context.

### IF Statement
```sql
IF user:test.id THEN
  true
ELSE
  false
END;

let $user_id = 124123;
let $form = "WOW";
let $sex= 124123;
let $looking_for = 124123;

IF (SELECT id FROM type::thing('user', $user_id) LIMIT 1) THEN
  (CREATE type::thing('user', $user_id) SET form = $form, sex = $sex, looking_for = $looking_for)
ELSE
  (UPDATE type::thing('user', $user_id) SET form = $form, sex = $sex, looking_for = $looking_for)
END;
```

### LET Statement
LET-Statement is not of type "value". We can't reassign.

### PARALLEL Keyword
https://discord.com/channels/902568124350599239/1027200888311386282 

### Format Date
When a value is defined in SurrealQL (and that value matches a date or time value according to the ISO-88601 format), then the value is stored as a full datetime in the system.

So therefore 2022-05-30 and 2022-05-30T12:30:00+00:00 will already be parsed as a datetime in SurrealDB.
```sql
CREATE date SET timestamp = string::join('-','2022','10','05');
-- Or format it as a string (nightly / 1.0.0-beta.9)
CREATE date SET timestamp = time::format('2022-10-05', '%Y-%m-%d');
```
### Client Lib URL
The url needs to be the url of the instance/endpoint with /rpc at the end. So http://surrealdb.fly.dev/rpc You don't need to use ws://  at the moment as the JavaScript/Deno library converts http to ws automatically.
