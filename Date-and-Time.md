### Duration Units

The duration units are: ns, µs, ms, s, m, h, d, w, y
There isn't any duration unit for months, because a month can be a variable length. So instead you could use 4w or 31d or something like that. The same goes for years y, but because it's relatively the same each year, we added it in for simple calculations.
```sql
SELECT math::sum(amount) AS balance FROM payment WHERE userID=$userID AND date < (time::now() - 4w) GROUP BY amount
```