## Apache Maven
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
## ArangoDB
Start [ArangoDB](http://www.arangodb.org) (Version 2.5.4 - 2.8, Version 3.0 or later is not supported) on localhost port 8529. Please check [Installation Manual](http://www.arangodb.org/manuals/current/InstallManual.html) for installation and compilation instructions.

## blueprints-arangodb-graph
Make a local clone of the blueprints-arangodb-graph repository:
```
user:/tmp> git clone https://github.com/arangodb/blueprints-arangodb-graph.git 
Cloning into blueprints-arangodb-graph...
remote: Counting objects: 210, done.
remote: Compressing objects: 100% (118/118), done.
remote: Total 210 (delta 74), reused 178 (delta 43)
Receiving objects: 100% (210/210), 74.94 KiB, done.
Resolving deltas: 100% (74/74), done.
```
Go into the created directory and build with `mvn clean install` or `mvn clean install -Dmaven.test.skip=true` (to skip the unit tests):
```
user:/tmp> cd blueprints-arangodb-graph/
user:/tmp/blueprints-arangodb-graph> mvn clean install
[INFO] Scanning for projects...
[INFO]                                                                         
[INFO] ------------------------------------------------------------------------
[INFO] Building Blueprints-ArangoDB-Graph 1.0.10-SNAPSHOT
[INFO] ------------------------------------------------------------------------
....
INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 22.259s
[INFO] Finished at: Thu Feb 07 14:15:14 CET 2013
[INFO] Final Memory: 39M/492M
[INFO] ------------------------------------------------------------------------
```
After that you can find the created JAR files in the target directory:
```
user:/tmp/blueprints-arangodb-graph> ls target/*jar
target/blueprints-arangodb-graph-1.0.10-SNAPSHOT.jar
target/blueprints-arangodb-graph-1.0.10-SNAPSHOT-javadoc.jar
target/blueprints-arangodb-graph-1.0.10-SNAPSHOT-jar-with-dependencies.jar
target/blueprints-arangodb-graph-1.0.10-SNAPSHOT-sources.jar
```