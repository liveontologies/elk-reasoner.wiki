# Obtaining ELK #

The ELK reasoner can be downloaded in various ways, depending on the desired usage.

## File Releases ##

The latest version of ELK reasoner can be downloaded from [here](https://github.com/liveontologies/elk-reasoner/releases/latest).
Older versions can be found on the [release page](https://github.com/liveontologies/elk-reasoner/releases).

The released binaries come in three forms:

  * `elk-distribution-X.Y.Z-owlapi-library.zip` provides a package for using ELK from [OWL API](ElkOwlApi).
  * `elk-distribution-X.Y.Z-protege-plugin.zip` provides a package for using ELK as a [Protégé plugin](ElkProtege).
  * `elk-distribution-X.Y.Z-standalone-executable.zip` provides a package for using ELK as a standalone tool that is controlled via a [command line client](ElkCommandLine).

**The last version supporting OWL API 3 and Protege 4 is 0.4.2! ELK Reasoner 0.4.3 and newer works with OWL API 4 and Protege 5 and newer.**

Previous releases can also be found at the [Maven Central](http://repo1.maven.org/maven2/org/semanticweb/elk/elk-distribution/).

## Development Snapshot Builds ##

We provide snapshot builds of ELK. These are work in progress and may not function as reliably as regular releases. However, if you discover a bug, you can check the latest build to see if it has been already fixed.

  * [Protege Plugin](https://oss.sonatype.org/service/local/artifact/maven/content?r=snapshots&g=com.github.liveontologies&a=elk-distribution-protege&e=zip&v=LATEST) latest build
  * [OWL API 4.x Library](https://oss.sonatype.org/service/local/artifact/maven/content?r=snapshots&g=com.github.liveontologies&a=elk-distribution-owlapi4&e=zip&v=LATEST) latest build
  * [OWL API 5.x Library](https://oss.sonatype.org/service/local/artifact/maven/content?r=snapshots&g=com.github.liveontologies&a=elk-distribution-owlapi5&e=zip&v=LATEST) latest build
  * [Standalone Executable](https://oss.sonatype.org/service/local/artifact/maven/content?r=snapshots&g=com.github.liveontologies&a=elk-distribution-cli&e=zip&v=LATEST) latest build