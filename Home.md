![ArangoDB-Logo](https://www.arangodb.org/wp-content/uploads/2012/10/logo_arangodb_transp.png)

**blueprints-arangodb-graph** is an implementation of the [Blueprints](http://blueprints.tinkerpop.com) API for [ArangoDB](http://www.arangodb.org).

## Example ArangoDBGraph
```
try {
  String graphName = "MyFirstGraph";
  String vertices = "MyVerticesCollection";
  String edges = "MyEdgesCollection";

  // create a connection configuration
  ArangoDBConfiguration configuration = new ArangoDBConfiguration();
  configuration.setHost("localhost");
  configuration.setPort(8529);
  // use the default database or configure a different database
  // by: configuration.setDb("myTestDB");

  // create a ArangoDB graph
  ArangoDBGraph graph = new ArangoDBGraph(configuration, graphName, vertices, edges);
  			
  // create two vertices
  Vertex v1 = graph.addVertex("v1");
  Vertex v2 = graph.addVertex("v2");

  // create edge
  Edge e1 = graph.addEdge("e1", v1, v2, "knows");

  // close the graph
  graph.shutdown();
} catch (ArangoDBGraphException e) {
  e.printStackTrace();
  fail(e.getMessage());
}
```

## More
<ul>
<li><a href="wiki/Installation">Installation in detail</a></li>
<li><a href="wiki/Gremlin">Gremlin</a></li>
<li><a href="wiki/Rexster">Rexster</a></li>
</ul>

