Define geometries in SQL as part of a schema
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