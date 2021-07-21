
Os pontos de referência de nome id_unico do IBGE, nas grades 1KM e 200M, tem sua localização indicada abaixo.
 
![](assets/ibge_id04-poinAndBox2.png)

A ideia de deslocamento é para evidar confusão quando utilizadas conjuntamente.

Para entender melhor a direção dos eixos na representação usual das coordenadas XY Albers, 
![](assets/ibge_id04-poinAndBox3-XY.png)
 
Por fim, a grade de 5KM em diante (10KM, 50KM, etc.) seguem a referência no canto inferior esquerdo como 1KM. 
![](assets/ibge_id04-5km-union1.png)


```sql
DROP TABLE IF EXISTS grade_id04_pts;
CREATE TABLE grade_id04_pts AS
 SELECT gid, p[2]||'-'||p[3] AS nome,
        ST_SetSRID( ST_MakePoint(p[2],p[3]),952019) pt_center
 FROM (
  SELECT grid_ibge.name_to_gid(id_unico) as gid,
         grid_ibge.name_to_parts_normalized(id_unico) p,
         geom2 as geom
  FROM (SELECT *, st_transform(geom,952019) as geom2  FROM grade_id04 ) t1
 ) t2
 LIMIT 30000
;
DROP TABLE IF EXISTS grade_id04_5km;
CREATE TABLE grade_id04_5km AS
 SELECT gid, p[2]||'-'||p[3] AS pt, n,
        ST_SetSRID( ST_MakePoint(p[2],p[3]),952019) pt_geom,
        geom -- components geom
 FROM (
  SELECT grid_ibge.name_to_gid(nome_5km) as gid, n,
         grid_ibge.name_to_parts_normalized(nome_5km) p,
         geom
  FROM (
    SELECT nome_5km, COUNT(*) n,
           ST_UNion( ST_simplify(geom,0.00001) ) as geom
    FROM grade_id04
    GROUP BY nome_5km
  ) t1
 ) t2
;
```

