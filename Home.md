![ArangoDB-Logo](https://docs.arangodb.com/assets/arangodb_logo_2016_inverted.png)

**arangodb-tinkerpop-provider** is an implementation of the [Apache TinkerPop OLTP Provider](http://tinkerpop.apache.org/docs/3.3.3/dev/provider/#_provider_documentation) API for [ArangoDB](http://www.arangodb.org).

## Maven

To add the provider to your project with maven you need to add the following dependency (shown is the latest stable version - you can replace the version with the one you need)

```XML
<dependencies>
  <dependency>
    <groupId>org.arangodb</groupId>
    <artifactId>arangodb-tinkerpop-provider</artifactId>
    <version>2.0.2</version>
  </dependency>
    ....
</dependencies>
```

The same coordinates can be used with Gradle and any other build system that uses maven repositories. The current version of the provider works with ArangoDB 3 and the ArangoDB Java driver 5.0.0. 

### Adding Sonatype repository (optional - needed for snapshot versions)

To be able to use the snapshot versions you need to add the sonatype repository to your pom:

```XML
<repositories>
  <repository>
    <id>oss-sonatype</id>
    <url>https://oss.sonatype.org/content/repositories/snapshots/</url>
    <releases><enabled>false</enabled></releases>
    <snapshots><enabled>true</enabled></snapshots>
  </repository>
  ....
</repositories>
```

For other use cases it might be better to add it to your general maven [settings](https://maven.apache.org/guides/mini/guide-multiple-repositories.html).


## Prerequisites

Before using the provider via Java or the Gremlin Console your ArangoDB instance must have been started. Also, make sure you create the appropriate databases and users you will use for the connection. Your machine must have network access to the machine in which ArangoDB is running.


## More
<ul>
<li><a href="wiki/Differences">Implementation Details</a></li>
<li><a href="wiki/Configuration">Graph Configuration</a></li>
<li><a href="wiki/Console">Gremlin Console</a></li>
<li><a href="wiki/Server">Gremlin Server</a></li>
<li><a href="wiki/Build">Building Localy</a></li>
</ul>
