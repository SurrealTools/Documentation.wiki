### Warning
Use CREATE person CONTENT syntax. Set syntax has issues($input variable is not available to array fields for SET clauses).

Subquery within the array::len function must be enclosed in ()

If you update a field of type string with a non string will remove the field. The solution is to use == this will convert none string to string.
```sql
update user:42234jh234 set name==zafar

### Escaped Characters
SurrealDb only support \b, \f, \n, \r, \t characters within strings, and allow any other unicode character using the format \u123456 (except for a surrogate code points, U+D800 to U+DFFF which are reserved for use by UTF-18). Any other control character must be escaped. This is so that strings can be output to JSON correctly without issue,
What do I do if I wanna a sentence like "Don't you dare" he said. in one of my props?
```sql
CREATE paragraph SET sentences = ["\"Don't you dare\" he said."]
OR
CREATE paragraph SET sentences = ['Don\'t you dare" he said.']
```
### Multiple Statements
```sql
LET $first = 'Tobie';
LET $last = 'Morgan Hitchcock';
LET $birthday = '2022-06-22';

CREATE person SET data = {

    LET $person = SELECT * FROM person WHERE [first, last, birthday] = [$first, $last, $birthday];

    RETURN IF $person[0].id THEN
        $person[0]
    ELSE
        CREATE person SET first = $first, last = $last, birthday = $birthday;
    END;

};
```

### Create UUID
```sql
-- This will be a UUIDv7 (sequential)
CREATE person:uuid();
-- This will be a sequential ULID
CREATE person:ulid();
-- This will be a random id (the default)
CREATE person:rand();
```
```sql
CREATE type::thing('person', rand::uuid()) SET name = 'Tobie';
-- person:⟨e67c9462-dd16-48c8-a920-819d1c89f6dd⟩
```
```sql
LET $myid = (CREATE user SET name = 'Lenny', age = 32);
-- if we use the $myid variable as a value, then SurrealDB presumes that we want the record id, not the whole document content
CREATE user SET name = 'Kyle', age = 30, friend = $myid.id;
```
### Create a Record with function
```sql
CREATE user CONTENT fuction($after) {
   let {id, ...obj = arguments[0];
   obj.record_id = id;
   obj.created = new Date();
   return obj;
}
```   
### Create a record with a record link
- select just the id field
- if you want an array then don't use a LIMIT
- if you want just a single record, use a LIMIT 1
```sql
CREATE company SET products = "awesome things";
CREATE user SET username = "abc", companies = (SELECT id FROM company); -- You want 1 record id
CREATE user SET username = "abc", company = (SELECT id FROM company LIMIT 1); -- You want an array of record ids
```
### Return Diff
```sql
UPDATE person:tobie SET name = "Tobie" RETURN DIFF;
```
### Remove a specific object from an array
```sql
-- First Method is the Fastest
UPDATE todo SET items = items[WHERE uuid != 1680543626709959];

UPDATE todo SET items -= (SELECT * FROM $parent.items WHERE uuid = 1680543626709959);
UPDATE todo SET items = array::remove(items, $index)
```
### Update Array Fields
If the field you are updating is already an array, then you can just += "item" to go into the array.If the field doesn't exist, and you want to create an array, then += ["item"] can be used.

What is currently not possible, is the ability to delete a array value at an index. There is no concept of REMOVE in SurrealDB. We don't plan on adding the REMOVE keyword in, as SurrealDB works differently to OrientDB and ArcadeDB in how it processes records. However alternative ways of removing an item from an array by positional index is something we want to add.

The easier initial way of implementing this would be to add an array::remove function.
```sql
UPDATE person:test SET tags = array::remove(tags, 2);
```
```sql
-- Using an array index (because you know the exact index of the object)
UPDATE person:jason SET subs[2].rate_limit_15 = 300;
-- Using an array filter expression (because you might not know the exact index of the object)
UPDATE person:jason SET subs[WHERE name = 'instagram'].rate_limit_15 = 300;

```
### Array Operator
1. The behaviour of += is going to change so that it operates like a regular push, adding the value to the array.
2. The behaviour of -= is going to stay the same, so that it only removes the first matching element.
3. A new operator +?= is going to be added, which will only add an item to the array if it does not already exist. array::add() for adding an item to an array, only if it does not already exist.
4. Arrays will no longer behave like sets. In the future, we will add a new type <set> for arrays with unique items only.

The reason we need to support the unique add functionality is to support the adding of Record IDs to an array in schemaless mode, and ensuring that the values are unique. When running in schema mode, we can use <set> types in the future, but we still need to keep this functionality.

```sql
UPDATE person:test SET tags[1] = "something new";
SELECT tags[1] FROM person:test;
UPDATE person:tobie SET skills[0] = skills:java;
--or
UPDATE person:tobie SET skills = [skills:java, skills:go, skills:js];
-- Update muliple records
UPDATE person:tobie SET skills[WHERE $this = "Java"] = skills:java;
or
UPDATE a:1 SET items -= (SELECT id FROM $parent.items WHERE foo == "bar1");
or
UPDATE a:1 SET items -= items[WHERE foo == "bar1"];
```
### ON DUPLICATE
Currently the ON DUPLICATE KEY works only for the record id, so if you did...Then that would work.
```sql
insert into test (id, provider, externalId, some) values ('test', 'willhaben', '1', '1') ON DUPLICATE KEY UPDATE some = 'fff';
```
### Content, Merge and Patch
- CONTENT / REPLACE sets all of the record fields to the fields in the object
- MERGE overwrites the record fields which are in the specified object
- PATCH accepts an array of JSON Patch transformations to modify the record...
PATCH accepts an array of https://jsonpatch.com/ commands, although we have slight differences.
1. You can send an Add operation
2. You can send a Remove operation
3. You can send a Replace operation
4. You can send a Change operation
You can see a set of patches if you run...
```sql
UPDATE $thing SET something = false, scores = [80, 90, 100] RETURN DIFF;
```

```sql
CREATE event:launch SET name = "SurrealDB launch event";
UPDATE event:launch SET name = "SurrealDB launch event was great" RETURN DIFF;
UPDATE role:techlead PATCH [
  {
    "op": "add",
    "path": "/scores/6",
    "value": 9
  },
  {
    "op": "change",
    "path": "/name",
    "value": "@@ -15,8 +15,18 @@\n ch event\n+ was great\n"
  }
];
```
If you're building a front end app, and you only want to update some fields (without having to specify the whole record content), then you would pass an object and use MERGE...
```sql
CREATE person:tobie SET name = 'Tobie', settings.marketing = true, email = 'someemail@surrealdb.com';
UPDATE person:tobie CONTENT { email: 'somethingelse@surrealdb.com' }; -- THe whole record content will be updated, and only the email field will remain
UPDATE person:tobie MERGE { email: 'somethingelse@surrealdb.com' }; -- Only the email field will change
UPDATE person:tobie PATCH [{ op: "replace", path: "/email", value: "test@surrealdb.com" }];
Specify a record link type in a DEFINE FIELD statement
---  With path you can add elements to arrays, update elements in the middle of an array, change bits of text using Diff-match-path, and so on.... https://jsonpatch.com/ We support the add, remove, replace, and change operations (change is for diff-match-patching text)...
```

LIVE and UPDATE has a way to get diffs for updated records. $before and $after values and $diff.

### Create records for testing
To speed up inserts for testing you can use: 
```sql
CREATE |person:1000| CONTENT {
    name: rand::string(10),
    age: rand::int(1, 100),
};
```
Which will generate records with random UUIDs. Alternatively if you want incrementing IDs for testing then you can use: 
```sql
CREATE |person:1..1000| CONTENT {
    name: rand::string(10),
    age: rand::int(1, 100),
};
```
Which will generate records with integer IDs that go from 1 to 1000.

The /key/:table creates a new record in that table with a random id...
The /key/:table/:id creates a new record with a specific id in that table..

### Create nested records
```sql
CREATE movie SET name = 'Star Wars', director = (CREATE director SET name = 'George Lucas');
```
### UPDATE with ORDER BY and LIMIT
```sql
UPDATE
    (SELECT
        VALUE id
        FROM queue
        WHERE scheduled_at < time::now() AND locked_at = null
        ORDER BY priority, created_at
        LIMIT 1
    )
    SET locked_at = time::now()
;
```
### Delete Records
```sql
-- Deleting a Record directly
DELETE user:test;
DELETE FROM user:test;
-- Using a WHERE clause for a single Record ID (not very optimal)
DELETE user WHERE id = user:test;
DELETE FROM user WHERE id = user:test;
-- Using a WHERE clause for a single Record ID stored in a string (not very optimal)
DELETE user WHERE id = 'user:test';
DELETE FROM user WHERE id = 'user:test';
-- Delete all records.
    DELETE FROM $thing
    or
    DELETE $thing
    DELETE FROM $thing RETURN $before.name
```
### Delete multiple records
```sql
delete person where [person:archi, person:aman] ?~ id
```

Records are not deleted when the field is removed. use 
```sql
REMOVE <field> on <table>
UPDATE <tabele> OR UPDATE <table> SET <field> = none
```
- If a field with constraints is added later on then the constaint is not enforced on existing records.
- Schemaless and schemafull has not effect. If a field is defined then constaint is enforced or new records.
- If table is Schemafull then any extra undefined field will not be added to new record.

### Cascading Deletes
Currently SurrealDb doesn't do cascading deletes. You can use EVENTs to do the same thing though...
```sql
DEFINE EVENT delete_user ON TABLE user WHEN $event = "DELETE" THEN (DELETE FROM $before.addresses);
```
In events there are...
1. $before which is a reference to the document/record before any updates were made.
2. $after which is a reference to the document/record after any updates were made.
3. $event which is the event type (CREATE, UPDATE, DELETE).
4. $value which is an alias of $after.

### Create time-series records
```sql
-- Create a record with a complex ID using an array
CREATE temperature:['London', '2022-08-29T08:03:39'] SET
    location = 'London',
    date = '2022-08-29T08:03:39',
    temperature = 23.7
;
-- Create a record with a complex ID using an object
CREATE temperature:{ location: 'London', date: '2022-08-29T08:03:39' } SET
    location = 'London',
    date = '2022-08-29T08:03:39',
    temperature = 23.7
;
-- Select a specific record using a complex ID
SELECT * FROM temperature:['London', '2022-08-29T08:03:39'];

Then you can also use record ranges to query specific ranges of records...
-- Select all person records with IDs between the given range
SELECT * FROM person:1..1000;
-- Select all temperature records with IDs between the given range
SELECT * FROM temperature:['London', '2022-08-29T08:03:39']..['London', '2022-08-29T08:09:31'];
```
### Remove a Field
- NULL adds the field but sets it to null
- NONE  removes the field completely 

set field to NONE.
```sql
UPDATE <table> set <field> = NONE;
UPDATE user SET user.something = NONE;

In SCHEMAFULL MODE we can also use... 

REMOVE FIELD <field> on <Table>
REMOVE FIELD name.something ON user; -- Wrap field with backticks If it doesn't work
UPDATE <table>
```
OR use UPdat Path
```sql
update account patch [{op: "remove", path:"/role"}]
```
### Separate record for each array object
```sql
LET $my_records = [person:one, person:two, person:three, person:four];
CREATE $my_records; -- will create the records, but will cause an error if any exist
UPDATE $my_records; -- will create the records if they don't exist, and will not cause an error if any exist
```
### Future with sql queries
```sql
UPDATE user:test SET recomendedVideos = <future> { (SELECT id FROM video) };
```
### Negate boolean value
```sql
UPDATE superhero:batman SET canfly = (canfly == false) ?;
```

### Create If Record NOT Exists
```sql
LET $person = (SELECT * FROM person:doesntexist LIMIT 1);

IF $person == NONE THEN
  (CREATE person)
END;
```
### Batch CREATE from json array
```sql
INSERT INTO todos ( SELECT * FROM http::get('https://jsonplaceholder.typicode.com/todos') );
```
### Auto-incrementing grouped integers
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
### Create nested records
```sql
CREATE A CONTENT { some_b: [(CREATE B {...})] };
```
### Update & Return field from Relation
```sql
UPDATE product:1 SET sold=true RETURN id,name,->by->user.username as username;
```