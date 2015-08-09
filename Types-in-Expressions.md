# Type in Expressions

We often think about an object _having_ a type.
In Parasol, this is an over-simplification.
An object is simply a patch of memory, with no type whatsoever.

Type only applies to memory _as it is being referenced_ by an expression.
Because pointers can be used to alias memory, and because pointers can be cast to any pointer type, aliases can reference the same memory with differently typed expressions.

## Type versus Class

The Parasol compiler uses a class hierarchy rooted at the `Type` class to represent the _type_ of an expression or defined symbol.
This hierarchy distinguishes the following categories of Type (and Type Families):

* BuiltInType extends Type (`SIGNED_8`
+ SIGNED_16
+ SIGNED_32
+ SIGNED_64
+ UNSIGNED_8
+ UNSIGNED_16
+ UNSIGNED_32
+ UNSIGNED_64
+ FLOAT_32
+ FLOAT_64
	
+ BOOLEAN
	
+ STRING
+ VAR
+ ADDRESS
+ VOID
+ ERROR
+ CLASS_VARIABLE
+ CLASS_DEFERRED
+ NAMESPACE
	

* ClassType extends Type
+ CLASS
* EnumType extends TypedefType
+ ENUM
* EnumInstanceType extends Type
* FunctionType extends Type
+ FUNCTION
* TemplateType extends Type
+ TEMPLATE
* TemplateInstanceType extends ClassType
+ TEMPLATE_INSTANCE
+ REF
+ POINTER
+ SHAPE
* TypedefType extends Type
+ TYPEDEF
* Type



## Overloaded Definitions