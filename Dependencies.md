

# corese-core dependencies for compile and runtime
## Internal dependencies
 corese-core -> compiler -> sparql -> kgram

## Dependencies of compiler, kgram, and kgram 
These modules depend only of slf4j-api

## Dependencies of corese-core for compilation 
| group Id                    | Artifact Id    | Current Version | Possible updates | Purpose | 
| --------------------------- | -------------- | --------------- | ---------------- | ------- |
|fr.com.hp.hpl.jena.rdf.arp   |  arp	       | 2.2.b           |                  ||
|org.openrdf.sesame	      | sesame-rio-api | 4.1.1           | 4.1.2            |parser interface of rdf files |
|commons-lang	              | commons-lang   | 2.4             | 2.5              |
|com.github.jsonld-java       | jsonld-java    | 0.3             | 0.4              | reader for jsonld rdf data | 
|org.semarglproject	      | semargl-rdfa   | 0.6.1           | 0.7              | rdfa |
|xml-apis	              | xml-apis       | 1.4.01          | **2.0**          |
|org.glassfish.jersey.inject  |	jersey-hk2     | 2.26            | 2.27             |
 


## Dependencies of corese-core at runtime
| group Id                    | Artifact Id      | Current Version | Possible updates | Purpose | 
| --------------------------- | --------------   | --------------- | ---------------- | ------- |
|xerces	                      | xercesImpl       | 2.11.0          |                  ||
|org.openrdf.sesame	      | sesame-rio-nquads| 4.1.1           | 4.1.2            |parser for nquad files |
|org.apache.logging.log4j     |	log4j-slf4j-impl | 2.11.0          |                  | connector to log4j2 for slf4j |

# corese-gui dependencies for compile and runtime

| group Id                    | Artifact Id      | Current Version | Possible updates | Purpose/note | 
| --------------------------- | --------------   | --------------- | ---------------- | ------- |
|org.graphstream	      | gs-ui	         | 1.2             | 1.3              | graph diagram for construct requests |
| org.apache.logging.log4j    | log4j-core       | 2.11.0          |                  | **no slf4j-log4j connection** |
|fr.inria.corese              |	corese-core      | ${version}      |	              | |

# corese-server dependencies for compile and runtime

Depends on corese-core.
| group Id                    | Artifact Id      | Current Version | Possible updates | Purpose/note | 
| --------------------------- | --------------   | --------------- | ---------------- | ------- |
| javax.activation	      | activation       |	1.1	   | 1.1-rev-1/1.1.1  | Javabeans. Should be inluded in JSE >= 6.0 |
| org.glassfish.metro         |	webservices-rt   |	2.1        | 2.2-b01, 2.2, **2.4**  | |
| commons-vfs                 |	commons-vfs	 | 1.0	           |	20030518103800 | very old (update to commons-vfs2 ?)|
| javax.servlet	              | servlet-api      | 	2.5	   | 3.0-alpha-1      | |	
| org.glassfish.jersey.containers |	jersey-container-jetty-servlet |	2.26 | 	2.27 | |
| org.glassfish.jersey.containers |	jersey-media-multipart |	2.26 | 	2.27 | |
| org.glassfish.jersey.containers |	jersey-hk2 |	2.26 | 	2.27 | |
| commons-io  |	commons-io |	2.2 |			2.3, **2.6** | |
| commons-cli |	commons-cli |	1.4 |			 | very old, but up-to-date. |


