# Launch the GUI

To launch the Corese GUI:
* [[install|corese-install]] and [[compile|corese-build]] the code;
* Launch the GUI:
    
       `java -jar ${CORESE_ROOT}/kggui/target/corese-*-jar-with-dependencies.jar`

You obtain the following window:

![Corese GUI](https://github.com/Wimmics/corese/wiki/Tutorial/coreseGUI_1.png)

# Tutorial on the GUI Usage

This tutorial is based on the [[Corese Server Tutorial|http://corese.inria.fr/srv/tutorial/rdf]]. 

## Load Data

### Prerequisite: Download the Data 
The three following files have to be downloaded first:
* [[human1|https://github.com/Wimmics/corese/wiki/Tutorial/human1.rdf]]
* [[human2|https://github.com/Wimmics/corese/wiki/Tutorial/human2.rdf]]
* [[pragma|https://github.com/Wimmics/corese/wiki/Tutorial/pragma.ttl]]

### Load the Data in Corese:
* In the Corese GUI, open the menu "File/Load RDFS/OWL", then choose the [[human1|https://github.com/Wimmics/corese/wiki/Tutorial/human1.rdf]] file. Repeat the operation for the [[human2|https://github.com/Wimmics/corese/wiki/Tutorial/human2.rdf]] file.
* Use the "File/Load Rule" menu to load the [[pragma|https://github.com/Wimmics/corese/wiki/Tutorial/pragma.ttl]] file.