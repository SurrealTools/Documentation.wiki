The ArcadeDB ruby interface works partially as an orm. I was very surprised, that returning just the RID in the primary query and subsequently loading the data using select from @rid was much faster (10-30x)  then returning the hole data as response of the primary query. That demonstrated, how efficient parallel querying in ArcadeDB is. But avoiding the transmission of Lists and Maps is even faster using only the primary query.  The embedded Content is limited to 150 document-records with 5 numerical properties and a date-field, but usually smaller then 100 records.  I guess  the performance-degration is mainly due to latency of the http-json-api. The feature to embed documents keeps the database clean. I love its simplicity and am happy to get a fast response now, that scales, too.




### Types vs. Buckets in Queries
The combination of types and buckets is very powerful and has a number of use cases. In most case, you can work with types and you will be fine. But if you are able to split your database into multiple buckets, you could address a specific bucket based instead of the entire type. By wisely using the buckets to divide your database in a way that help you with the retrieval means zero or less use of indexes. Indexes slow down insertion and take space on disk and RAM. In most cases you need indexes to speed up your queries, but in some use cases you could totally or partially avoid using indexes and still having good performance on queries.

**One bucket per period**

Consider an example where you create a type Invoice, with one bucket per year. Invoice_2015 and Invoice_2016. You can query all invoices using the type as a target with the [SELECT](https://docs.arcadedb.com/#SQL-Select) statement.
```sql
SELECT FROM Invoice
```
In addition to this, you can filter the result set by the year. The type Invoice includes a year field, you can filter it through the [WHERE](https://docs.arcadedb.com/#Filtering) clause.
```sql
SELECT FROM Invoice WHERE year = 2016
```
You can also query specific records from a single bucket. By splitting the type Invoice across multiple buckets, (that is, one per year in our example), you can optimize the query by narrowing the potential result set.
```sql
SELECT FROM BUCKET:Invoice_2016
```
By using the explicit bucket instead of the logical type, this query runs significantly faster, because ArcadeDB can narrow the search to the targeted bucket. No index is needed on the year, because all the invoices for year 2016 will be stored in the bucket Invoice_2016 by the application.

### Search in all fields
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
* Permissions for buckets
* Set type
* Create user and permissions groups with SQL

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

Q. When to use Document and Vertex?

Q. How to create bidirectional edges?

A. ******Inverse Relationships******
In ArcadeDB, all edges in the graph model are bidirectional. This differs from the document model, where relationships are always unidirectional, requiring the developer to maintain data integrity. In addition, ArcadeDB automatically maintains the consistency of all bidirectional relationships.
****Edge Constraints****
ArcadeDB supports edge constraints, which means limiting the admissible vertex types that can be connected by an edge type. To this end the implicit metadata properties @in and @out need to be made explicit by creating them. For example, for an edge type HasParts that is supposed to connect only from vertices of type Product to vertices of type Component, this can be schemed by:
```sql
CREATE EDGE TYPE HasParts;
CREATE PROPERTY HasParts.`@out` link OF Product;
CREATE PROPERTY HasParts.`@in` link OF Component;
```

Q. Do edges get automatically cleaned up or do I need to be deleting those when I delete the vertexes?  I have 152860 corruptedRecords and 156281 invalidLinks when I run check database from the console?

A. If you have bidirectional edges (suggested in 99% of the cases), it's all automatic
with unidirectional edges, it's up to you to clean up. Even if you never traverse from the other side, having bidirectional edges simplifies the development at the cost of a little more space on disk + ram and a little slow down in insertion/update.



