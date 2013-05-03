This documents holds designs descriptions and decisions.

Coding Frameworks
-----------------

  * compilation: CMake
  * unit-testing: googletest
  * documentation: doxygen for now. Later on, we might want to complement it with
    [breathe](http://michaeljones.github.io/breathe/)


Coding Pfaff:
-------------

General types, macros, defines all go in DCProgsConfig.h.in in the root of the directory. If we
need better separation at some point, lets think about it then.

Coding styles: 
     * tabwidth is 2
     * column width is 100
     * with the exception of $Q$, variables are all lower case
     * classes start with a capital and are camel-cased.
     * method are lowercase 
     * private/protected members end with an "\_"
     * input variables in a method start with an "\_"
