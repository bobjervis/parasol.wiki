# Declarations

| | Production  
---- | ----  
_declaration_: | [ _visibility_ ] _entity_declaration_
_entity_declaration_: |	  [ **static** ] _object_declaration_  
|    | [ **static** ] _monitor_declaration_  
|    | [ _qualifiers_ ... ] _class_declaration_  
|    | [ _qualifiers_ ... ] _enum_declaration_  
|    | _flags_declararion_  
|    | [ **static** ] _function_declaration_  
|    | _abstract_function_declaration_  
|    | _constructor_  
|    | _destructor_  
_qualifiers_: | **final**  
|   | **static**

## Visibility

| | Production
---- | ----
_visibility_: | **public**
|   | **private**
|   | **protected**

If a visibility specifier appears at the beginning of a declaration, then all identifiers defined by that declaration share that visibility.

## Object Declarations

| | Production
---- | ----
_object_declaration_: | 	  _expression initializer_ [ **,** _initializer_ ] ... **;**
_initializer_: | _identifier_
| | _identifier_ **=** _expression_
| | _identifier_ **(** _argument_list_ **)**

An object declaration define one or more object instances.
Each initializer defines an identifier (and optionally includes an initial value).
The initial expression declares the type of each initializer identifier.

## Classes

| | Production
---- | ----
_class_declaration_: | 	_class_core_declaration_
_class_core_declaration_: | **class** _identifier_ _class_body_
| | **class** _identifier_ [ **=** _expression_ ] **;**
_class_body_: | [ _template_ ] [ _base_ ] [ _implements_list_ ] _block_
_template_: | **<** [ _parameter_ [ **,** _parameter_ ] ... ] **>**
_base_: | **extends** _expression_
_implements_list_: | **implements** _expression_ [ **,** _expression_ ] ...

A class declaration defines the identifier as a class name.
The class body includes whether the class is a template class (if the template part is included), has a base class (if the base part is included) or implements any interfaces (if the interfaces list is included).
The block defines the contents of the class, both members and methods.

A simple class declaration that uses an initializer expression does not declare a new type.
Instead the declared identifier has _the same class_ as the initializer expression.

A class declaration with neither a class body nor an initializer is a class-valued variable object.
Currently, this form of declaration is not well supported.
Eventually, when the symbol table is fully generated at run-time, objects of this type will appear in the symbol table information.

In addition, at some future date, a class object such as this can be used in a manner similar to a **var** object.
Essentially, this will expand the ways in which dynamic code can be generated.
It may well be possible to produce better code than **var** variables might, because the code can be generated _at the time of processing_ when the precise class value is known.

## Monitors

| | Production
---- | ----
_monitor_declaration_: | **monitor** _identifier_ _block_
| | **monitor** _identifier_ **;**

A monitor declaration defines the identifier of a monitor object.
The optional block may contain declarations of any number of contained member objects.
A monitor object may be locked by using a **lock** statement that designates a monitor object.
Once locked, the code within the body of the **lock** statement may reference the members of the monitor.
In addition, there are methods on the monitor object itself that can be used to provide a variety of thread synchronization mechanisms.

## Enums

| | Production
---- | ----
_enum_declaration_:	| **enum** _identifier_ **{** _enum_body_ **}**
_enum_body_:		| _enum_ [ **,** _enum_ ] ... [ **,** ] [ **;** [ statement ] ... ]
_enum_:	|	 _identifier_ [ _parameter_list_ ]
			
_**Enum declarations that include class members are not yet implemented.**_

An enum declaration defines the identifier of an enum class.
If a enumeration declaration includes statements after the list of enumerated values, those statements define the members and methods of the enum class.

## Flags

| | Production
---- | ----
_flags_declaration_: | **flags** _identifier_ [ _base_ ] **{** [ _flag_ [ **,** _flag_ ] ... ] [ **,** ] **}**
_flag_: | _identifier_

A flags declaration defines the identifier of a flags class.
The list of flag values are each assigned one bit, up to 64 in number.

Each instance of a flags class contains enough bits to hold all the defined flags for the class.

## Function Definitions

| | Production
---- | ----
_function_declaration_: | _expression name parameter_list function_body_
_parameter_list_: | **(** [ _parameter_ [ **,** _parameter_ ] ... ] **)**
_parameter_: | _expression_ [ **...** ] _identifier_
_function_body_: | _block_
| | **;**

A function declaration defines the name of a function and provides the specification of the parameters for that function as well as the function implementation.

Note that if a function declaration has a semi-colon instead of a block as the function body, that declaration is a function object.
Unlike a function supplied with a block body at compile time, a function object can be modified at runtime.
When a function object is called, the function whose value was most recently assigned to the object is called.

Only the last parameter in a parameter list may include an ellipsis (**...**). That parameter is defined as a _variable argument list_ parameter.
The type of the parameter is an array of the type declared in the expression preceding the ellipsis.
Thus, the following:

`void func(int... a) {
}`

The type of `a` is array of int.

All references to a variable argument list parameter inside the function behave exactly the same as if the parameter had been declared as an array.

Calls to a function declared with a variable argument list parameter may pass an appropriately typed array expression to that parameter as if it had been declared as an array object. 
Such a function may be called with a list that includes zero or more arguments in the final position, each of which can be coerced to the element type of the variable argument list parameter.


## Abstract Functions

| | Production
---- | ----
_abstract_function_declaration_: | **abstract** _expression name parameter_list_ **;**

By including the keyword **abstract** in a function declaration makes an abstract function declaration.
In this form, there is no function body provided.

## Constructors

| | Production
---- | ----
_constructor_: 	| _class_name parameter_list function_body_

A function declared with just the enclosing class name (and no return type expression) is a constructor.

## Destructors

| | Production
---- | ----
_destructor_: | **~** _class_name **()** function_body_

A function declared with the enclosing class name preceded by a tilde token is a destructor.
Note that destructor must be declared with no parameters in the parameter list.

