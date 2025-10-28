# Primeira Modelagem com Grafos usando o Cypher


CREATE (Diretor {DIRECT_IN: ""})<-[:_RELATED]-(Ator {ACTED_IN_DIREct: "", IN_GENRE: ""})-[:Atuou]->(n3 {``: ""})<-[:DIRIGIU]-(Diretor)-[:ATUOU]->(Ator)<-[:ASSISTIU]-(n3),
(User)-[:_RELATED]->()-[:Assistiu]->(Genero {TERROR: "", `AÇÃO`: "", COMEDIA: "", DESENHO: ""})-[:TIPO]->(n3),
(User)-[:_RELATED]->()-[:Assistiu]->(Genero)
