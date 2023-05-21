### Geo Fields
Define geometries in SQL as part of a schema. Geometry Points in SurrealDB are specified using longitude and then latitude  (lng, lat) 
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
### Query between two points
```sql 
LET $me = (-0.118092, 51.509865);
SELECT * FROM restaurant WHERE geo::distance(location, $me) < 1000; -- location is less than 1km away
```
### type::point() function
1. The type::point() function expects 2 arguments (both floats).
2. If you pass 1 argument, then it returns a NULL value.
3. If you pass 2 arguments, then it converts each of them into a <float>.
4. When converting null to a <float> it is 0.0.

### Distance Between two points
```sql
let $p1 = (select geo.coordinates from point:1 LIMIT 1); -- we only want 1 result
let $p2 = (select geo.coordinates from point:2 LIMIT 1); -- we only want 1 result
RETURN geo::distance($p1, $p2);
```
