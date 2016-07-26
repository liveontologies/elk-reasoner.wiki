# Using ELK with Apache Maven #

ELK and all its components are developed using [Apache Maven](http://maven.apache.org/). Starting from version 0.3.1, ELK and all its programming libraries are available from the [Maven Central Repository](http://search.maven.org). The `GroupId` of ELK is:

```
 org.semanticweb.elk
```

For example to use ELK, through the [OWL API](http://owlapi.sourceforge.net) reasoner interface, add the following dependency to your Maven project configuration:

```xml
<dependency> 
   <groupId>org.semanticweb.elk</groupId> 
   <artifactId>elk-owlapi</artifactId> 
   <version>0.4.3</version> 
</dependency> 
```

See also [how to use ELK from OWL API](ElkOwlApi).

For further information about the Maven artifacts of ELK, please refer to the automatically generated [ELK Maven documentation](http://elk.semanticweb.org/maven/latest/).

## Development Snapshot Builds ##

You can build your project with a snapshot build of ELK if you specify ELK's snapshot version in your Maven project configuration:

```xml
<dependency> 
   <groupId>org.semanticweb.elk</groupId> 
   <artifactId>elk-owlapi</artifactId> 
   <version>0.5.0-SNAPSHOT</version> 
</dependency> 
```

This will not work alone, because by default Maven searches for artifacts in the central repository that does not contain snapshots. You also need to specify ELK's snapshot repository in your POM file:

```xml
<repositories>
   <repository>
      <id>sonatype-nexus-snapshots</id>
      <url>https://oss.sonatype.org/content/repositories/snapshots/</url>
      <releases>
         <enabled>false</enabled>
      </releases>
      <snapshots>
         <enabled>true</enabled>
      </snapshots>
   </repository>
</repositories>
```
