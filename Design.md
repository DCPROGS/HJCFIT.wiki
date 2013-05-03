This documents holds designs descriptions and decisions.

Coding Frameworks
-----------------

* compilation: CMake
* unit-testing: googletest
* documentation: doxygen for now. Later on, we might want to complement it with
  [breathe](http://michaeljones.github.io/breathe/)


Coding Pfaff:
-------------

General types, macros, and defines all go in DCProgsConfig.h.in in the root of the
directory. If we need better separation at some point, lets think about it then.

Coding styles: 

* tabwidth is 2
* column width is 100
* with the exception of $Q$, variables are all lower case
* classes start with a capital and are camel-cased.
* method are lowercase 
* private/protected members end with an "\_"
* input variables in a method start with an "\_"



Exceptions:
-----------

In order to make exceptions thrown explicitely by DCProgs easily catch-able, it is best that all
thrown exceptions derive from a single root. There are a lot of libraries out there for that
purpose, notably boost::Exceptions. However, in order to keep dependencies minimal, it might be
best to not go there just yet. 

The exception hierarcy is currently in errors.h in the likelihood directory. There is no more
structure than deriving from root:

``````{.c++}

namespace DCProgs {

  namespace errors {
    
    //! All explicit DCProgs exception derive from this, for easy catching,
    class Root : public std::exception {};
    //! Input size error
    class Domain : public Root, virtual public std::domain_error {
      public:
        explicit Domain(char const *_message) DC_NOEXCEPT : Root(), std::domain_error(_message) {};
        virtual char const* what() const DC_NOEXCEPT { return this->std::domain_error::what(); }
    };
  }
}

``````

Please add exceptions to that file. Improve if you want a more explicit hierarchy.
