
```SQL
SELECT ST_Relate(t1.geom,t2.geom) as rel_type, count(*) n_pairs
FROM grade_id25 t1 inner JOIN grade_id04 t2
  ON t1.gid>t2.gid AND t1.geom && t2.geom AND st_intersects(t1.geom, t2.geom)
GROUP BY 1 ORDER BY 1;
```

rel_type  | n_pairs 
----------|--------
`212101212` |   2299
 `FF2F01212` | 128126
 `FF2F11212` | 128798

O primiero `2` indica interseção bidimensional dos interiores poligonais, portanto sobreposição de área.  Lendo o restante do código *rel_type* da esquerda para a direita (modelo [DE-9IM](https://en.wikipedia.org/wiki/DE-9IM)) o código  `212101212` temos as seguintes intersecções, com *I*=Interior; *B*=Boundary; *E*=Exterior:

<img src="https://render.githubusercontent.com/render/math?math={\displaystyle II=2,\,IB=1,\,IE=2,\,BI=1,\,BB=0,\,BE=1,\,EI=2,\,EB=1,\,EE=2} {\displaystyle II=2,\,IB=1,\,IE=2,\,BI=1,\,BB=0,\,BE=1,\,EI=2,\,EB=1,\,EE=2}">

A visualização no QGIS pode ser obtida com:

```sql
CREATE TABLE grade_id04_related212101212 AS
  SELECT t1.geom as geom1, t2.geom as geom2   
  FROM grade_id04 t1 inner JOIN grade_id04 t2
    ON t1.gid>t2.gid AND t1.geom && t2.geom AND ST_Relate(t1.geom,t2.geom)='212101212'
;
CREATE TABLE grade_id04_relatedFF2F11212 AS
  SELECT t1.geom as geom1, t2.geom as geom2   
  FROM grade_id04 t1 inner JOIN grade_id04 t2
    ON t1.gid>t2.gid AND t1.geom && t2.geom AND ST_Relate(t1.geom,t2.geom)='FF2F11212'
;
```

Os resultados mais curiosos são de `212101212`, ilustrados abaixo:

![](https://github.com/osm-codes/BR_IBGE/raw/main/assets/BR_IBGE-id04_related21210212.png)

Zoom numa interseção de áreas de célula:

![](https://github.com/osm-codes/BR_IBGE/raw/main/assets/BR_IBGE-id04_related21210212-zoom.png)
