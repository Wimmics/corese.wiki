<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [What is the Corese server?](#what-is-the-corese-server)
- [How to launch corese as a server from source code:](#how-to-launch-corese-as-a-server-from-source-code)
  - [Launch options](#launch-options)
    - [General Purpose Switches](#general-purpose-switches)
    - [Triple Store Management](#triple-store-management)
    - [SSL Access Management](#ssl-access-management)
    - [Entailments Activation](#entailments-activation)
    - [Load datasets at startup](#load-datasets-at-startup)
  - [HTML interface](#html-interface)
  - [SPARQL endpoint](#sparql-endpoint)
  - [STTL endpoint](#sttl-endpoint)
- [Functionalities of the server](#functionalities-of-the-server)
  - [Provides a SPARQL endpoint](#provides-a-sparql-endpoint)
- [How to configure the server?](#how-to-configure-the-server)
- [How to launch several instances?](#how-to-launch-several-instances)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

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

### General Purpose Switches

| switch  |meaning   |
|---------|----------|
| -h      | Display all the switches  |
| -p, --port <numport> | Use the port *numport* instead of 8080 | 
| -v,--version | Print the version information and exit. |
| -lp,--profile       | load profile data |
| -pp,--profile <arg> | local profile |


### Triple Store Management
| switch  |meaning   |
|---------|----------|
| -l,--load filename[;filename]     | load in the triple store the data contained by the files or the directories listed. |

### SSL Access Management

| switch  |meaning   |
|---------|----------|
|-ssl                    | enable ssl connection |
|-pssl,--pssl <numport>  | port of ssl connection |
|-jks,--keystore <arg>   | java key store name (../keystore/xxx) |
|-pwd,--password <arg>   | java key store password (key, store, trust store) |

### Entailments Activation

| switch  |meaning   |
|---------|----------|
| -e,--entailments  | enable RDFS entailments  |
| -o,--owlrl        | enable OWL RL entailments|

Parameters for the server can be obtained with the `-h` parameter:


### Load datasets at startup
The `-l` parameter allows to load datasets in the server at startup.

    java -jar target/corese-server-3.1.4-SNAPSHOT-jar-with-dependencies.jar  -l file1_path\;file2_path

Be careful to escape the ";" between several datasets.
## HTML interface
By default, the server provides a HTML interface that can be accessed at http://localhost:8080 

# Web Services

Documentation obtained with [[enunciate|https://github.com/stoicflame/enunciate/wiki]]
| name	| path	| methods | 	description |
DqpRestAPI	
/dqp/configureDatasources
/dqp/sparqlprov
/dqp/reset
/dqp/sparql
/dqp/getCost
/dqp/testDatasources
POST
GET
POST
GET
GET
POST
REST API to expose main features of the KGRAM-DQP federation engine.
LdpRequestAPI	
/ldp/upload
/ldp/{path}
/ldp
OPTIONS, POST
GET, HEAD, OPTIONS
GET
A simple version of Linked Data Platform 1.0 (LDP) Server, according to W3C recommendation (WD 11 March 2014) http://www.w3.org/TR/ldp/ it supports to add triples as resources and return rdf resources by request-uri in text/turtle format HTTP methods @GET @HEAD @OPTIONS @POST have been implemented. default base url: http://localhost:8080/kgram/ldp
Processor	
/process/{serv}
GET, POST
SDK	
/sdk
GET, POST
SPARQLRestAPI	
/sparql/update
/sparql
/sparql/d3
/sparql/draw
/sparql/debug
/sparql/reset
/sparql/load
POST
GET, HEAD, POST
GET
GET
GET
POST
POST
KGRAM SPARQL endpoint exposed as a rest web service. The engine can be remotely initialized, populated with an RDF file, and queried through SPARQL requests.
SPIN	
/spin/tosparql
/spin/tospin
GET, POST
GET, POST
SrvWrapper	
/srv/{path/tospin|spin/tosparql|sdk|tutorial/.*|process/.*}
GET, POST
Redirect.java
Transformer	
/template
GET, POST
SPARQL endpoint eval query and/or apply transformation (on query result) and return HTML
Tutorial	
/tutorial/{serv}
GET, POST
SPARQL endpoint apply transformation (like Transformer) Each service manage it's own TripleStore TripleStore content is defined by server in profile.ttl