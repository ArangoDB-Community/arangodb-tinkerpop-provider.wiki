Gremlin Configuration
=====================

[Gremlin](http://gremlin.tinkerpop.com) is a domain specific language for traversing property graphs. Gremlin makes use of Pipes to perform complex graph traversals. This language has application in the areas of graph query, analysis, and manipulation.

To deploy:

* Build with `mvn clean install`
* Copy the `target/blueprints-arangodb-graph-x.y.z-jar-with-dependencies.jar` and to the `GREMLIN_HOME/lib` directory.
* Start ArangoDB
* Start Gremlin (see [Getting Started](https://github.com/tinkerpop/gremlin/wiki/Getting-Started))
* Import ArangoDB graph module

```
abrandt:~/gremlin-2.5.0/gremlin-groovy> cp blueprints-arangodb-graph-1.0.9-jar-with-dependencies.jar ./target/gremlin-groovy-2.5.0-standalone/lib

abrandt:~/gremlin-2.5.0/gremlin-groovy> bin/gremlin.sh 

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
gremlin> // load example graph
gremlin> g = ArangoDBGraphFactory.createArangoDBGraph(); 
==>arangodbgraph[{"_id":"_graphs\/factory_graph","_rev":"166317858","_key":"factory_graph","vertices":"factory_vertices","edges":"factory_edges"}]
==>class com.tinkerpop.blueprints.impls.arangodb.ArangoDBGraph
gremlin>
gremlin> // lets look at all the vertices
gremlin> g.V
==>v[3]
==>v[1]
==>v[5]
==>v[2]
==>v[6]
==>v[4]
gremlin>
gremlin> // lets look at all the names of those vertices
gremlin> g.V.name
==>lop
==>marko
==>ripple
==>vadas
==>peter
==>josh
gremlin>
gremlin> //lets look at all the properties of those vertices
gremlin> g.V.map
==>{name=lop, lang=java}
==>{age=29, name=marko}
==>{name=ripple, lang=java}
==>{age=27, name=vadas}
==>{age=35, name=peter}
==>{age=32, name=josh}
gremlin>
gremlin> // lets look at all the edges
gremlin> g.E
==>e[7][1-knows->2]
==>e[12][6-created->3]
==>e[8][1-knows->4]
==>e[10][4-created->5]
==>e[11][4-created->3]
==>e[9][1-created->3]
gremlin>
gremlin> v = g.v(1)
==>v[1]
gremlin> v.name + ' is ' + v.age + ' years old.'
==>marko is 29 years old.
gremlin>
gremlin> // lets do a traversal from the '1' marko vertex to the adjacent outgoing vertices.
gremlin> v.out
==>v[2]
==>v[4]
==>v[3]
gremlin>
gremlin> // lets only take 'knows' labeled edges
gremlin> v.out('knows')
==>v[2]
==>v[4]
gremlin>
gremlin> // lets do a traversal from the '1' marko vertex to its outgoing edges.
gremlin> // in the property graph world, edges are first class citizens that can be traversed to.
gremlin> v.outE
==>e[7][1-knows->2]
==>e[8][1-knows->4]
==>e[9][1-created->3]
gremlin>
gremlin> v.outE('knows')
==>e[7][1-knows->2]
==>e[8][1-knows->4]
gremlin>
gremlin> // what are the weight values on all outgoing edges
gremlin> v.outE.weight
==>0.5
==>1
==>0.4
gremlin>
gremlin> // lets only traverse to the head vertices of those edges
gremlin> // that have a weight that is less than 1.0
gremlin> v.outE.has('weight', T.lt, 1.0f).inV
==>v[2]
==>v[3]
gremlin>
gremlin> // lets do the same, but with a more general "filter closure"
gremlin> v.outE.filter{it.weight < 1.0}.inV
==>v[2]
==>v[3]
gremlin>
gremlin> // lets get the property maps of these vertices.
gremlin> v.outE.filter{it.weight < 1.0}.inV.map
==>{age=27, name=vadas}
==>{name=lop, lang=java}
gremlin>
gremlin> // lets traverse to marko's 30+ year old friends' created projects
gremlin> v.out('knows').filter{it.age > 30}.out('created').name
==>ripple
==>lop
gremlin>
```
Create or get a Graph ('_system' database):
```
gremlin> g2 = new ArangoDBGraph("localhost", 8529, "MyFirstGraph", "vertexCollection1", "edgeCollection1");
==>arangodbgraph[{"_id":"_graphs\/MyFirstGraph","_rev":"173592354","_key":"MyFirstGraph","vertices":"vertexCollection1","edges":"edgeCollection1"}]

```
Create or get a Graph (not 'system' database):
```
gremlin> import com.tinkerpop.blueprints.impls.arangodb.client.*
==>import com.tinkerpop.gremlin.*
...
==>import com.tinkerpop.blueprints.impls.arangodb.*
==>import com.tinkerpop.blueprints.impls.arangodb.client.*

gremlin> configuration = new ArangoDBConfiguration("localhost", 8529);
==>com.tinkerpop.blueprints.impls.arangodb.client.ArangoDBConfiguration@4bc803ed

remlin> g3 = new ArangoDBGraph(configuration, "MyFirstGraph", "vertexCollection1", "edgeCollection1");
==>arangodbgraph[{"_id":"_graphs\/MyFirstGraph","_rev":"173598462","_key":"MyFirstGraph","vertices":"vertexCollection1","edges":"edgeCollection1"}]

```


