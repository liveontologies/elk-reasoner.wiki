# Code Conventions and Best Practices

## Java

### Java Programming Style

We try to follow the standard Java conventions summarised [here](http://geosoft.no/development/javastyle.html). Check out also the [Oracle Java Conventions](http://www.oracle.com/technetwork/java/javase/documentation/codeconvtoc-136057.html).

### Java Code Formatter

To achieve consistency in formatting the source code it is recommended to use the Eclipse formatter configuration `eclipse-java-formatter.xml` located in the root of the project. A formatter can be loaded in Eclipse by going to `Preferences > Java > Code Style > Formatter > Import ...`.

### Java Design Patterns

To implement OWL reasoners, it is often necessary to perform case analysis on depending on the types of expressions, such as [OWL Class Expression types](http://www.w3.org/TR/owl2-quick-reference/#Class_Expressions). To avoid errors (e.g., forgotten cases) and ensure optimal performance of such case analysis, a [visitor pattern](https://en.wikipedia.org/wiki/Visitor_pattern) is used. See an [example for printing OWL Expressions](https://github.com/liveontologies/elk-reasoner/blob/master/elk-owl-parent/elk-owl-model/src/main/java/org/semanticweb/elk/owl/printers/OwlFunctionalStylePrinterVisitor.java).

## Git

### Git Commit Messages

[Here](http://chris.beams.io/posts/git-commit/) are excellent guidelines for writing git commit messages.

### Git Flow

TODO: adapt the [Git Flow](http://nvie.com/posts/a-successful-git-branching-model/) branching methodology. Check [JGit Flow](http://blogs.atlassian.com/2013/05/maven-git-flow-plugin-for-better-releases/) for [maven integration](http://george-stathis.com/2013/11/09/painless-maven-project-releases-with-maven-gitflow-plugin/).
