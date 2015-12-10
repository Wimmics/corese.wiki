# Hello SPARQL World with Corese (command-line)

## Creation of the maven Tutorial project
```
mvn archetype:generate -DgroupId=fr.inria.coreseTutorial -DartifactId=coreseTutorial -DarchetypeArtifactId=maven-archetype-quickstart
```

## Maven Configuration

### Addition to the pom.xml
    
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

## Addition to you ${HOME}/.m2/settings.xml

```xml
<server>
    <id>i3s-thirdparty</id>
</server>
<server>
    <id>i3s-releases</id>
</server>
<server>
    <id>i3s-snapshots</id>
    <username>i3s</username>
</server>
```