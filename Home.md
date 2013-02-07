![ArangoDB-Logo](https://www.arangodb.org/wp-content/uploads/2012/10/logo_arangodb_transp.png)

**blueprints-arangodb-graph** is an implementation of the [Blueprints](http://blueprints.tinkerpop.com) API for [ArangoDB](http://www.arangodb.org).

## Example ArangoDBGraph
```
try {
  String graphName = "MyFirstGraph";
  String vertices = "MyVerticesCollection";
  String edges = "MyEdgesCollection";

  // cleate a ArangoDB graph
  ArangoDBGraph graph = new ArangoDBGraph("localhost", 8529, graphName, vertices, edges);
  			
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
## Dowloading and Installing for Beginners
Download [Apache Maven](http://maven.apache.org/) if not installed and unpack the package:
```
user:/tmp> unzip apache-maven-3.0.4-bin.zip
Archive:  apache-maven-3.0.4-bin.zip
   creating: apache-maven-3.0.4/
...
```
Add the maven binary path to $PATH:
```
user:/tmp> export PATH=/tmp/apache-maven-3.0.4/bin/:$PATH
```
Run "mvn --version" to verify that it is correctly installed.
```
user:/tmp> mvn --version
Apache Maven 3.0.4 (r1232337; 2012-01-17 09:44:56+0100)
Maven home: /tmp/apache-maven-3.0.4
Java version: ...
```
Start [ArangoDB](http://www.arangodb.org) on localhost port 8529. Please check [Installation Manual](http://www.arangodb.org/manuals/current/InstallManual.html) for installation and compilation instructions.

Make a local clone of the blueprints-arangodb-graph repository:
```
user:/tmp> git clone https://github.com/triAGENS/blueprints-arangodb-graph.git 
Cloning into blueprints-arangodb-graph...
remote: Counting objects: 210, done.
remote: Compressing objects: 100% (118/118), done.
remote: Total 210 (delta 74), reused 178 (delta 43)
Receiving objects: 100% (210/210), 74.94 KiB, done.
Resolving deltas: 100% (74/74), done.
```
Go into the created directory and build with `mvn clean install` or `mvn clean install -Dmaven.test.skip=true` (to skip the unit tests)
```
user:/tmp> cd blueprints-arangodb-graph/
user:/tmp/blueprints-arangodb-graph> mvn clean install
[INFO] Scanning for projects...
[INFO]                                                                         
[INFO] ------------------------------------------------------------------------
[INFO] Building Blueprints-ArangoDB-Graph 1.0.3-SNAPSHOT
[INFO] ------------------------------------------------------------------------
```
After that you can find the created JAR files in the target directory:
```
user:/tmp/blueprints-arangodb-graph> > ls target/*jar
target/blueprints-arangodb-graph-1.0.3-SNAPSHOT.jar
target/blueprints-arangodb-graph-1.0.3-SNAPSHOT-javadoc.jar
target/blueprints-arangodb-graph-1.0.3-SNAPSHOT-jar-with-dependencies.jar
target/blueprints-arangodb-graph-1.0.3-SNAPSHOT-sources.jar
```

## More
<ul><li><a href="wiki/Gremlin">Gremlin</a></li><li><a href="wiki/Rexter">Rexter</a></li></ul>

