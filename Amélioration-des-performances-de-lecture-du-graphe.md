# Temps de lecture avec /Users/edemairy/Developpement/RequetesOlivier/dbpedia/dbpedia.ttl:50000 /Users/edemairy/tmp/v2 nulldriver (uniquement le parsing, pas de génération de bd)



# Temps de lecture avec /Users/edemairy/Developpement/RequetesOlivier/dbpedia/dbpedia.ttl:50000 /Users/edemairy/tmp/v2 neo4j (uniquement le parsing, pas de génération de bd)
Modifications effectuées sur la branche `feature/demo_adt`.

* tag `f9b34b293587e3c89d7ff44dbcc16fcdb38ebfb7`
  * temps total : 551 440 ms
  * temps ...Neo4jDriver.createRelationShip : 464 939 ms (84,3%)
    * temps ...GdbDriver.createOrGetNode : 230,056 ms (41,7%)
      * getNode : 30,5%
    * temps hasNext : 16,5%
    * addVertex : 14,8% 
    * addEdge : 7,6%
* tag `f9...` + 2 lignes déplacées dans createRelationship
  * temps total : 652 974 ms
  * temps ...Neo4jDriver.createRelationShip : 569 468 ms (87,2%)
    * temps ...GdbDriver.createOrGetNode : 272 675 ms (42,3%)
      * getNode : 30,3%
    * temps hasNext : 17,7%
    * addVertex : 15,9% 
    * addEdge : 7,9%
* tag `d0538d9978927a295fbe4565a836d2db8e05a3c1`
  * temps total : 441 576 ms
  * temps ...Neo4jDriver.createRelationShip : 354 759 ms (80,1%)
    * temps ...GdbDriver.createOrGetNode : 272 675 ms (51,9%)
      * getNode : 38,2%
    * temps hasNext : 0% (normal, il n'existe plus)
    * addVertex : 18,3% 
    * addEdge : 9,4%