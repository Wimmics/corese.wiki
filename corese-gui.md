<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Launch the GUI](#launch-the-gui)
  - [Description of the GUI](#description-of-the-gui)
    - [System Tab](#system-tab)
    - [Query Tabs](#query-tabs)
- [Tutorial on the GUI Usage](#tutorial-on-the-gui-usage)
  - [Load Data](#load-data)
    - [Prerequisite: Download the Data](#prerequisite-download-the-data)
    - [Load the Data in Corese:](#load-the-data-in-corese)
    - [Select All the Triples](#select-all-the-triples)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Launch the GUI

To launch the Corese GUI:
* [[install|corese-install]] and [[compile|corese-build]] the code;
* Launch the GUI:
    
       `java -jar ${CORESE_ROOT}/kggui/target/corese-*-jar-with-dependencies.jar`

You obtain the following window:

![Corese GUI](https://github.com/Wimmics/corese/wiki/Tutorial/coreseGUI_1.png)

## Description of the GUI
The Corese GUI is made of:
* a single "System" tab, that gives the state of Corese;
* various "Query" tabs where the user can interact through SPARQL queries with the data loaded in Corese.

### System Tab
When launching the application, the tab "System" is displayed and active. 
This tab:

1. lists the files loaded inside the Corese engine in its upper part;
2. displays the log of events in the lower part.

The following picture displays an example of System tab after loading some data.

![System Tab](https://github.com/Wimmics/corese/wiki/Tutorial/coreseGUI_systemTab.png)

Note that the System tab is global to all the query tabs and cannot be closed.


### Query Tabs


# Tutorial on the GUI Usage

This tutorial is based on the [[Corese Server Tutorial|http://corese.inria.fr/srv/tutorial/rdf]]. 
Its purpose is **not** to teach SPARQL. If you intend to learn SPARQL, please refer to the [[Corese Server Tutorial|http://corese.inria.fr/srv/tutorial/rdf]]. 

The purpose of this tutorial is to give an overview of how to use the Corese console.

## Load Data

### Prerequisite: Download the Data 
The three following files have to be downloaded first:
* [human1](../wiki/Tutorial/human1.rdf)
* [human2](../wiki/Tutorial/human2.rdf)
* [pragma](../wiki/Tutorial/pragma.ttl)

### Load the Data in Corese:
* In the Corese GUI, open the menu "File/Load RDFS/OWL", then choose the [human1](../Tutorial/human1.rdf) file. Repeat the operation for the [human2](../Tutorial/human2.rdf) file.
* Use the "File/Load Rule" menu to load the [pragma](../Tutorial/pragma.ttl) file.

### Select All the Triples
In order to select all the triples of the graph:
* open a new Query tab by clicking the "+" button next to "System";
* enter the following SPARQL request in the upper panel;
* click on "Query" button;

You should obtain the following GUI:

![Select All Query](https://github.com/Wimmics/corese/wiki/Tutorial/coreseGUI_selectAll.png)

The lower panel allows four representations of the results of a query:
* the Graph tab displays:
  * a graph if the request is a CONSTRUCT or DESCRIBE (see [picture][corese_construct]); 
  * a tree when results are contained in an array, as with a SELECT.
* the [XML tab][corese_XMLTab] gives express the results as a RDF/XML file;
* the [Table tab][corese_tableTab] contains the data returned as a spreadsheet where each column stands for one variable of the SELECT part of the request.

[corese_construct]: https://github.com/Wimmics/corese/wiki/Tutorial/coreseGUI_construct.png
[corese_XMLTab]: https://github.com/Wimmics/corese/wiki/Tutorial/coreseGUI_XMLTab.png
[corese_tableTab]: https://github.com/Wimmics/corese/wiki/Tutorial/coreseGUI_TableTab.png
