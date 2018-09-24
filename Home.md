![ArangoDB-Logo](https://docs.arangodb.com/assets/arangodb_logo_2016_inverted.png)

**tinkerpop-arangodb-provider** is an implementation of the [Tinkerpop3 OLTP Provider](http://tinkerpop.apache.org/docs/3.3.3/dev/provider/#_provider_documentation) API for [ArangoDB](http://www.arangodb.org).

## Using ArangoDBGraph via the Tinkerpop API
This example is based on the Tinkerpop documentation ([Creating a graph](http://tinkerpop.apache.org/docs/3.3.3/tutorials/getting-started/#_creating_a_graph)):

```java
ArangoDBConfigurationBuilder builder = new ArangoDBConfigurationBuilder();
builder.graph("modern")
    .withVertexCollection("software")
    .withVertexCollection("person")
    .withEdgeCollection("knows")
    .withEdgeCollection("created")
    .configureEdge("knows", "person", "person")
    .configureEdge("created", "person", "software");

// use the default database (and user:password) or configure a different database
// builder.arangoHosts("172.168.1.10:4456")
//     .arangoUser("stripe")
//     .arangoPassword("gizmo")

// create a ArangoDB graph
Graph graph = GraphFactory.open(conf);
GraphTraversalSource gts = new GraphTraversalSource(graph);

// Clone to avoid setup time
GraphTraversalSource g = gts.clone();
// Add vertices
Vertex v1 = g.addV("person").property(T.id, 1).property("name", "marko").property("age", 29).next();
g = gts.clone();
Vertex v2 = g.addV("software").property(T.id, 3).property("name", "lop").property("lang", "java").next();

// Add edges
g = gts.clone();
Edge e1 = g.addEd("created").from(v1).to(v2).property(T.id, 9).property("weight", 0.4).next();

// Graph traversal 
// Find "marko" in the graph
g = gts.clone();
Vertex rv = g.V().has('name','marko').next();
assert v1 == rv;

// Walk along the "created" edges to "software" vertices
g = gts.clone();
Edge re = g.V().has('name','marko').outE('created').next();
assert re == e1;

g = gts.clone();
rv = g.V().has('name','marko').outE('created').inV().next();
// If the edge is irrelevant
// rv = g.V().has('name','marko').out('created').next();
assert rv == v2;


// Select the "name" property of the "software" vertices
g = gts.clone();
String name = g.V().has('name','marko').out('created').values('name').next();
assert name.equals("lop");

// close the graph
graph.close();
```

## More
<ul>
<li><a href="wiki/Installation">Installation in detail</a></li>
<li><a href="wiki/Download">Download</a></li>
<li><a href="wiki/Gremlin">Gremlin</a></li>
<li><a href="wiki/Rexster">Rexster</a></li>
</ul>
