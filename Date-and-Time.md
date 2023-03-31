### Duration Units

The duration units are: ns, µs, ms, s, m, h, d, w, y
There isn't any duration unit for months, because a month can be a variable length. So instead you could use 4w or 31d or something like that. The same goes for years y, but because it's relatively the same each year, we added it in for simple calculations.

largest time unit is years. It doesn't support months. So you can specify it in y (years), w (weeks), d (days), h (hours), m (minutes), s (seconds), ms (milliseconds), µs (microseconds), ns (nanoseconds). The largest possible duration is 584,942,417,355y3w5d7h15s.
```sql
SELECT math::sum(amount) AS balance FROM payment WHERE userID=$userID AND date < (time::now() - 4w) GROUP BY amount
```
### Generate a time from values
```sql
SELECT * FROM time::format("2021-11-01T08:30:17+00:00", "%Y-%m-%d");
-- "2021-11-01"
```
### Calculate age from date of birth

```sql
DEFINE FIELD dob ON user TYPE datetime
DEFINE FIELD age ON user VALUE (duration::years(time::now() - dob))
--- Future value
DEFINE FIELD age ON test TYPE any VALUE <future> { duration::years(time::now() - dob) }

create user set dob = <datetime>"1987-09-12"
```
### Add durations to timestamps
```sql
RETURN time::now() + 3d;
-- or
RETURN time::now() + 1h30m;
```
