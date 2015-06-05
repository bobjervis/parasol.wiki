# Declarations

 | Production
---- | ----
_declaration_: | 	  _object_declaration_
    | _class_declaration_
			| [ _qualifiers_ ] ... **enum** _identifier_ **{** _enum_body_ **}**
			| [ _qualifiers_ ] _expression name parameter_list function_body_
			| **abstract** _expression name parameter_list **;**
			| _class_name parameter_list function_body_
			| **~** _class_name parameter_list function_body_
_parameter_list_: | **(** [ _parameter_ [ **,** _parameter_ ] ... ] **)**
_qualifiers_: | **final**
   | **static**
_class_name_: | _identifier_

## Object Declarations

 | Production
---- | ----
_object_declaration_: | 	  [ **static** ] _expression initializer_ [ **,** _initializer_ ] ... **;**

An object declaration define one or more object instances.
Each initializer defines an identifier (and optionally includes an initial value).
The initial expression declares the type of each initializer identifier.

## Classes

 | Production
---- | ----
_class_declaration_: | 	[ _qualifiers_ ] ... **class** _identifier_ _class_body_
_class_body_:	|  [ _template_ ] [ _base_ ] [ _implements_list_ ] _block_

## Enums

## Function Definitions

## Abstract Functions

## Constructors

## Destructors
