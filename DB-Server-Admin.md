### Namespace
```sql
INFO FOR Namespace
```
- nl = DEFINE LOGIN my_user ON NAMESPACE PASSWORD '123456';
- nt = DEFINE TOKEN my_token ON NAMESPACE HS256 VALUE 'asdasdadasdasd';
- ns = DEFINE DATABASE .....

### Database
```sql
INFO FOR DB
```
- dl = DEFINE LOGIN my_user ON DATABASE PASSWORD '123456';
- dt = DEFINE TOKEN my_token ON DATABASE HS256 VALUE 'asdasdadasdasd';
- sc = DEFINE SCOPE .....
 -tb = DEFINE TABLE .....

### Table
```sql
INFO FOR Table user
```
- ev = DEFINE EVENT test ON TABLE person;
- fd = DEFINE FIELD temp ON TABLE person;
- ft = DEFINE TABLE temp AS SELECT * FROM person;
- ix = DEFINE INDEX temp ON TABLE person FIELDS age;

### Implicit Select Without From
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
