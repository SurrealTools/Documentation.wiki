### Delete TABLE
```sql
DELETE FROM type::table(tbl_page);
```

### Delete Records
Records are not deleted when the field is removed. use 
```sql
REMOVE <field> on <table>
UPDATE <tabele> OR UPDATE <table> SET <field> = none
```
- If a field with constraints is added later on then the constaint is not enforced on existing records.
- Schemaless and schemafull has not effect. If a field is defined then constaint is enforced or new records.
- If table is Schemafull then any extra undefined field will not be added to new record.