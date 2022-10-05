 

I have a sample data of beverage->soldin->coffeeshop attaching a price to the soldin relationsip. I'm trying to get query.
```sql
SELECT name, ->(soldin AS soldin)->(coffeeshop AS shop) from beverage:latte;
```
How would I check if a field exists?
```sql
SELECT * FROM person WHERE email !== NONE;
```
    
**if I have two records executed with CREATE person:john set name="john" and CREATE person:peter set name="peter" then I called this, RELATE person:john->knows-person:peter, what is my query so that I can get all the persons who john knows**
  
```sql
SELECT name, ->knows FROM person:john;
```
**How can I get all the id and names of the people john knows without calling select from each of them because that SELECT statement you showed will give only the document ids(knows:record_id) of the person john knows.**
```sql
SELECT ->knows->person.* FROM person:john;
or
SELECT ->knows->(person AS connections) FROM person:john FETCH connections;

Field Permissions
```sql 
DEFINE FIELD password ON user TYPE string PERMISSIONS NONE;
```
**Typed Links**
  
```sql
DEFINE FIELD friends ON TABLE user TYPE array;
DEFINE FIELD friends.* ON TABLE user TYPE record (user);
-- you can also do polymorphic types
DEFINE FIELD friends ON TABLE user TYPE array;
DEFINE FIELD friends.* ON TABLE user TYPE record (user, person, admin);
```
**Style uide**
  
1. Use singular nouns for main tables... person NOT people, user NOT users...
    - This is because of record links... people:tobie does not make as much sense as person:tobie
2. Use snake_case for edge tables (if you want)...
    - RELATE person:tobie->purchased->product:macbook
    - RELATE person:tobie->bought_product->product:macbook 

Is it possible to set permissions for objects stored in an array? 
This isn't possible (yet) because the array item doesn't know which item it is. You can do it with specific array ids, but obviously it doesn't have the same simplicity
```sql
DEFINE TABLE lobby
  PERMISSIONS
    FOR select FULL
    FOR create, update, delete NONE;
DEFINE FIELD game ON lobby TYPE object;
DEFINE FIELD game.roles ON lobby TYPE array;
DEFINE FIELD game.roles[0] ON lobby TYPE object;
DEFINE FIELD game.roles[0].player ON lobby TYPE string;
DEFINE FIELD game.roles[0].role ON lobby TYPE string
  PERMISSIONS
    FOR select WHERE game.roles[0].player = $auth.id
    FOR update, create, delete NONE;
DEFINE FIELD game.roles[1] ON lobby TYPE object;
DEFINE FIELD game.roles[1].player ON lobby TYPE string;
DEFINE FIELD game.roles[1].role ON lobby TYPE string
  PERMISSIONS
    FOR select WHERE game.roles[1].player = $auth.id
    FOR update, create, delete NONE;
```
For permissions, can I access scope as a variable? 
$scope is a specific parameter.
```sql
DEFINE TABLE lobby PERMISSIONS FOR SELECT WHERE $scope = "admin";
```
The $auth parameter refers to the currently selected record in the SIGNUP / SIGNIN clause in the SCOPE. So effectively the logged in user or something like that.
```sql
SELECT * FROM $auth.account; -- This would select the accunt field from the logged in user
```
**Is there way to select an element from array by index?**
You can't do array indexing (yet) on an array itself, but you can on fields, and params...
```sql
LET $value = [1,2,3];
SELECT * FROM $value[1];
```
**Is there a way to do bi-directional relations? Use case would be friends in a social network– you want both ends of the friendship dropped if it's removed from one side.**
  
```sql
-- Everything is directed in SurrealDB, so an arrow points out to another table, or points in.
RELATE product:macbook<-purchased<-person:tobie SET when = time::now();
-- Or...
RELATE person:tobie->purchased-product:macbook SET when = time::now();
-- Then you can use the arrows to traverse those edges...
SELECT ->purchased->product FROM person:tobie;
-- Or
SELECT <-purchased<-person FROM product:macbook;
-- Although you have to always define a direction when inserting an edge, you can use undirected edges when querying
SELECT <->purchased<->product FROM person:tobie;
-- This is useful if you don't necessarily know the direction of an edge
Note: if we have a vertex - edge - vertex then if either vertex is dropped, then the edge will also be dropped.    

```
**Update Array Field**
  
```sql
UPDATE person:tobie SET skills[0] = skills:java;
--or
UPDATE person:tobie SET skills = [skills:java, skills:go, skills:js];
-- Update muliple records
UPDATE person:tobie SET skills[WHERE $this = "Java"] = skills:java;
```
**what's the recommended way to design facebook/reddit style comments in surreal?**
  
There is definitely flexibility in SurrealDB with regards to how you store your data as a developer. It really depends on how you want to be accessing that data.
1. Do you want to duplicate up data (store text tags on records for example) or do you want to link to a 'tag' record in another table...
2. How many records do you want to pull down to the user interface at once. And how big will your record be? If you have hundreds of comments, it's better to link these out with graph connections (or at the very least record pointers), so that they don't make the primary record absolutely huge.

you could do embedded comments..
```sql
CREATE post:surrealdb SET name = 'My new post about SurrealDB', comments = [];
UPDATE post:surrealDB SET comments += { created_at: time::now(), text: 'Wow this is cool' };
```
or record pointers to comments in another table...
```sql
CREATE post:surrealdb SET name = 'My new post about SurrealDB', comments = [];
LET $comment = (CREATE comment SET created_at = time::now(), text = 'Wow this is cool');
UPDATE post:surrealDB SET comments += $comment;
```
or graph connections to comments in another table...
```sql
CREATE post:surrealdb SET name = 'My new post about SurrealDB', comments = [];
LET $comment = (CREATE comment SET text = 'Wow this is cool');
RELATE $comment->commented_on->post:surrealdb SET time = time::now();
SELECT ->commented_on->comment.text AS all_comments FROM post:surrealdb;
```
**Connections**
  
There are two types of 'connections' in SurrealDB...
1. Record pointers. These are one direction only...
```sql
CREATE person:tobie SET name = 'Tobie';
CREATE person:jaime SET name = 'Jaime';
CREATE company:surrealdb SET name = 'SurrealDB', founders = [person:tobie, person:jaime];
SELECT founders.*.name FROM company:surrealdb;
```
2. Graph edge connections. These can be queried in both directions...
```sql
CREATE person:tobie SET name = 'Tobie';
CREATE person:jaime SET name = 'Jaime';
CREATE company:surrealdb SET name = 'SurrealDB';
RELATE person:tobie->works_at->company:surrealdb;
RELATE person:jaime->works_at->company:surrealdb;
SELECT <-works_at<-person.name AS people FROM company:surrealdb;
SELECT ->works_at->company.name FROM person;
```
**How do you get the attribute price from a RELATE?**
  
The price is set on the bought record...
```sql
SELECT *, ->(bought AS bought)->item.* AS items FROM user:1 FETCH bought;
 ```
**Is there any sort of way to specifically seperate data from query like mysql does
UPDATE users WHERE id = :id SET name = :name, ['id' => id, 'name' => name]**
  
Yes, You can use params...
```sql
UPDATE type::thing('user', $id) SET name = $name, something.else = $other;
```
You can then submit data to the query in the client libraries... 
```sql
let people = await surreal.query("SELECT * FROM article WHERE status INSIDE $status", {
  status: ["live", "draft"],
});
```
```sql
-- Create a way for admin users to signin (you can also use external auth for this)...
DEFINE SCOPE admin SESSION 1h
  SIGNIN ( SELECT * FROM admin WHERE email = $email AND crypto::argon2::compare(pass, $pass) );
-- You can only update the role of a user if you are logged in as an admin user to the 'admin' scope.
DEFINE FIELD role ON TABLE user
  PERMISSIONS
    FOR select FULL,
    FOR create, update, delete WHERE $scope = 'admin';
```
So then if a user did try to update their role (and they aren't logged in as an admin user), then the field change will be ignored. So it doesn't matter what they 'inject' or how they change the query - they can be blocked from doing this they shouldn't be able to do.
  
**Imagine that I have the following setup:**
  
```sql
DEFINE FIELD vehicle ON TABLE person TYPE record(car, bike); 
```
**How can I see how many cars does the person have without adding a vehicleType to Car and Bike tables? is somethin like this possible? select vehicle from person where (type vehicle == car) ??**
  
we could improve this so you can detect the record type, but in the meantime ...
  ```sql
DEFINE FIELD vehicles ON TABLE person TYPE array;
DEFINE FIELD vehicles.* ON TABLE person record (car, bike);
DEFINE FIELD type ON TABLE car VALUE 'car';
DEFINE FIELD type ON TABLE bike VALUE 'bike';
SELECT vehicles[WHERE type = 'car'] FROM person;
```
If you want to pull out a record itself, make sure you are doing...
```sql
SELECT * FROM person:1;
-- and not
SELECT * FROM person WHERE id = person:1;

as that will not scan a whole table...
**```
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
 



