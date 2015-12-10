# Hello SPARQL World with Corese (command-line)

## Creation of the maven Tutorial project
```
mvn archetype:generate -DgroupId=fr.inria.coreseTutorial -DartifactId=coreseTutorial -DarchetypeArtifactId=maven-archetype-quickstart
```

## Maven Configuration

### Additions to the pom.xml
    
#### Dependency Addition
```xml 
<dependencies>
    ...
    <dependency>
        <groupId>fr.inria.wimmics</groupId>
        <artifactId>kgengine</artifactId>
        <version>[3.0,4.0)</version> 
    </dependency>
    ...
</dependencies>
```

#### Repository Addition
```xml
<repositories>
...
  <repository>
    <id>releases</id>
    <name>I3S Maven Releases Repository</name>
    <url>http://nyx.unice.fr:9007/nexus/content/repositories/i3s-public</url>
  </repository>
...
</repositories>
```

## Edit the file coreseTutorial/src/main/java/fr/inria/coreseTutorial/App.java 

```java
package fr.inria.coreseTutorial;
import fr.inria.acacia.corese.exceptions.EngineException;
import fr.inria.edelweiss.kgram.core.Mappings;
import fr.inria.edelweiss.kgraph.core.Graph;
import fr.inria.edelweiss.kgraph.query.QueryProcess;
import fr.inria.edelweiss.kgtool.load.Load;
import fr.inria.edelweiss.kgtool.print.ResultFormat;
import fr.inria.edelweiss.kgtool.print.TripleFormat;
/**
 * Hello world!
 *
 */
public class App
{
    public static void main( String[] args ) throws EngineException
    {
                Graph graph = Graph.create();
                Load ld = Load.create(graph);
                ld.load("human_2007_09_11.rdf");
                QueryProcess exec = QueryProcess.create(graph);
                String query = "select * where {?x ?p ?y}";
                Mappings map = exec.query(query);
                ResultFormat f1 = ResultFormat.create(map);
                System.out.println(f1);
                TripleFormat f2 = TripleFormat.create(graph);
                System.out.println(f2);
    }
}
```