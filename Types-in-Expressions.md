# Type in Expressions

We often think about an object _having_ a type.
In Parasol, this is an over-simplification.
An object is simply a patch of memory, with no type whatsoever.

Type only applies to memory _as it is being referenced_ by an expression.
Because pointers can be used to alias memory, and because pointers can be cast to any pointer type, aliases can reference the same memory with differently typed expressions.

## Type versus Class

This note is mostly of interest to anyone trying to align the Parasol compiler code with the documentation that describes the syntax and semantics.
The Parasol compiler type code is a mishmash that really needs to have a more comprehensive re-design at some future date. 
This section describes what the compiler uses to describe expression and symbol types and how that relates to the abstract Parasol language semantics.

The Parasol compiler uses a class hierarchy rooted at the `Type` class to represent the _type_ of an expression or defined symbol.
This hierarchy distinguishes the following categories of Type (and Type Families):

* BuiltInType extends Type (`SIGNED_8`, `SIGNED_16`, `SIGNED_32`, `SIGNED_64`, `UNSIGNED_8`, `UNSIGNED_16`, `UNSIGNED_32`, `UNSIGNED_64`, `FLOAT_32`, `FLOAT_64`, `BOOLEAN`, `STRING`, `VAR`, `ADDRESS`, `VOID`, `ERROR`, `CLASS_VARIABLE`, `CLASS_DEFERRED`, `NAMESPACE`)
* ClassType extends Type (`CLASS`)
* EnumType extends TypedefType (`TYPEDEF`)
* EnumInstanceType extends Type (`ENUM`)
* FunctionType extends Type (`FUNCTION`)
* TemplateType extends Type (`TEMPLATE`)
* TemplateInstanceType extends ClassType (`TEMPLATE_INSTANCE`, `REF`, `POINTER`, `SHAPE`)
* TypedefType extends Type (`TYPEDEF`)

Another way to look at this, however, makes the set of types described above look a little simpler:

* The `class` is the fundamental kind of object type. 
All object types are in fact some kind of `class`. The built-in types are just a 'magical' set of classes that have special meaning to the compiler. In particular, the compiler makes numerous assumptions about the implementation of these classes.
* Templates are compile-time abstractions. They do not exist at run-time. Instead, a generated `class`, the `TemplateInstanceType` does exist. Other than the ways in which the generated class is completed by its instance parameters, a template instance is just like any other class.
* An `enum` declaration generates a `class` that includes the fields declared as part of the enum. In effect, each of the named enumeration variables is just a static instance of the generated `class`.
* A `flags` declaration generates a `class` that is a blend of integral and boolean type. Each declared flag is an instance of this type. While a `flags` type is described as a class, such a class can never have members or methods attached. Further, extending a `flags` class only defines new flag instances.
* Functions are either stateless (most functions and methods) or are connected to a _closure_ (some nested functions). Parasol code written to manipulate pointers to nested functions (a popular idiom in many dynamic languages) must account for the possibility of closures. As a result, there is an abstract Function class that helps talk about these issues and has some implementation aspects that makes it almost a class.

The Parasol compiler makes use of Typedef types.
Typedef types are in fact the same type as the built-in type `CLASS_VARIABLE`.
It is expedient for the compiler to annotate parse trees using Typedef types because most expressions that name a class occur in contexts where the named class is really important to have at hand. 
So, a Typedef type includes a pointer to the actual named class.

For example, in the following statement, the expression `int` from a formal perspective has `class` type and has a value which is the class named `int`:

`   int x;`

When the compiler takes the type expression part of the declaration and binds it to the symbol definition for `x`, having the Typedef object handy makes it easy to get the expression value.



## Vectorization

Parasol supports arrays as first-class objects.

Other than for reduction operators, discussed below, the operands of any operator may be _shaped_ objects of any scalar type that could appear in the same position in the expression.

For example:

    int[] x;
    double[] y;
    double[] z;

    z = 3 * y + x;

In the above expression, the sub-expression **3 * y** is valid. 
The value of this expression is the **double[]** product of each element of y and the constant 3.
Note that the addition is then the sum of the first array and the array of **int**'s **x**, after it has been converted to **double**.

For function calls, any argument expression may be a _shaped_ object whose element type would correctly apply to an overloaded definition of that function.

For example:

    int f(double);
    double[] x, y;

    x = f(y);

### Reduction Operators

Parasol supports a unary version of the add-assignment operator (**+=**).
Support for the remaining assignment operators as unary operators will be added.

The operand of a reduction operator must be a _shaped_ object whose element type is valid for the operator. Thus, for example, the **+=** operator may be applied to an array of **int** or **double** objects, but not **boolean**.

The resulting type of the reduction expression is the element type of the array.
The value is computed as if an expression with each element of the array separated by an instance of the corresponding binary operator were there.

Thus, in the following code:

    float[] f;
    ...
    float sum = +=f;

If the array f has, say three elements, then the +=f expression is the same as:

    float sum = f[0] + f[1] + f[2];

Note that unlike this, compile time expression, the reduction operator composes the (in this case) sum with the actual number of elements given.

The order in which element values are evaluated is unspecified.
A Parasol implementation may choose to implement this code as a simple for-loop, a multi-threaded parallel loop or even using special vector hardware, if that is available.

## Overloaded Definitions