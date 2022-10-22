### Q and A
**Is there any way to implement a time trigger in SurrealDB? Say, for example, I want to trigger some HTTP request on a certain date and time?**

```sql
DEFINE EVENT ON TABLE timingEvents WHEN eventTime > time::now() THEN (...)
```