Os rezultados busca por pontos, através da função [grid_ibge.search_xyL()](https://github.com/osm-codes/BR_IBGE/blob/main/src/step4_prepareGridLibs.sql#L180), precisa ser reprodutível... Temos duas estratégias de teste para isso:

Testes de consistência e visualização:

1. O "ponto de referência definidor da célula" pode ser submetido a uma busca, de modo que o resultado precisa ser a própria célula. Esse teste  pode ter eventuais problemas porque não nos preocupamos em calibrar a borda da célula como ponto da célula.

2. Pontos de interesse bem conhecidos, presentes na Wikidata por exemplo, estão necessariamente **contidos em uma célula IBGE**. Olhando a célula e o ponto no QGIS eles precisam ser visualizados conforme esperado.

Testes de "bate" com a célula original do shapfile.

1. ..

2. ..
 
-----

Talvez tenhamos de mudar a estratégia da "busca por ponto central" para "busca por ponto de referência", desde que excluindo nível 6.

----

## Teste com shapefle

```sql
CREATE VIEW vw_grade_all AS
 SELECT  * FROM grade_id04
 UNION ALL SELECT  * FROM grade_id13
 UNION ALL SELECT  * FROM grade_id14
 UNION ALL SELECT  * FROM grade_id15
 UNION ALL SELECT  * FROM grade_id23
 UNION ALL SELECT  * FROM grade_id24
 UNION ALL SELECT  * FROM grade_id25
 UNION ALL SELECT  * FROM grade_id26
 UNION ALL SELECT  * FROM grade_id27
 UNION ALL SELECT  * FROM grade_id33
 UNION ALL SELECT  * FROM grade_id34
 UNION ALL SELECT  * FROM grade_id35
 UNION ALL SELECT  * FROM grade_id36
 UNION ALL SELECT  * FROM grade_id37
 UNION ALL SELECT  * FROM grade_id39
 UNION ALL SELECT  * FROM grade_id42
;
---

CREATE FUNCTION geouri_to_albers(geoURI text) RETURNS geometry AS $f$
    SELECT ST_Transform( ST_SetSRID( ST_MakePoint(p[2]::float,p[1]::float),4326), 952019 )
    FROM ( SELECT regexp_match(geoURI,'^geo:([+\-]?\d+\.?\d*),([+\-]?\d+\.?\d*)(?:;.+)?$') ) t1(p)
$f$ LANGUAGE SQL IMMUTABLE;

CREATE FUNCTION geouri_to_xypoint(geoURI text) RETURNS int[] AS $f$
  SELECT array[round(ST_X(geom))::int, round(ST_Y(geom))::int]
  FROM (SELECT geouri_to_albers(geoURI) ) t(geom)
$f$ LANGUAGE SQL IMMUTABLE;

CREATE FUNCTION geouri_to_albers(geoURI text) RETURNS text[] AS $f$
  SELECT array[geoURI, g.id_unico, g.quadrante]
  FROM vw_grade_all g, (
    SELECT ST_Transform( ST_SetSRID( ST_MakePoint(p[2]::float,p[1]::float),4326), 952019 ) as pt_geom
    FROM ( SELECT regexp_match(geoURI,'^geo:([+\-]?\d+\.?\d*),([+\-]?\d+\.?\d*)(?:;.+)?$') ) t1(p)
  ) t2 
  WHERE g.geom && t2.pt_geom
  LIMIT 1
$f$ LANGUAGE SQL IMMUTABLE;

CREATE FUNCTION grade_all_search(geoURI text) RETURNS text[] AS $f$
  SELECT array[geoURI, g.id_unico, g.quadrante]
  FROM vw_grade_all g, (
    SELECT ST_Transform( ST_SetSRID( ST_MakePoint(p[2]::float,p[1]::float),4326), 952019 ) as pt_geom
    FROM ( SELECT regexp_match(geoURI,'^geo:([+\-]?\d+\.?\d*),([+\-]?\d+\.?\d*)(?:;.+)?$') ) t1(p)
  ) t2 
  WHERE g.geom && t2.pt_geom
  LIMIT 1
$f$ LANGUAGE SQL IMMUTABLE;

select grade_all_search('geo:-9.97544,-67.83122');
select grade_all_search('geo:-3.130278,-60.023333');
select grade_all_search('geo:3.86139,-51.79611');
select grade_all_search('geo:3.8569,-51.82561');
select grade_all_search('geo:-13.002025,-38.532972');
select grade_all_search('geo:-3.807267,-38.522481');
select grade_all_search('geo:-15.799717,-47.864131');
select grade_all_search('geo:-20.292149,-40.28804');
select grade_all_search('geo:-2.529028,-44.302476');
select grade_all_search('geo:-15.603056,-56.120556');
select grade_all_search('geo:-1.43056,-48.4569');
select grade_all_search('geo:-3.854722,-32.428333');
select grade_all_search('geo:-25.5925,-54.593056');
select grade_all_search('geo:-22.952331,-43.210369');
select grade_all_search('geo:-5.756389,-35.194722');
select grade_all_search('geo:2.84139,-60.69222');
select grade_all_search('geo:5.20194,-60.7369');
select grade_all_search('geo:-33.7417,-53.3736');
select grade_all_search('geo:-29.78333,-57.03694');
select grade_all_search('geo:-23.550385,-46.633956');
```

