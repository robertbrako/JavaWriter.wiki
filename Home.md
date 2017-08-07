## Welcome to the JavaWriter wiki!

API is being finalized still, but essentially we have two lambdas.  A Processor takes in a Clazz object and outputs a
ProcessResult (java source code + error report).  A Compiler accepts a BuildJob nad returns a CompileResult (className +
error report).  A ClazzObject tracks things like fileName, methods, and inheritance.  A BuildJob holds classic info like
file name, desired output directory, and String of file contents.

Some details: JavaWriter can do most of what's needed to produce java source that not only compiles, but is on its way to
being useful.  Beans can be created either by specifying desired variables or desired methods.  There's capability to
create for-each loops and if statements.  Imports are automatically dealt with.  The private version can create XML and
produce all pieces necessary for a runnable jetty server with an arbitrary amount of servlets.

Project is developed on both Windows and Linux environments, and expected to work on both (specifically Windows 7,
Ubuntu 14/16).  Designed to conform to Maven, anyone should be able to checkout the public version from git, run
`mvn:test`, and go from there.

Public version currently has a restrictive license. Change to open-source is underway, and will be completed once
 details of the public/private split are finalized.

Expect development to cease on the public fork, though bug fixes will be honored.  A plan is being drawn up to put the
private version on a server, and accept build jobs via JSON and output some kind of .tar.gz.  This would be to
demonstrate functionality without open-sourcing the private version.  Odds aren't very high of this happening, though.

If you're a curious soul who read all this... thanks!  Have fun with this public version; it's gone through several
iterations and testing, and should prove to be a solid foundation for all kinds of adventures.

Featureset:
 - creates classes, interfaces, and enums
 - proper indentation (and proper placement of '{' on same line...)
 - visibility: public, private, and default (no private for interfaces though)
 - final and abstract modifiers are supported
 - extends and implements are supported
 - auto-stubs methods if implementing an interface
 - auto-import classes discovered from interface (or superclass) parameters
 - auto-stub a for loop if a method parameter is a Collection
 - auto-generate param names (MyClazz myClazz) while avoiding Java Keywords
 - imports may be added manually as well
 - auto-assign variables for bean setters
 - stub type-parametrized class (eg List<T>)
 - add class- and method-comments (javadoc-style)
