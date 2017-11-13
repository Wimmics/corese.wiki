# Requête sur `rdfs:label`

## Requête 
```sparql
@db <.../dbpedial_ttl>
select (count(*) as ?c) where {
  ?x rdfs:label ?l
}
```

## Comportement avec cypher
Il faut un serveur neo4j lancé. Par défaut, l'accès pour les clients se fait sur `localhost:7474`.

```
$ ./cypher-shell -u neo4j -p "..."
Connected to Neo4j 3.2.6 at bolt://localhost:7687 as user neo4j.
...
neo4j> match (n:rdf_edge {p_value: "http://www.w3.org/2000/01/rdf-schema#label"}) return count(n) limit 1; 
+----------+
| count(n) |
+----------+
| 3168487  |
+----------+

1 row available after 92924 ms, consumed after another 2 ms
```

