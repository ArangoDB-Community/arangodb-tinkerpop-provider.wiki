![ArangoDB-Logo](https://www.arangodb.org/wp-content/uploads/2012/10/logo_arangodb_transp.png)

# Welcome to the blueprints-arangodb-graph wiki!

**blueprints-arangodb-graph** is an implementation of the [Blueprints](http://blueprints.tinkerpop.com) API for [ArangoDB](http://www.arangodb.org).

## Example
```
try {			
  ArangoDBGraph graph = new ArangoDBGraph(host, port, graphName, vertices, edges);
  			
  Vertex v1 = graph.addVertex("v1");
  Vertex v2 = graph.addVertex("v2");

  Edge e1 = graph.addEdge("e1", v1, v2, "knows");

} catch (ArangoDBGraphException e) {
  e.printStackTrace();
  fail(e.getMessage());
}

```