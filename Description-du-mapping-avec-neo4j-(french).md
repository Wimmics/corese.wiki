
Un arc `s-[p|g]->o` en rdf se traduit par 3 noeuds et 3 arcs:
* noeud `s` 
* noeud `o`
* noeud I (comme indexé) contenant `s`, `p`, `g`, `o`.
* arc `s-[p|g]->o`
* arc `I-[subject]->s`
* arc `I-[object]->o`
