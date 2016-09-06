Welcome to the JavaWriter wiki!

Prototype is functioning.  I'll add more code here if I decide it doesn't need to be top-secret.

Featureset:
 - creates classes and interfaces
 - proper indentation (and proper placement of '{' on same line...)
 - visibility: public, private, and default (no private for interfaces though)
 - final and abstract modifiers are supported
 - extends and implements are supported
 - auto-stubs methods if implementing an interface
 - auto-import classes discovered from interface (or superclass) parameters
 - auto-stub a for loop if a parameter is a Collection
 - auto-generate param names (MyClazz myClazz) while avoiding Java Keywords
 - imports may be added manually as well
 - auto-assign variables for bean setters (in progres...)

Open issue: setters created that assign global variables might want the global variable to exist in the first place...