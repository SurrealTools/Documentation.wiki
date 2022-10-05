# Surrealdb Notes
--------------------------------------------------------------------------------------------------
**Surreal issues**
--------------------------------------------------------------------------------------------------
- Info for table user //Returing ok for non-existing table.

--------------------------------------------------------------------------------------------------
**Suggestion**
--------------------------------------------------------------------------------------------------

When sending multiple queries in the same request, If one query failed then all queries failed.

I want to stop making so many null and none assertions, so what i propose is that types are non-nullable/none-able by default when types are defined, but that you're able to explicitly choose multiple types (e.g. DEFINE FIELD field ON table TYPE string OR none) instead of asserting (DEFINE FIELD field ON table TYPE string ASSERT $value != NULL). and it's especially worse when you want people to be able to input the string "NULL", since that equals null with the != operator, so you'd have to do this: ASSERT IF ($value == NULL) THEN false ELSE true END to be able to invert the stricter == operator

---------------------------------------------------------------------------------------------------
**Tips and Tricks**
---------------------------------------------------------------------------------------------------

**UnRelate records**

```sql
DELETE interested_in WHERE in.username = 'user_male' AND out = gender:female
```

**Cache CORS request**

https://httptoolkit.tech/blog/cache-your-cors/

**Records are not deleted when the field is removed. Use**

```sql
REMOVE <field> on <table>
UPDATE <tabele> OR UPDATE <table> SET <field> = none
```
- If a field with constraints is added later on then the constaint is not enforced on existing records.
- Schemaless and schemafull has not effect. If a field is defined then constaint is enforced or new records.
- If table is Schemafull then any extra undefined field will not be added to new record.

**Docker**

```shell
docker run --rm -p 8000:8000 -v /tmp:/tmp surrealdb/surrealdb:latest start --user root --pass root file:/tmp/my_db
docker run --rm surrealdb/surrealdb:latest sql --conn http://localhost:8000 --user root --pass root --ns test --db test

docker run --pull --rm surrealdb/surrealdb:latest help
```
**Start SurrealDB with SSl/TLS**

SurrealDB doesn't run with SSL/TLS unless you explicitly start it with a certificate and a key.
You need to start surreal with the following options:
```shel
surreal start --web-crt my_certificate.crt --web-key my_certificate.key
```

**Performance**

It's quicker to ingest records in a transaction.
```sql
BEGIN;
CREATE person;
CREATE person;
CREATE person;
COMMIT;
```

**Search Records**

**Pattern Matiching For Search**

```sql
SELECT * FROM person WHERE name CONTAINS "something"; -- contains
SELECT * FROM person WHERE name = /something/; -- matches regex
SELECT * FROM person WHERE email = /gmail.com$/; -- ends with gmail.com
SELECT * FROM person WHERE email ~ "GMail"; -- fuzzy matches
SELECT * FROM person WHERE emails.*.value ?= /gmail.com$/; -- any email value ends with gmail.com
SELECT * FROM person WHERE emails.*.value ?~ "GMail"; -- any email value fuzzy matches
SELECT * FROM person WHERE emails.*.value *= /gmail.com$/; -- all email values end with gmail.com
SELECT * FROM person WHERE emails.*.value *~ "GMail"; -- all email values fuzzy match
```

**IDs in Surreal**

1. Integer IDs (1, 2, 3)
2. Any string for an ID (any text or a UUID)
3. Auto-generated IDs (these look like person:dxbebreslfp0er668y7k)
The auto-generated IDs are similar to UUIDv6 in that they sort nicely, but are also URL/SQL friendly. So therefore in SurrealDB I can write SELECT * FROM person:dxbebreslfp0er668y7k without needing to quote the id using backticks or angular brackets... SELECT * FROM person:⟨30d5bc81-e837-4b6d-83b3-39cd1c8892b7⟩
But for flexibility you can create a record with any text for the ID ... SELECT * FROM person:⟨this is my record id⟩

you can't do ascending integer ids in SurrealDB yet. So you could specify a number, but not have that auto-increment. Maybe something like this would work though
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

**What is the difference between MERGE and PATCH keywords for UPDATE?**

1. CONTENT / REPLACE sets all of the record fields to the fields in the object
2. MERGE overwrites the record fields which are in the specified object
3. PATCH accepts an array of JSON Patch transformations to modify the record...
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
```sql
DEFINE FIELD author ON TABLE book TYPE record (author); -- single type
DEFINE FIELD author ON TABLE book TYPE record (author, person); -- polymorphic types
DEFINE FIELD author ON TABLE book TYPE record (author) ASSERT $value != NONE; -- ensure a value is set
```
SurrealDB, the record pointers point directly to a record. There is no table lookup, scans, or index lookups. So the 1:N, N:1, or N:M is pretty efficient. In regular SQL, you do have to have the child id on the parent record, and the parent id on the child record
```sql
DEFINE EVENT author ON TABLE book WHEN true THEN (UPDATE $after.author SET books += $this);
```

The graph edges (created using RELATE) can have metadata set on them, as they are themselves records. In addition, they can be traversed both ways when querying. So you can follow all edges 'out' or follow all edges 'in' (or both ways too).
Record links on the other hand, only point out...the record that it points to has no idea that it is being linked to.

We do have plans to create record link constraints (so when adding a record pointer link between records, it gets added to the record, and can then update the foreign record), but it doesn't do that yet.

Relations are bi-directional, and allow single, single-to-many, or many-to-many relationships. However they do have more overhead because of this...
1. There is a reference added to the start record.
2. There is a node record added (the edge).
3. There is a reference added to the edge record (pointing to the start record).
4. There is a reference added to the edge record (pointing to the end record).
5. There is a reference added to the end record.
But it depends on how you want to be able to query the data later.
On another note, we have a new feature on our roadmap 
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
**
Filter on the graph edge...**

```sql 
SELECT
  ->connected->(sensor WHERE type = "fridge")->emit->(reading AS reading)
FROM
  printer:dtrtbz3427wi8431510l
FETCH
  sensor, reading
```

**Authentication**

You can define permissions on a TABLE or FIELD
```sql
DEFINE TABLE person SCHEMALESS PERMISSIONS FOR select FULL FOR create, update, delete WHERE $audh.admin = true;
DEFINE FIELD password ON TABLE person TYPE string PERMISSIONS NONE;
```
**If I have seven user roles, would assigning each to a different scope make the most sense?**

It's very flexible, I guess it depends on how the user roles will login. Are the different users in different tables? Usually if you have an admin table and a user table, you would use a different scope for signin for each. If the users signin the same way, but there is a field on the user record which denotes what permissions levels they have, thenyou could just do one scope.Once you have signed in the user, you can access the user record in PERMISSION clauses by using $auth.
```sql
DEFINE TABLE order PERMISSIONS FOR update WHERE $auth.permissions.update_orders = true;
```
$token (in 1.0.0-beta.8) can access all the fields in the JWT
$auth is the reference to the record which is returned from the SCOPE SIGNIN/SIGNUP clause

-  $auth will refer to the record which was returned in the SIGNUP or SIGNIN query. 
- $scope will be the name of the scope that the user signed in to
- $token will be the JWT token contents itself (coming in 1.0.0-beta.8)
- $session has various data about the session including ip/origin/ns/db/sc/auth data

You can access the user record which is authenticated with...
```sql
SELECT * FROM $auth;
-- To fetch a field on the user record...
SELECT * FROM $auth.email;
SELECT * FROM $auth.username;
-- And use it in queries
SELECT * FROM payment WHERE user = $auth;
-- Or with a field
SELECT * FROM payment WHERE username = $auth.username;
```
```sql
DEFINE TABLE restaurant SCHEMALESS
  PERMISSIONS
    FOR select FULL
    FOR create, update, delete WHERE $scope = "admin" AND $auth.admin = true
;
```

If authenticating as a root user, you can use basic authentication, or...
```javascript
db.signin({
  user: 'root',
  pass: 'root',
});
```
If authenticating as a NAMESPACE user...
```sql
USE NS test;
DEFINE LOGIN my_login ON NAMESPACE PASSWORD '123456';
```
```javascript
db.signin({
  NS: 'test',
  user: 'my_login',
  pass: '123456',
});
```
If authenticating as a DATABASE user...
```sql
USE NS test DB test;
DEFINE LOGIN my_login ON DATABASE PASSWORD '123456';
```
```javascript
db.signin({
  NS: 'test',
  DB: 'test',
  user: 'my_login',
  pass: '123456',
});
```
If authenticating as a SCOPE user...
```sql
USE NS test DB test;
DEFINE SCOPE my_scope SESSION 24h
  SIGNUP ( CREATE user SET email = $email, pass = crypto::argon2::generate($pass), interests = $interests )
  SIGNIN ( SELECT * FROM user WHERE email = $email AND crypto::argon2::compare(pass, $pass) )
;
```
```javascript
db.signup({
  NS: 'test',
  DB: 'test',
  SC: 'mu_scope',
  email: 'me@acme.com',
  pass: '123456',
  interests: ['my', 'hobbies'],
});
db.signin({
  NS: 'test',
  DB: 'test',
  SC: 'mu_scope',
  email: 'me@acme.com',
  pass: '123456',
});
```
As a developer you have complete control over the signup and signin functionality..
```sql
USE NS my_ns DB my_db;
DEFINE TABLE user SCHEMAFULL PERMISSIONS FOR select, update WHERE id = $auth.id FOR create, delete NONE;
DEFINE SCOPE allusers
    -- the JWT session will be valid for 14 days
    SESSION 14d
    -- The optional SIGNUP clause will be run when calling the signup method for this scope
    -- It is designed to create or add a new record to the database.
    -- If set, it needs to return a record or a record id
    -- The variables can be passed in to the signin method
    SIGNUP ( CREATE user SET settings.marketing = $marketing, email = $email, pass = crypto::argon2::generate($pass), tags = $tags )
    -- The optional SIGNIN clause will be run when calling the signin method for this scope
    -- It is designed to check if a record exists in the database.
    -- If set, it needs to return a record or a record id
    -- The variables can be passed in to the signin method
    SIGNIN ( SELECT * FROM user WHERE email = $email AND crypto::argon2::compare(pass, $pass) ) /* this optional clause will be run when calling the signup method for this scope */
```

Then you could use the following query from the client to signup (create) a new user, or signin (select) an existing user...
```javascript
db.signup({
    NS: 'my_ns',
    DB: 'my_db',
    SC: 'allusers', // We want to signup to the 'allusers' scope defined above
    email: 'test@acme.com', // We can add any variable here to use in the SIGNUP clause
    pass: 'some password', // We can add any variable here to use in the SIGNUP clause
    marketing: true, // We can add any variable here to use in the SIGNUP clause
    tags: ['rust', 'golang', 'javascript'], // We can add any variable here to use in the SIGNUP clause
});
db.signin({
    NS: 'my_ns',
    DB: 'my_db',
    SC: 'allusers', // We want to signup to the 'allusers' scope defined above
    email: 'test@acme.com', // We can add any variable here to use in the SIGNUP clause
    pass: 'some password', // We can add any variable here to use in the SIGNUP clause
});
```

Then finally, the record that is returned in the SIGNUP or SIGNIN clause can be used in other queries, once authenticated...
```sql
SELECT * FROM browsing_history WHERE user = $auth.id;
SELECT * FROM programming_language WHERE name IN $auth.tags;
```

You are also able to see what scope was authenticated for the user...
```sql
SELECT * FROM $scope;
```

And therefore you can limit what the users can see based on scope (for example have different scopes for admins or users)...
```sql
DEFINE TABLE system_settings SCHEMALESS PERMISSIONS WHERE $scope = 'admin';
```

Remember that you can add as many scopes as you want (for different levels of users), and your permissions can check for these different scopes. The object sent to the signup/signin method can be anything....
If authenticating as a root user...
```javascript
{
  user: 'root',
  pass: 'root',
}
```
If authenticating as a NAMESPACE user...
```sql
USE NS test;
DEFINE LOGIN my_login ON NAMESPACE PASSWORD '123456';
```
```javascript
db.signin({
  NS: 'test',
  user: 'my_login',
  pass: '123456',
});
```
If authenticating as a DATABASE user...
```sql
USE NS test DB test;
DEFINE LOGIN my_login ON DATABASE PASSWORD '123456';
```
```javascript
db.signin({
  NS: 'test',
  DB: 'test',
  user: 'my_login',
  pass: '123456',
});
```
If authenticating as a SCOPE user...
```sql
USE NS test DB test;
DEFINE SCOPE my_scope SESSION 24h
  SIGNUP ( CREATE user SET email = $email, pass = crypto::argon2::generate($pass), interests = $interests )
  SIGNIN ( SELECT * FROM user WHERE email = $email AND crypto::argon2::compare(pass, $pass) )
;
```
```javascript
db.signup({
  NS: 'test',
  DB: 'test',
  SC: 'mu_scope',
  email: 'me@acme.com',
  pass: '123456',
  interests: ['my', 'hobbies'],
});
db.signin({
  NS: 'test',
  DB: 'test',
  SC: 'mu_scope',
  email: 'me@acme.com',
  pass: '123456',
});
```
The email and user would only be specified if needed in the SIGNUP or SIGNIN clause... As a user you can choose to use any variable names in the SIGNUP / SIGNIN query, and no limit on what variables you pass in either...
if using SurrealDB from server side (without permissions / authentication scopes), then you would just use one of the ROOT/NS/DB user types. When using SCOPES, then in addition to the NS, DB, SC keys, you can pass any parameters, and those become parameters in the SIGNUP and SIGNIN clause in the SCOPE definition... 


**Table**

INFO FOR Table user
1. ev = DEFINE EVENT test ON TABLE person;
2. fd = DEFINE FIELD temp ON TABLE person;
3. ft = DEFINE TABLE temp AS SELECT * FROM person;
4. ix = DEFINE INDEX temp ON TABLE person FIELDS age;

**Database**

INFO FOR DB
1. dl = DEFINE LOGIN my_user ON DATABASE PASSWORD '123456';
2. dt = DEFINE TOKEN my_token ON DATABASE HS256 VALUE 'asdasdadasdasd';
3. sc = DEFINE SCOPE .....
4. tb = DEFINE TABLE .....

**Namespace**

INFO FOR Namespace
1. nl = DEFINE LOGIN my_user ON NAMESPACE PASSWORD '123456';
2. nt = DEFINE TOKEN my_token ON NAMESPACE HS256 VALUE 'asdasdadasdasd';
3. ns = DEFINE DATABASE .....

**Implicit SELECT without FROM**

```sql
CREATE person:tobie SET name = 'Tobie', brother = person:jaime;
CREATE person:jaime SET name = 'Jaime', brother = person:tobie;
-- Return something explicitly
RETURN person:jaime.brother.name;
-- Return something more complex
RETURN {
    tobie: person:tobie.name,
    jaime: person:jaime.name,
};
```

To speed up inserts for testing you can use: Which will generate records with random UUIDs.
```sql
CREATE |person:1000| CONTENT {
    name: rand::string(10),
    age: rand::int(1, 100),
};
```

Alternatively if you want incrementing IDs for testing you. can use: Which will generate records with integer IDs that go from 1 to 1000.
```sql
CREATE |person:1..1000| CONTENT {
    name: rand::string(10),
    age: rand::int(1, 100),
};
```
The /key/:table creates a new record in that table with a random id...
The /key/:table/:id creates a new record with a specific id in that table..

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
you can also use record links (which are just pointers, and not bi-directional)...
```sql
UPDATE person:tobie SET name = 'Tobie', friend = person:jaime;
UPDATE person:jaime SET name = 'Jaime', friend = person:tobie;
SELECT friend.name FROM person:tobie; -- Will return 'Jaime'
-- You can traverse records as many times as you want in a query
SELECT friend.friend.friend.friend.friend.name FROM person:tobie; -- Will return 'Jaime'
```
These are very efficient, because they point directly at a single record, and require no lookup or scan.
You can then define field constraints...
```sql
DEFINE FIELD friend ON TABLE person TYPE record (person); -- single type
DEFINE FIELD friend ON TABLE person TYPE record (person, animal); -- polymorphic types
DEFINE FIELD friend ON TABLE person TYPE record (person) ASSERT $value != NONE; -- ensure a value is set
```
And then you could create a back reference if you want...
```sql
DEFINE EVENT friend ON TABLE person WHEN $after.friend THEN (UPDATE $after.friend SET friend += $this);
```
Think of a record id, as a foreign key which points out, but doesn't point back in.
Think of a graph edge, as a bi-directional connection between 2 records.So you could do...
```sql
CREATE person:tobie SET name = 'Tobie', brother = person:jaime;
CREATE person:jaime SET name = 'Jaime', brother = person:tobie;
SELECT brother.name AS brother FROM person;tobie;

OR

CREATE person:tobie SET name = 'Tobie';
CREATE person:jaime SET name = 'Jaime';
RELATE person:tobie->is_brother_of->person:jaime;
SELECT ->is_brother_of->person.name AS brother FROM person;tobie;

```sql
LET $login = ( CREATE login SET ts = time::now() );
RELATE user:1->logged_in->$login;
SELECT *, ->logged_in->login.ts FROM user:1;
```
**Transactions**

Currently all transactions (and every write) to SurrealDB use Snapshot Isolation.

The problem is that references will be ever increasing, so think of a transaction that has many different accounts.
As transactions come in I want to link it to every account.But then I want to find every transaction for an account.
That could be 100,000snot sure which is the more effecient way to handle

You'd want to use the graph edges (RELATE) for this case.If you are traversing all 'in' edges to an account, then fetching these 'in' edges is efficient.
```sql
LET $account = ( SELECT * FROM account WHERE name = 'apple' LIMIT 1 );
LET $payment = ( CREATE payment SET amount = 1991040.13 );
RELATE $account->made_payment->$payment SET created_at = time::now();
SELECT ->made_payment->(payment WHERE created_at > time::now() - 1d) FROM $account;
```

**Analytics**

**Do I get it right that I can actually speed ordered queries by defining a table which is already ordered by a field that I need?
DEFINE TABLE pools_by_liquidity AS SELECT * FROM pool ORDER BY liquidityUSD**

'foreign tables' don't have orders, or limits. But they are great for speeding up GROUP BY or WHERE filters on a specific table.

The count() function has a couple of different uses...
1. The first is to aggregate data in a GROUP BY clause...
```sql
SELECT count() AS total FROM user GROUP BY ALL;
```
2. The second is to count the total number of array values within a single record...
```sql
CREATE person:tobie SET tags = ['Golang', 'Rust', 'JavaScript'];
SELECT count(tags) AS total_tags FROM person;
```
3. The third is to count the number of remote graph edge connections...
```sql
SELECT count(->knows->person) AS total_friends FROM person;
```

I have datalake-like tables (append-only): user, login-log. It's collecting just fine, but also I want to have a new BI-like  table, say, user-statistic, where I want to show the user plus the count of login attempts within the last 30 days.
```sql
DEFINE TABLE login;

DEFINE TABLE logins_by_user_by_month AS
  SELECT
    count() AS total,
    time::group(time, 'month') AS month,
    user
  FROM
    login
  GROUP BY user, month
;

CREATE login SET user = user:tobie, time = time::now();
CREATE login SET user = user:tobie, time = time::now();
CREATE login SET user = user:tobie, time = time::now();
CREATE login SET user = user:tobie, time = time::now();
CREATE login SET user = user:tobie, time = time::now();

SELECT * FROM logins_by_user_by_month WHERE user = user:tobie AND month = "2022-09-00";
```


you need to add the ‘agility’ field to the SELECT expression. Then you can group by the ‘agility’ field.
```sql
SELECT math::sum(strength), agility FROM player GROUP BY agility;

INSERT INTO player (agility, strength, scores) VALUES (10, 10, [97, 83, 79]);
INSERT INTO player (agility, strength, scores) VALUES (10, 50, [87, 90, 88]);
```
Basically, the math::sum() function needs to know if it is an aggregate function or not. It detects whether it is an aggregate function by seeing if there is a GROUP BY clause.

If there is a GROUP BY clause it performs an aggregate across the different records...
```sql
SELECT math::sum(strength) FROM player GROUP BY ALL;
```
```json
[
  {
    "time": "127.166µs",
    "status": "OK",
    "result": [
      {
        "math::sum": 60
      }
    ]
  }
]
```

If there is no GROUP BY clause, then the function sums up values in a field...
```sql
SELECT id, math::sum(scores) AS total_score FROM player;
```
```json
[
  {
    "time": "111.833µs",
    "status": "OK",
    "result": [
      {
        "id": "player:44gcrkjx7qexkqqi7ohs",
        "total_score": 265
      },
      {
        "id": "player:kp98yuru87qvc6rjm2g1",
        "total_score": 259
      }
    ]
  }
]
```
However...
```sql
SELECT math::sum(strength) FROM player;
```
Should return
```json
[
  {
    "time": "203.041µs",
    "status": "OK",
    "result": [
      {
        "math::sum": 50
      },
      {
        "math::sum": 10
      }
    ]
  }
]
```
```sql
SELECT math::sum(math::sum(scores)) FROM player GROUP BY ALL;
```
will return all of the aggregated scores, for all players together. the GROUP BY aggregate applies to the outermost function only.

Records IDs appear as strings, but are not stored as strings.However you can also use backticks...
```sql
SELECT * FROM `123`;
OR angle brackets...
SELECT * FROM ⟨123⟩;
SELECT * FROM ⟨123⟩:⟨456⟩;
```
```sql
SELECT * FROM $auth which should return the user id, or the user record for the authenticated user.
```
```sql
CREATE person:test SET tags = ['one', 'two', 'three', 'fourth'];
SELECT * FROM person WHERE tags CONTAINS 'one'; -- true
SELECT * FROM person WHERE tags CONTAINSNOT 'four'; -- true
SELECT * FROM person WHERE tags CONTAINSANY ['one', 'four']; -- true
SELECT * FROM person WHERE tags CONTAINSALL ['one', 'four']; -- false
SELECT * FROM person WHERE tags ?~ 'four' -- true
SELECT * FROM person WHERE tags ?~ 'for' -- true
```

```sql
DEFINE FIELD difference ON metrics TYPE any VALUE <future> { expected_sales - previous_sales };
-- or just
DEFINE FIELD difference ON metrics VALUE <future> { expected_sales - previous_sales };
DEFINE FIELD difference ON metrics TYPE int VALUE <future> { expected_sales - previous_sales };
-- if it has to be a positive number
DEFINE FIELD previous_sales ON metrics TYPE INT ASSERT $value > 0;
-- or if the number should only ever increase
DEFINE FIELD previous_sales ON metrics TYPE INT ASSERT $after >= $before;
```
you also have access to the current record/document with the $this variable. So you could do...
```sql
DEFINE FIELD previous_sales ON metrics TYPE int ASSERT
    IF $this.rank > 10 THEN
         $value > 100
    ELSE
        $value > 10 
    END
;
```
Can you remove the TYPE int from the DEFINE FIELD difference statement? 
I think it's converting the value to an integer (which means it is stored as an integer, and not a future).
Let me know if that works
@joltmode the <future> is useful if you are calculating or comparing to something that changes (time::now() for instance). In your case, you don't necessarily need to use it anyway. Instead of storing a function which computes the value on output, you could just store the value on input...
```sql
-- Re-computed everytime the data is selected...
DEFINE FIELD difference ON metrics VALUE <future> { $this.expected_sales - $this.previous_sales };
-- Calculated only once, when the record is updated...
DEFINE FIELD difference ON metrics TYPE int VALUE $this.expected_sales - $this.previous_sales;
```
Ok I know I told you to use $this but ignore that. Try this...
```sql
DEFINE FIELD difference ON metrics VALUE <future> { expected_sales - previous_sales };
```
  
**Data Modeling and Schema**
  
**Delete TABLE**

```sql
DELETE FROM type::table(tbl_page);
```
  
Record IDs are sorted, so you could use complex record IDs to ensure that new records (writes) always sit next to each other on the storage engine. Because of that, it is likely that the write throughput will be better when writing almost sequential ids (in a single node) - depending on your specific scenario.
 
Every FIELD AND EVENT has:
1. $value which refers to the current value being passed in
2. $before which refers to the previous value before any updates were made
3. $after which refers to the value that it has been changed to (same as $value)
4. You can also access other fields in the document, just by specifying them by name (no need for $ or anything)...
```sql
DEFINE FIELD total_amount ON TABLE order VALUE net_price + shipping;
```
  
When in SCHEMAFULL mode you need to define EVERY field...
```sql
 DEFINE TABLE person SCHEMAFULL;
DEFINE FIELD info ON person TYPE object;
DEFINE FIELD info.hello ON person TYPE number;

CREATE person:me CONTENT {
    info: {
        hello: 123
    }
};
```
**Number Format**
  
SurrealDB currently defaults non-integers to decimals not floats:
```sql
create thing:float set num = <float> 4.2;
[{"time":"543.52µs","status":"OK","result":[{"id":"thing:float","num":4.2}]}]
create thing:decimal set num = <decimal> 4.2;
[{"time":"453.885µs","status":"OK","result":[{"id":"thing:decimal","num":"4.2"}]}]
``` 
SurrealDB Record IDs support:

Integers: person:1, person:1000
Strings: person:test, person: 5349b4ddd2781d08c09890f3
Complex strings: person:⟨fb2cd733-eec4-4354-b070-3aba18c2a67a⟩ (can also use backticks, but I don't want to deal with Markdown escaping)
Arrays: person:['London', '2022-09-01']
Objects: person:{ city: 'London', date: '2022-09-01' }
Although SurrealDB does parse and store UUIDs as a separate type, for record IDs they are treated as strings, and sorted accordingly with other strings.

Querying for a field subset requires Surreal to load full row first internally before plucking out the requested fields.
```sql
DEFINE FIELD difference ON metrics VALUE expected_sales - previous_sales;
```
That field will always be computed each time the record is updated, and either of those values are changed...
And then that value is stored on the record itself, and not computed each time the record is 'output'.

If this field to a table with records in there, will the existing "rows" also get computed? 


The benefit of <future> values are when you are dealing with dynamically changing data (i.e comparing something to the current time like a countdown, or a specific date in the future, or something like that)... that will ALWAYS have a different result EVERY time it is selected and output. To reiterate, futures are great for constantly changing dynamic values (that are always different regardless of any changes to the record data). Computed fields are actually computed and stored on the record when inserting/updating, and are only ever changed when the record fields that they rely on are updated..

If this field to a table with records in there, will the existing "rows" also get computed?
No, you'll just need to run UPDATE user (or whatever table name you want) without SET



For values locality, one method would be to use complex record IDs. https://surrealdb.com/releases#v1-0-0-beta-7

As an example you could do...
```sql
CREATE restaurant:{ country: 'GBR', hash: geo::hash::encode(51.509865, -0.118092) } SET name = "McDonalds";
```
And then perform a range query on those records...
```sql
SELECT * FROM restaurant:{ country: 'GBR', hash: 'abcde' }..{ country: 'GBR', hash: 'efghi' };
```

 If the field you are updating is already an array, then you can just += "item" to go into the array.
If the field doesn't exist, and you want to create an array, then += ["item"] can be used.
```sql
DEFINE FIELD role ON TABLE person TYPE record (role);
```
to ensure that the field does not become an embedded object if it doesn't exist... 
```sql
DEFINE EVENT email ON TABLE user WHEN $before.email != $after.email THEN http::post('https://my-api.com/update', $after);
DEFINE EVENT email ON TABLE user WHEN $event = "CREATE" AND $after.email THEN http::post('https://my-api.com/created', $after.email);
DEFINE EVENT email ON TABLE user WHEN $event = "DELETE" AND $before.email THEN http::post('https://my-api.com/deleted', $before.email);
```sql
```
surreal start --log trace --user root --pass root file:/Users/nationtech/SurrealDB
```

you can't rename a table in SurrealDB. The primary reason is that all record IDs store the table with the ID itself (allowing for the record pointer links, and the graph edge connections). You are able to copy records to another table...
```sql
INSERT INTO recordings_san_francisco (SELECT * FROM temperature WHERE city = 'San Francisco');
```
which will add all of those records, with the new table name. However it's not quite the same, as any pointer (temperature:1341039) within the database will still point at the temperature table...

time-series records in SurrealDB.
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
You won't ever be able to run aggregate (GROUP BY clauses) on LIVE queries, but you can do it a different/better way...
2. What you will be able to do is create a computed view...
```sql
DEFINE TABLE person_by_age AS
  SELECT math::mean(age), country FROM person GROUP BY country
;

and then create a live query which watches that table/view...
LIVE SELECT * FROM person_by_age;
```
This would then be more efficient, as the live query is only being 'activated' for single record changes, and not potentially large whole tables.

Computed fields you could do...
 ```sql
DEFINE FIELD my_new_field ON TABLE person VALUE function() {
  return 'something from javascript';
};

Or you could use futures...
DEFINE FIELD releasedate ON TABLE movie VALUE <future> { releasedate - time::now() };
```
you can name your fields how you want really. I guess it depends on what languages/backgrounds you come from. In my sense, I like to nest fields...
 ```sql
DEFINE FIELD name ON TABLE person TYPE object;
DEFINE FIELD name.first ON TABLE person TYPE string;
DEFINE FIELD name.last ON TABLE person TYPE string;
```
**Array Types**
  
```sql
DEFINE FIELD hobbies ON TABLE person TYPE array;
DEFINE FIELD hobbies.* ON TABLE person TYPE object;
DEFINE FIELD hobbies.*.name ON TABLE person TYPE string;
  
-- You can define arrays of record IDs
DEFINE FIELD friends ON TABLE person TYPE array;
DEFINE FIELD friends.* ON TABLE person TYPE record (person);
-- This allows you to specify embedded objects too
DEFINE FIELD friends ON TABLE person TYPE array;
DEFINE FIELD friends.* ON TABLE person TYPE object;
DEFINE FIELD friends.*.relation ON TABLE person TYPE string;
DEFINE FIELD friends.*.who ON TABLE person TYPE record (person);
  
CREATE person:tobie SET friends = [
  { who: person:jaime, relation: 'brother' },
  { who: person:bob, relation: 'schoolfriend' },
];
  
SELECT friends[*].who.name FROM person:tobie;
-- or
SELECT friends.*.who.name FROM person:tobie;
SELECT friends[WHERE relation = 'brother'].who.name FROM person:tobie;
  
```
**Enums**
  
```sql
DEFINE FIELD mood ON TABLE person TYPE string ASSERT $value IN ['sad', 'ok', 'happy'];
or if you want mutliple different potential types on a field...!?
DEFINE FIELD mood ON TABLE person TYPE any ASSERT $value IN ['sad', true, 'happy'];
```
**Call http request on EVENT statement**
```sql
    DEFINE EVENT my_notification ON TABLE user WHEN $event = "UPDATE" THEN http::post('https://my-remote-endpoint.com', { action: $event, data: $this });
```
 will send the following event...
```json
   
{
    action: 'UPDATE',
    data: {
        id: 'user:testing',
        name: 'some name',
        age: 22,
    }
}
```
**Delete all records**
  
```sql
    DELETE FROM $thing
    or
    DELETE $thing
    DELETE FROM $thing RETURN $before.name
```
**Drop an entire db**
  
```sql 
USE NS my_ns DB my_db;
REMOVE DATABASE my_db;
```
**Geometries**
  
How do we define geometries in SQL as part of a schema?
```sql
-- Allow any geometry type
DEFINE FIELD location ON TABLE restaurant TYPE geometry(feature);
-- Allow just geo points
DEFINE FIELD location ON TABLE restaurant TYPE geometry(point);
-- Allow just geo polygons
DEFINE FIELD location ON TABLE restaurant TYPE geometry(polygon);
-- Allow polygons or multipolygons
DEFINE FIELD location ON TABLE restaurant TYPE geometry(polygon, multipolygon);
-- Allow multipolygons or geojson collections
DEFINE FIELD location ON TABLE restaurant TYPE geometry(multipolygon, collection);
-- Available types are ... feature, point, line, polygon, multipoint, multiline, multipolygon, collection
```
How can we return only one item from the selection array? How can I get only single user from this sub-query?
if you use a LIMIT on the subquery this will work. SurrealDB knows that you just want 1 record, so makes it a record link, not an array of record links...
```sql
INSERT INTO post {
  author: (SELECT id FROM user WHERE name = 'Anna' LIMIT 1)
};
```
**Read-Only Fields**
  
    ```sql
    -- Set a readonly field which is always a certain value
DEFINE FIELD enabled ON TABLE user VALUE true;
-- Set a field which is always a certain value and can't be updated
DEFINE FIELD created_at ON TABLE user VALUE $value OR time::now();
-- Set a field which can have a value set, but can't be changed after that
DEFINE FIELD purchased_at ON TABLE user VALUE $before OR $value;
-- Set a field which starts at 1, and allows for a new value to be set, but only if it increments
DEFINE FIELD score ON TABLE user VALUE $value OR $before OR 1 ASSERT $after >= $before;
```
**What does DEFINE TABLE @name DROP do?**

1. Basically, the DROP keyword configures a table to ignore all writes. 
2. It's useful if you have many high-frequency readings (CPU/temperature), and you actually just need to aggregate this data together in a streaming/rolling manner. 
3. So what you can do is define foreign tables / views, which read off of the 'dropped' table, while the actual event data is not stored and not taking up any data storage space...
```sql
-- Drop all writes to the 'temperature' table
DEFINE TABLE temperature DROP;
DEFINE FIELD city ON temperature TYPE string;
DEFINE FIELD temp ON temperature TYPE float;
DEFINE FIELD time ON temperature TYPE datetime;
-- Create tables to aggregate temperature readings
DEFINE TABLE average_temperature_by_city_by_day AS
  SELECT
    math::mean(temp) AS average,
    time::group(time, 'day') AS day,
    city
  FROM
    temperature
  GROUP BY city, day
;
DEFINE TABLE average_temperature_by_city_by_hour AS
  SELECT
    math::mean(temp) AS average,
    time::group(time, 'hour') AS hour,
    city
  FROM
    temperature
  GROUP BY city, hour
;
```
**How to fetch a nested record link? Ex: I have 3 tables: country, state and city. I want to 'select * from city fetch state', but also want to fetch the country from the state**
  
```sql
-- fetching multiple fields
SELECT * FROM city FETCH state, country;
-- or fetching further, from the fetched field
SELECT * FROM city FETCH state, state.districts
-- or using the select clause instead
SELECT *, state.*, country.* FROM city;
-- or fetching further in more nested records
SELECT *, state, state.districts AS districts FROM city;
```
LIVE and UPDATE has a way to get diffs for updated records. $before and $after values and $diff.
    
The record id can be a uuid, but because of the - characters is needs to be enclosed within certain characters...
```sql
CREATE person:test SET name = 'test';
CREATE person:`this is an id with spaces` SET name = 'test';
CREATE person:`e030f6a5-5b11-4cde-adfb-e81d0e12d6e0` SET name = 'test';
-- You can also use angle brackets (not found on a keyboard though)...
CREATE person:test SET name = 'test';
CREATE person:⟨this is an id with spaces⟩ SET name = 'test';
CREATE person:⟨8424486b-85b3-4448-ac8d-5d51083391c7⟩ SET name = 'test';
-- Or using a function
CREATE type::thing('person', '8424486b-85b3-4448-ac8d-5d51083391c7') SET name = 'test';
```
Alternatively, from a client library you could run...
```sql
db.query("UPDATE type::thing('person', 'e030f6a5-5b11-4cde-adfb-e81d0e12d6e0') SET name = $name;", {
    name: 'test'
});
```
**Cascading Deletes**
  
Currently SurrealDb doesn't do cascading deletes. You can use EVENTs to do the same thing though...
```sql
DEFINE EVENT delete_user ON TABLE user WHEN $event = "DELETE" THEN (DELETE FROM $before.addresses);
```
In events there are...
1. $before which is a reference to the document/record before any updates were made.
2. $after which is a reference to the document/record after any updates were made.
3. $event which is the event type (CREATE, UPDATE, DELETE).
4. $value which is an alias of $after.
    
```sql
RELATE user:tobie->write->article:surreal SET tags = ['golang', 'rust'], time.written = time::now();
RELATE person:tobie->purchased->product:macbook SET time.purchased = time::now(), amount = 3000.00, currency = 'USD';
```
**Remove a Field**
  
How do I remove a field in a no-schema style? so if I created some records with say field likes but then I want to remove this field.
you can set it to NONE.
1. NULL adds the field but sets it to null
2. NONE  removes the field completely OR use UPdat Path
```sql
update account patch [{op: "remove", path:"/role"}]
```

I have a sample data of beverage->soldin->coffeeshop attaching a price to the soldin relationsip. I'm trying to get query.
```sql
SELECT name, ->(soldin AS soldin)->(coffeeshop AS shop) from beverage:latte;
```
How would I check if a field exists?
```sql
SELECT * FROM person WHERE email !== NONE;
```
**CONTAINS**
  
The CONTAINS operator is case sensitive, is there a way to make it case insensitive?
Yes, contains matches case sensitively for what it’s operating on.You could do something like this (it's not the same because it fuzzy matches)...
```sql
SELECT * FROM ["one", "two", "three"] ?~ "THree"; -- true
-- But it wil also match
SELECT * FROM ["one", "two", "three"] ?~ "THr"; -- true
SELECT * FROM ["one", "two", "three"] ?= /^(?i)Three$/; -- true
-- ?= operator check that ANY item in the array is equal to...
-- ^ part of the regex matches the start of the string
-- (?i) part of the regex matches insentively
-- $ part of the regex matches the end of the string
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
 



