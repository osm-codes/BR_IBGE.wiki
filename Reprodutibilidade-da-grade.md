Os rezultados busca por pontos, através da função [grid_ibge.search_xyL()](https://github.com/osm-codes/BR_IBGE/blob/main/src/step4_prepareGridLibs.sql#L180), precisa ser reprodutível... Temos duas estratégias de teste para isso:

Testes de consistência e visualização:

1. O "ponto de referência definidor da célula" pode ser submetido a uma busca, de modo que o resultado precisa ser a própria célula. Esse teste  pode ter eventuais problemas porque não nos preocupamos em calibrar a borda da célula como ponto da célula.

2. Pontos de interesse bem conhecidos, presentes na Wikidata por exemplo, estão necessariamente **contidos em uma célula IBGE**. Olhando a célula e o ponto no QGIS eles precisam ser visualizados conforme esperado.

Testes de "bate" com a célula original do shapfile.

1. ..

2. ..
 
-----

Talvez tenhamos de mudar a estratégia da "busca por ponto central" para "busca por ponto de referência", desde que excluindo nível 6.


