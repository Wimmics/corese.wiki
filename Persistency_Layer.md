* Corese by default use a storage in memory. It can be changed by using the following environment variable definition 
`-Dfr.inria.corese.factory=fr.inria.corese.tinkerpop.Factory`.
* fr.inria.corese.tinkerpop.Factory defines a factory allowing corese to use a graph database as a triple store.
* To define the location of the database: `-Dfr.inria.corese.tinkerpop.dbinput=_database_path_`