# Mapping RDF vers base neo4j

Un arc `s-[p|g]->o` en rdf se traduit par 3 noeuds et 3 arcs:
* noeud `s` 
* noeud `o`
* noeud I (comme indexé) contenant `s`, `p`, `g`, `o`.
* arc `s-[p|g]->o`
* arc `I-[subject]->s`
* arc `I-[object]->o`

# Pourquoi cette architecture ?

* Le noeud `I` sert à retrouver rapidement les arcs existants dans la base, et donc plutôt destiné à Corese ;
* Les arcs `s-[p|g]->o` servent à exprimer sous forme de parcours de graphe.