# Scopes

# Visibility, Namespaces and Imports

You express the large scale structure of a Parasol program through namespaces.
As you well know, a modern software application will define thousands of individual symbols.
It would be impossible to comprehend this mass of information without some way to encapsulate details and expose intended interfaces.

Essentially, there are three levels to the Parasol organizational hierarchy (from highest to lowest):

1. Namespaces. For the most part, each namespace is a distinct encapsulation. The names in a namespace are all the public declared symbols defined at file scope for all files in the namespace.
1. Files. A source file is either part of anonymous namespace, or is declared to be part of a specific namespace. When a file is declared to be in a namespace, then all of its file scope non-private symbols are visible to any file in the namespace.
1. Symbols. Classes, functions and objects are defined within some scope. Those defined in a file scope participate in the namespaces of the program.

There are three levels of visibility (leaving aside **protected** for the time being) from least restricted to most:

1. **public**. A public symbol must be explicitly declared public. Public symbols defined at file scope can be imported from another namespace. Public symbols defined inside classes are visible to any code that can access the enclosing class name or an instance of that class.
1. Namespace private. An unadorned symbol declaration has namespace private visibility. A symbol declared at file scope with namespace private visibility is visible to code in any file of the same namespace. A symbol declared in a class scope with namespace private visibility is visible to any code in the same namespace that can access the enclosing class name or an instance of that class.
1. **private**. A private symbol must be explicitly declared private. Private symbols defined at file scope are only visible to code in the same file. Private symbols defined inside classes are visible only within the enclosing class body.

An import statement creates an alias in one file for a public symbol defined in another namespace. This alias behaves as if it were declared to be private (thus imported symbols to one namespace can never be re-imported to another. Thus in the following example, the final import is not allowed:

File bar.p:

    namespace foo.com:bar;
    import foo.com:sub.something;

File sub.p:

    namespace foo.com:sub;
    public int something;

File bad.p:

    namespace foo.com:bad;
    import foo.com:bar.something;

In the file `bad.p`, the correct import is to import `foo.com:sub.something`.

## Root Scope

As a special case and to avoid having to import a bunch of common classes and functions in almost every file, the Parasol compiler creates a special scope the encloses all file scopes. Currently, this scope includes 22 classes (five of them templates) and seven functions.

More classes and functions, and possibly some objects, may be added to this scope in the future. Because these symbols are defined in a separate scope that encloses file scope, you can provide your own definition of the names declared there. Your definition will hide the root scope symbol.

Of the existing seven functions, several are there because of limitations encountered early in the bootstrapping process and can now be moved out. There is a significant amount of code that relies on those functions, so they are going to be moved out over time. Do not write new code that refers to the symbols marked as @Deprecated.