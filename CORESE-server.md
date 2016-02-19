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

The Corese server provides several functionalities available through a REST API:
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

A documentation listing all the REST methods can be generated with [[enunciate|https://github.com/stoicflame/enunciate/wiki]], and can be found at kgserver/src/main/webapp/docs/apidocs/index.html .

## SPARQL endpoint

| path | methods| 
| /sparql/update| | 
| /sparql| | 
| /sparql/d3||  
| /sparql/draw||  
| /sparql/debug| | 
| /sparql/reset| | 
| /sparql/load | | 