If you want to run Gremlin Server as standalone (not in Java application or other) you need to provide initial YAML configuration file together with arangodb.properties. 

add following line to `gremlin-server-arangodb.yaml`
```
graphs: {
  graph: conf/arangodb.properties}
```

`arangodb.properties` in conf folder should have following content:
```
gremlin.graph=com.arangodb.tinkerpop.gremlin.structure.ArangoDBGraph
gremlin.arangodb.conf.graph.db=arango_database_name
gremlin.arangodb.conf.graph.name=graph
gremlin.arangodb.conf.graph.vertex=col1,col2
gremlin.arangodb.conf.graph.edge=edge1
gremlin.arangodb.conf.graph.relation=edge1:col1->col2
gremlin.arangodb.conf.arangodb.shouldPrefixCollectionNames=false
gremlin.arangodb.conf.arangodb.port=8529
gremlin.arangodb.conf.arangodb.host=localhost
gremlin.arangodb.conf.arangodb.user=root
gremlin.arangodb.conf.arangodb.password=password
```
Afterthat you can run your gremlin server with: 

`bin\gremlin-server.bat conf\gremlin-server-arangodb.yaml`
