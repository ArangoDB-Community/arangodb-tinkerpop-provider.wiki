# Gremlin Server

The [Gremlin Server](http://tinkerpop.apache.org/docs/3.4.1/reference/#gremlin-server) allows users to execute Gremlin against graph instances hosted remotely. 

## Using ArangoDB with the Gremlin Server

In order to use ArangoDB TinkerPop Provider with the Gremlin Server all that you need is to make the server aware of the ArangoDB Provider and provide a configuration file for your graph. The latter is explained in detail in the [Configuration](https://github.com/ArangoDB-Community/arangodb-tinkerpop-provider/wiki/Configuration) wiki.

To install the ArangoDB TinkerPop Provider use the install switch with the `gremlin-server.sh` script (or `.bat` in Windows) and provide the appropriate Maven coordinates:

```bash
bin/gremlin-server.sh install org.arangodb arangodb-tinkerpop-provider 2.0.2
```

This command will download the appropriate dependencies and copy them to the `ext` directory of Gremlin Server, which will make them available the **next time** the server is started. To uninstall dependencies, simply delete them from the `ext` directory (i.e. this is needed if you want to switch to a different version of the ArangoDB TinkerPop Provider).

## Configuration File

The Gremlin Server is configured through a YAML file, as explained [here](http://tinkerpop.apache.org/docs/3.4.1/reference/#_configuring_2). One of the settings of the file is the *graphs* key. The value of this key must be a a `Map` of `Graph` configuration files where the key of the `Map`becomes the name to which the `Graph` will be bound and the value is the file name of a `Graph` configuration file. For example, the following will declare a graph named *modern*:

```yaml
...
graphs: {
  modern: some/path/modern-arangodb.properties}
...  
```

where the file *modern-arangodb.properties* would be the example properties file presented in the [Configuration](https://github.com/ArangoDB-Community/arangodb-tinkerpop-provider/wiki/Configuration) wiki.