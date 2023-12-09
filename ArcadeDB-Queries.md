
```sql
SELECT FROM Scientist WHERE @this.values().asString() ILIKE '%Physics%'
```
### Geo query
Point, Rectangles, Circles, LineStrings and Polygons are already in the codebase https://github.com/ArcadeData/arcadedb/pull/797. There are also a couple of functions: isWithin() and intersectsWith(). Example:  
```sql
select polygon( [ [10,10], [20,10], [20,20], [10,20], [10,10] ] ).intersectsWith( rectangle(10,10,20,20) ) as intersectsWith 
```
You can also build polygons with points:  
```sql
select polygon( [ point(10,10), point(20,10), point(20,20), point(10,20), point(10,10) ] ) as polygon 
```
To filter all the coordinates (as points - x/y pairs) from the type geopoints you can se the LET to define the area and then use isWithin() in the WHERE condition. Example:  
```sql
select from geopoints  
let area = polygon( [ point(10,10), point(20,10), point(20,20), point(10,20), point(10,10) ] ) 
where coordinates.isWithin(.$area ) 
```
### Expand a property 
```sql
SELECT *, Author:{*} AS Author FROM Book 
```
## Features
Permissions for buckets
Set type

## Questions
Q. Best Bucket Selection Strategy?
A. Partitioned data on one or more properties.
```sql
CREATE INDEX ON Brand (name) unique
ALTER TYPE Brand BucketSelectionStrategy 'partitioned(name)'
```

Q. How to make sure that records are not stored in a specialized bucket like order-Aug-2023 when using partitioned strategy?

Q. What is @version?
A. Records are stored in pages. Each page has its own version number, which increments on each update. At creation the page version is zero. In optimistic transactions, ArcadeDB checks the version in order to avoid conflicts at commit time.

Q. How we can write sql script in javascript?

Q. When to use Document and Vertex


