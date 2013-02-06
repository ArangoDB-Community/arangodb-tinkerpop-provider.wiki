Gremlin Configuration
=====================

[Gremlin](http://gremlin.tinkerpop.com) is a domain specific language for traversing property graphs. Gremlin makes use of Pipes to perform complex graph traversals. This language has application in the areas of graph query, analysis, and manipulation.

To deploy:

* Build with `mvn clean install`
* Copy the `target/blueprints-arangodb-graph-x.y.z-jar-with-dependencies.jar` and to the `GREMLIN_HOME/lib` directory.
* Start ArangoDB
* Start Gremlin (see [Getting Started](https://github.com/tinkerpop/gremlin/wiki/Getting-Started))

```
abrandt:~/gremlin-groovy-2.2.0> bin/gremlin.sh 

         \,,,/
         (o o)
-----oOOo-(_)-oOOo-----
gremlin> import com.tinkerpop.blueprints.impls.arangodb.*
==>import com.tinkerpop.gremlin.*
...
==>import com.tinkerpop.pipes.util.structures.*
==>import com.tinkerpop.gremlin.Tokens.T
==>import com.tinkerpop.gremlin.groovy.*
==>import com.tinkerpop.blueprints.impls.arangodb.*

gremlin> g = ArangoDBGraphFactory.createArangoDBGraph(); 
==>arangodbgraph[{"_id":"_graphs\/factory_graph","_rev":"166317858","_key":"factory_graph","vertices":"factory_vertices","edges":"factory_edges"}]
gremlin> 
```
