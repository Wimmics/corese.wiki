<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [First Program with Corese (command-line)](#first-program-with-corese-command-line)
  - [Creation of the maven Tutorial project](#creation-of-the-maven-tutorial-project)
  - [Maven Configuration](#maven-configuration)
    - [Additions to the pom.xml](#additions-to-the-pomxml)
      - [Repository Addition](#repository-addition)
      - [Addition of Assembly Plugin](#addition-of-assembly-plugin)
  - [Edit the file coreseTutorial/src/main/java/fr/inria/coreseTutorial/App.java](#edit-the-file-coresetutorialsrcmainjavafrinriacoresetutorialappjava)
  - [Build the project](#build-the-project)
  - [Run the project](#run-the-project)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# First Program with Corese (command-line)

The following example can be found in the ```SimpleMain``` example of the [[https://github.com/Wimmics/coreseLibTutorial]] project.

The example is built by following the steps:
  1. creation of a maven project skeleton;
  2. configuration of the build of the project;
  3. build the application
  4. run the application

## Creation of the maven Tutorial project

The following line creates a basic maven project.

> ```bash
mvn archetype:generate -DgroupId=fr.inria.coreseTutorial -DartifactId=coreseTutorial -DarchetypeArtifactId=maven-archetype-quickstart```

In what follows, ```$TUTORIAL_ROOT``` stands for the directory where the project skeleton has been created. 
For example, in a Unix environment,  one could set this variable as follows: ```TUTORIAL_ROOT=$PWD/SimpleMain```

## Maven Configuration

### Additions to the pom.xml

In order to compile the project, the following additions are required to the file ```$TUTORIAL_ROOT/pom.xml```:
  1. a dependency to kgengine, to add the Corese engine to the application;
  2. the repository where this dependency can be found;
  3. a maven plugin building a jar including both the compiled application and its dependencies, in order to obtain an executable jar for the application. 
    
#### Dependency Addition
The following addition search for the module kgengine version 3.2.0 on the maven Central repository.
```xml 
<?xml version="1.0" encoding="UTF-8"?>
<project ...>
...
    <dependencies>
        <dependency>
            <groupId>fr.inria.wimmics</groupId>
            <artifactId>kgtool</artifactId>
            <version>3.2.0</version>
        </dependency>
    </dependencies>
...
</project>
```

#### Repository Addition
The following lines add the i3s public repository in order to find the Corese dependencies. 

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

#### Addition of Assembly Plugin
The following lines creates a jar including all dependencies at package stage. It defines also the main class that will be called by default in the jar.

```xml
<build>
...
    <plugins>
        ...
        <plugin>
        <artifactId>maven-assembly-plugin</artifactId>
        <version>2.6</version>
        <configuration>
          <descriptorRefs>
            <descriptorRef>jar-with-dependencies</descriptorRef>
          </descriptorRefs>
          <archive>
              <manifest>
                  <mainClass>fr.inria.coreseTutorial.App</mainClass>
              </manifest>
          </archive>
        </configuration>
        <executions>
          <execution>
            <id>make-assembly</id> <!-- this is used for inheritance merges -->
            <phase>package</phase> <!-- bind to the packaging phase -->
            <goals>
              <goal>single</goal>
            </goals>
          </execution>
        </executions>
      </plugin>
      ...
    </plugins>
...
</build>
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

## Build the project

In ```TUTORIAL_ROOT```, run ```mvn install```.

## Run the project

In ```TUTORIAL_ROOT```:
  1. download the file ```http://corese.inria.fr/data/tutorial/human1.rdf```.
  2. run ```java -jar target/coreseTutorial-1.0-SNAPSHOT-jar-with-dependencies.jar```.

You should obtain the list of all the triples contained in the ```human1.rdf``` file.