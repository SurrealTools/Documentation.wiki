

**Imagine that I have the following setup:**
  
```sql
DEFINE FIELD vehicle ON TABLE person TYPE record(car, bike); 
```


Is there a shorthand for creating nested records?**
```sql
CREATE movie SET name = 'Star Wars', director = (CREATE director SET name = 'George Lucas');
```
**Is it possible to select a subset of fields using dot notation (or any notation) from related records.**
  
```sql
SELECT  name, (SELECT id, name FROM $parent.friends) AS friends FROM person;
```
The whole query language is designed to operate around embedded fields, and nested documents...
```sql
-- objects
UPDATE person:tobie SET my.embedded.object.field = "Test";
SELECT my.embedded.object.field AS my_field FROM person:tobie; -- returns "Test"
-- or arrays
UPDATE person:tobie SET my.embedded.tags = [], my.embedded.tags += "Golang", my.embedded.tags += "Rust";
SELECT my.embedded.tags[1] FROM person:tobie; -- returns "Rust";
  ```
Currently the ON DUPLICATE KEY works only for the record id, so if you did...Then that would work.
```sql
insert into test (id, provider, externalId, some) values ('test', 'willhaben', '1', '1') ON DUPLICATE KEY UPDATE some = 'fff';
```
** If I need to create a record with a record link using a query, how would I achieve that?**
  
 ```sql
  CREATE company SET products = "awesome things";
-- 1. select just the id field
-- 2. if you want an array then don't use a LIMIT
-- 3. if you want just a single record, use a LIMIT 1
CREATE user SET username = "abc", companies = (SELECT id FROM company); -- You want 1 record id
CREATE user SET username = "abc", company = (SELECT id FROM company LIMIT 1); -- You want an array of record ids
```
  
```sql
UPDATE person:tobie SET name = "Tobie" RETURN DIFF;
```
```sql
DEFINE FIELD created ON waitlist TYPE datetime VALUE $before OR time::now(); -- If a value already exists, then use that value, otherwise use the current time
```
**How I would be able to do a query between two points?**
  
```sql 
LET $me = (-0.118092, 51.509865);
SELECT * FROM restaurant WHERE geo::distance(location, $me) < 1000; -- location is less than 1km away
```
```sql
DEFINE FIELD created ON waitlist TYPE datetime VALUE $before OR time::now();
DEFINE FIELD updated ON waitlist TYPE datetime VALUE time::now();
```
```sql
LET $from = type::thing($baseTbl, $baseId);
LET $with = type::thing($otherTbl, $otherId);
RELATE $from->relation->$with;
```
**How do you select an item that contains an object in an array that contains a value that equals something.**
  
```sql
SELECT * FROM word
  WHERE
    history.*.name -- this is an array so we need to use an operator which works for arrays of values...
    CONTAINS 'Wordie'; -- where the name field is exactly 'Wordie' case sensitive
  
  OR
  
  SELECT * FROM word
  WERE
    history.*.name -- this is an array so we need to use an operator which works for arrays of values...
    ?~ 'wordie'; -- where any name field fuzzy matches 'wordie'
  
  OR
  SELECT * FROM word
  WERE
    history.*.name -- this is an array so we need to use an operator which works for arrays of values...
    ?= /^(?i)wordie$/; -- where any name field equals a regular expression (case insensitive)
  
  SELECT *, history[WHERE name = 'Wordie'] FROM word; -- This will retrieve all words, but will filter the 'history' to only matching objects...
 ```
  
**Does anyone know how you get fields on the relate edge in a query like this**
  
SELECT ->print->file.* FROM printer:1
```sql
SELECT ->(print AS prints)->(file AS files) FROM printer:1 FETCH prints, files;
```
 "2022-08-13" is already a datetime. No need to cast it to one (albeit it doesn't matter if you do)...
Datetimes are always stored in UTC (never in the local time that they were entered with), but they do need to be formatted according to ISO format with...
    1. Date
    2. Date and time + 'Z'
    3. Date and time + tz_hours
    4. Date and time + nanos + 'Z'
    5. Date and time + nanos + tz_hours

**Is there a "built-in" way to automagically make a separate record for each object in an array?**
  
```sql
LET $my_records = [person:one, person:two, person:three, person:four];
CREATE $my_records; -- will create the records, but will cause an error if any exist
UPDATE $my_records; -- will create the records if they don't exist, and will not cause an error if any exist
```
```sql
SELECT email, todos[0].content, todos[0].tag.name FROM user:1;
```
To hide a field
```sql
SELECT *, NONE AS email FROM user:1;
```
**RocksDB Memory Issue**
  
It could be related to RocksDB compaction or max_open_files. There has also been some talk over on rocksdb that the default options are bad and can lead to OOM https://github.com/facebook/rocksdb/issues/4112
But afaik Surrealdb does currently not currently expose rocksdb options, so idk if there's an easy fix.
It may help to set the environment variable MALLOC_ARENA_MAX=2 according to that thread though.
                                                                   
```sql
LET $myid = (CREATE user SET name = 'Lenny', age = 32);
-- if we use the $myid variable as a value, then SurrealDB presumes that we want the record id, not the whole document content
CREATE user SET name = 'Kyle', age = 30, friend = $myid.id;
```
```sql
CREATE type::thing('person', rand::uuid()) SET name = 'Tobie';
-- person:⟨e67c9462-dd16-48c8-a920-819d1c89f6dd⟩
CREATE person SET name = 'Tobie';
-- person:vjhhl8i7im0r1t5memfv
```
So the default ID is better for URL paths, and easier to write in queries.
  
```sql
DEFINE FIELD age ON TABLE person VALUE <future> { duration::years(time::now() - birthday) };
```
```sql
DEFINE FIELD slug ON TABLE feature TYPE string
  VALUE
    IF $value THEN
      string::slug($value)
    ELSE
      string::slug(title)
    END
;
```
**When making queries like SELECT * FROM table; is there an easy way to remove the table name from the id table:id -> id?**

A new function coming in v1.0.0-beta.8 
```sql
-- This will return 'person'
SElECT * FROM meta::tb(person:tobie);
-- This will return 'tobie'
SElECT * FROM meta::id(person:tobie);
```
**Can a future hold sql queries?**
  
```sql
UPDATE user:test SET recomendedVideos = <future> { (SELECT id FROM video) };
```
if you want to begin Id with a number currently you can use
```sql
SELECT * FROM `98d4057080a33f103b26`;
-- or
SELECT * FROM type::table('98d4057080a33f103b26');
```
**Can we make a relation target another relation.As relations are tables like any other, can you do something like (it's a just an example)?**
  
```sql
LET $writing = (RELATE $user -> wrote -> $post);
LET $approval = (RELATE $user2 -> reviewed -> $writing);
```
Yes, you can! This suggestion would be to make the relation a verb, and the other nodes nouns, but you can do what you want really. So ideally you would always have noun -> verb -> noun.
  
**How could I return the string '2022-10-03' from a date (2022-10-13T00:00:00Z)?**
  
```sql
SELECT *, string::slice(date, 1, 10) AS date FROM schedule
```
**How to negate a boolean value inline? **
  
```sql
UPDATE superhero:batman SET canfly = (canfly == false) ?;
 



