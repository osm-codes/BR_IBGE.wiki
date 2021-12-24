
Conferir se bate geometrias ST_SquareGrid com as da biblioteca

```sql
DROP table pgis_grid_500km;
create table pgis_grid_500km AS WITH grid AS (
  SELECT size, (ST_SquareGrid(size, ST_Transform(geom,952019))).*
  FROM countries, (SELECT 500000 as size) t0 WHERE iso_a2='BR'
) SELEcT ROW_NUMBER() OVER() as gid,
         (select array[round( (ST_X(g)-2700000.0)/size::float )::int, round( (ST_Y(g)-7350000.0)/size::float)::int ] FROM (SELECT st_centroid(geom) g) t2) AS xy,
         geom
  FROM grid
;
DROP table pgis_grid_100km;
create table pgis_grid_100km AS WITH grid AS (
  SELECT size, (ST_SquareGrid(size, ST_Transform(geom,952019))).*
  FROM countries, (SELECT 100000 as size) t0 WHERE iso_a2='BR'
) SELEcT ROW_NUMBER() OVER() as gid,
         (select array[round( (ST_X(g)-2700000.0)/size::float )::int, round( (ST_Y(g)-7350000.0)/size::float)::int ] FROM (SELECT st_centroid(geom) g) t2) AS xy,
         geom
  FROM grid
;
```
