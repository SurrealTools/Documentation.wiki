Querying for a field subset requires Surreal to load full row first internally before plucking out the requested fields.

### Pattern Matching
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
### CONTAINS Queries
```sql
CREATE person:test SET tags = ['one', 'two', 'three', 'fourth'];
SELECT * FROM person WHERE tags CONTAINS 'one'; -- true
SELECT * FROM person WHERE tags CONTAINSNOT 'four'; -- true
SELECT * FROM person WHERE tags CONTAINSANY ['one', 'four']; -- true
SELECT * FROM person WHERE tags CONTAINSALL ['one', 'four']; -- false
SELECT * FROM person WHERE tags ?~ 'four' -- true
SELECT * FROM person WHERE tags ?~ 'for' -- true
```
