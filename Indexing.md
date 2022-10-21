### Multi Column Index
```sql
DEFINE INDEX idx_email ON user COLUMNS email, companyId UNIQUE;
```