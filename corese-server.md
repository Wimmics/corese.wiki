# What is the Corese server?

The corese server provides several functionalities available through a REST API:
* a SPARQL endpoint ;
* a STTL endpoint ;
* a SPIN endpoint ;
* a distributed query processor (DQP);
* a Linked Data Platform 1.0 server.

# How to launch corese as a server from source code:
* [[install|corese-install]] and [[compile|corese-build]] the code.
* launch the server:

    `java -jar ./kgserver/target/corese-server-*-jar-with-dependencies.jar`

## Launch options

|   |   |   |   |   |
|---|---|---|---|---|
|   |   |   |   |   |
|   |   |   |   |   |
|   |   |   |   |   |
Parameters for the server can be obtained with the `-h` parameter:

    $ java -jar target/corese-server-3.1.4-SNAPSHOT-jar-with-dependencies.jar  -h
    usage: kgserver [-e] [-h] [-jks <arg>] [-l <arg>] [-lp] [-o] [-p <arg>]
           [-pp <arg>] [-pssl <arg>] [-pwd <arg>] [-ssl] [-v]
    Once launched, the server can be managed through a web user interface,
    available at http://localhost:<PortNumber>
     -e,--entailments        enable RDFS entailments
     -h,--help               print this message
     -jks,--keystore <arg>   java key store name (../keystore/xxx)
     -l,--load <arg>         data file or directory to be loaded
     -lp,--profile           load profile data
     -o,--owlrl              enable OWL RL entailments
     -p,--port <arg>         specify the server port
     -pp,--profile <arg>     local profile
     -pssl,--pssl <arg>      port of ssl connection
     -pwd,--password <arg>   java key store password (key, store, trust store)
     -ssl,--ssl              enable ssl connection ?
     -v,--version            print the version information and exit`

### Load datasets at startup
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