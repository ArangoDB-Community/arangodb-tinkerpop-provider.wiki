Rexster Configuration
=====================

[Rexster](http://rexster.tinkerpop.com) is a graph server that can serve any Blueprints graph implementations. The ArangoDB implementation comes with a Rexster configuration class and can be deployed within Rexster.

To deploy:

* Build with `mvn clean install`
* Copy the `target/blueprints-arangodb-graph-x.y.z-jar-with-dependencies.jar` and to the `REXSTER_HOME/ext` directory.
* Edit the `rexster.xml` file to include a configuration (see also [Rexster Configuration](https://github.com/tinkerpop/rexster/wiki/Rexster-Configuration) for ArangoDB as follows:

```text
  <graph>
    <graph-name>arangodb</graph-name>
    <graph-type>com.arangodb.blueprints.utils.ArangoDBConfiguration</graph-type>
    <properties>
      <graph-name>arangodb-rexster-graph</graph-name>
      <vertex-name>arangodb-rexster-graph-vertices</vertex-name>
      <edge-name>arangodb-rexster-graph-edges</edge-name>
      <host>localhost</host>
      <port>8529</port>
    </properties>
    <extensions>
      <allows>
        <allow>tp:gremlin</allow>
      </allows>
    </extensions>
  </graph>
```

* Start ArangoDB
* Start Rexster (see [Getting Started](https://github.com/tinkerpop/rexster/wiki/Getting-Started))

This will create the ArangoDB graph `arangodb-rexster-graph`, the vertex collection `arangodb-rexster-graph-vertices` and the edge collection `arangodb-rexster-graph-edges`.
