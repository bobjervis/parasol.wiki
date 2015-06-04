_Forgive the styling of the grammar productions below, I am still learning how to use the GitHub wiki syntax._

In the grammar productions below, a clause or clauses enclosed in square brackets signifies optional elements. Productions written in italic represent non=terminal symbols while bold words or punctuation indicates literal tokens.
Productions enclosed in non-bolded parentheses and followed by an ellipsis represent a repeating phrase.
When a left-side rule expands to multiple alternatives, each alternative is written as a separate production with no rule.

## File Structure

 | Production
------ | ------
_file_:   |  ( _statement_ ) ...
			
The top-level structure of a Parasol source file is a sequence of _statements_.

Note that the statements can include executable code expressions as well as declarations with initializers.
The executable code that appears at the file level is performed in lexical order within each file.

The designated _main file_ of a Parasol application will have its top-level code performed last of all files.
Otherwise, the order of execution of top-level code in supporting files is unspecified.
In general, top-level code should not rely on initialization code having run in another file.

If the main file contains a function named **main** that takes a single array-of-string argument and returns an int value, that function is called after all top-level code has been executed.
The parameters do not include the name of the program being invoked.

## Statements

 | Production
---- | ----
_statement_:	| _empty_statement_  
		| _expression_statement_  
		| _block_  
		| [ _visibility_ ]  _declaration_  
		| **break ;**  
		| **case** _expression_ **:** _statement_  
		| **continue ;**  
		| **default :** _statement_  
		| **do** _statement_ **while (** _expression_ **) ;**  
		| **for (** [ _expression_ ] **;** [ _expression_ ] **;** [ _expression_ ] **)** _statement_  
		| **for (** _expression identifier_ **:** _expression_ **)** _statement_  
		| **for (** _expression identifier_ **=** _expression_ **;** [ _expression_ ] **;** [ _expression_ ] **)** _statement_  
		| **if (** _expression_ **)** _statement_ [ **else** _statement_ ] 
		| **return** [ _expression_ ] **;**  
		| **switch (** _expression_ **)** _statement_  
		| **throw** _expression_ **;**  
		| **try** _block_ [ _catch_clause_ ] [ **finally** _block_ ]
		| **while (** _expression_ **)** _statement_  
		| _import_  
		| **namespace** _namespace_ **;**  
_catch_clause_: | ( **catch (** _identifier_ _identifier_ **)** _block_ ) ...

The statements of Parasol correspond closely to those of C++, Java and related languages.

### Empty Statement

 | Production
---- | ----
_empty_statement_:	|  **;**  

A semi-colon by itself is a statement.
The statement has no effect.

### Expression Statements

 | Production
---- | ----
_expression_statement_:	| _expression_ **;**  

An expression followed by a semi-colon is a statement.
When the statement is executed, the expression is evaluated.

### Blocks

 | Production
---- | ----
_block_: | **{** [ ( _statement_ ) ... ] **}**

A _block_ is a sequence of zero or more statements enclosed in curly braces.
The statements of a block are executed in sequence from first to last.

A block also always defines a scope.
All identifiers defined within a block are visible throughout the block.

## Visibility

 | Production
---- | ----
_visibility_: | **public**
   | **private**
   | **protected**

If a visibility specifier appears at the beginning of a declaration, then all identifiers defined by that declaration share that visibility.

## Declarations

 | Production
---- | ----
_declaration_: | 	  _object_declaration_
			| [ _qualifiers_ ] ... **class** _identifier_ _class_body_
			| [ _qualifiers_ ] ... **enum** _identifier_ **{** _enum_body_ **}**
			| [ _qualifiers_ ] _expression name parameter_list function_body_
			| **abstract** _expression name parameter_list **;**
			| _class_name parameter_list function_body_
			| **~** _class_name parameter_list function_body_
_parameter_list_: | **(** [ _parameter_ [ **,** _parameter_ ] ... ] **)**
_qualifiers_: | **final**
   | **static**
_class_name_: | _identifier_

### Object Declarations

 | Production
---- | ----
_object_declaration_: | 	  [ **static** ] _expression initializer_ [ **,** _initializer_ ] ... **;**

### Classes

### Enums

### Function Definitions

### Abstract Functions

### Constructors

### Destructors

## Control Flow

## Namespaces

## Expressions

## Terms

## Atoms

## Annotations