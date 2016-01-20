# How to launch corese as a server from source code:
* [[install|corese-install]] and [[compile|corese-build]] the code.
* launch the server:

    `java -jar ./kgserver/target/corese-server-*-jar-with-dependencies.jar`

## Launch options

### Load datasets
The `-l` parameter allows to load datasets in the server at startup.

    java -jar target/corese-server-3.1.4-SNAPSHOT-jar-with-dependencies.jar  -l file1_path\;file2_path

Be careful to escape the ";" between several datasets.
## HTML interface
By default, the server provides a HTML interface that can be accessed at http://localhost:8080 

## SPARQL endpoint

## STTL endpoint

# Functionalities of the server

## Provides a SPARQL endpoint

It can be tested in a browser by opening a URL :

  http://



# How to configure the server?

* port number:

# How to launch several instances?