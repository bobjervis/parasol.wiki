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

## Statements

 | Production
---- | ----
_statement_:	| _empty_statement_  
		| _expression_statement_  
		| _block_  
		| [ _visibility_ ]  _declaration_ 
    | _control_flow_statement_ 
		| _import_  
    | _namespace_statement_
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
_block_: | **{** [ _statement_ ] ... **}**

A _block_ is a sequence of zero or more statements enclosed in curly braces.
The statements of a block are executed in sequence from first to last.

A block also always defines a scope.
All identifiers defined within a block are visible throughout the block.

[Declarations](https://github.com/bobjervis/parasol/wiki/Parasol-Declarations)

## Control Flow

 | Production
---- | ----
_control_flow_statement_: | _if_statement_ 
    | _switch_statement_
     | _looping_statement_
  | **break ;**  
		| **continue ;**  
		| **return** [ _expression_ ] **;**  
		| **throw** _expression_ **;**  
		| **try** _block_ [ _catch_clause_ ] [ **finally** _block_ ]

### If Statements

 | Production
---- | ----
_if_statement_: | **if (** _expression_ **)** _statement_ [ **else** _statement_ ] 

An if statement provides a test expression.
If the expression evaluates to true, the first statement is performed.
If false, then any else statement that is supplied is performed instead.

### Switch Statements

 | Production
---- | ----
_switch_statement_: | **switch (** _expression_ **)** _statement_  
		| **case** _expression_ **:** _statement_  
		| **default :** _statement_  

A switch statement evaluates the control expression which must have integral or enum type.
The statement following the controlling expression generally includes one or more case and default statements.

When evaluated, control transfers to the case statement whose expression value matches that of the switch.
If no case values match, control is transferred to any default statement in the switch.

If no default case exists and the control expression value does not match any case values, then control is transferred to the statement after the switch.

### Looping Statements

 | Production
---- | ----
_looping_statement_:	| **while (** _expression_ **)** _statement_  
		| **do** _statement_ **while (** _expression_ **) ;**  
		| **for (** [ _expression_ ] **;** [ _expression_ ] **;** [ _expression_ ] **)** _statement_  
		| **for (** _expression identifier_ **:** _expression_ **)** _statement_  
		| **for (** _expression identifier_ **=** _expression_ **;** [ _expression_ ] **;** [ _expression_ ] **)** _statement_  

## Namespaces

 | Production
---- | ----
_namespace_statement_:		| **namespace** _namespace_ **;**  
_import_:	| **import** [ _identifier_ **=** ] _qualified_reference_ **;**
_namespace_:	| _dotted_name_ **:** _dotted_name_
_qualified_reference_:	| _namespace_
   | _namespace_ **.** _identifier_
_dotted_name_: | _identifier_
  | _dotted_name_ **.** _identifier_

A _namespace statement_ may occur at the file level only.
All objects in the file belong to the named namespace.

You may import defined names from other namespaces through the _import statement_.
An import statement always includes a qualified reference to a defined name.
The named entity is either a namespace or a public defined identifier in that namespace.

The form of a namespace is two sets of identifiers, separated by dots. 
The set of identifiers to the left of the colon is the organization that defined the namespace.
The identifiers to the right of the colon name the namespace with the hierarchy of namespaces that have been defined by that organization.

The optional identifier and equal sign prefix in an import defines an alternate name for the symbol.

See the section on [Visibility, Namespaces and Imports](https://github.com/bobjervis/parasol/wiki/Scopes-and-Definitions#visibility-namespaces-and-imports) for a discussion of how namespaces and import statements interact.

## Expressions

 | Production
---- | ----
_expression_:	|  _assignment_
			| _expression_ **,** _assignment_
_assignment_:	|  _conditional_
			| _assignment_ **=** _assignment_
			| _assignment_ **+=** _assignment_
			| _assignment_ **-=** _assignment_
			| _assignment_ **\*=** _assignment_
			| _assignment_ **/=** _assignment_
			| _assignment_ **%=**  _assignment_
			| _assignment_ **&=** _assignment_
			| _assignment_ **^=** _assignment_
			| _assignment_ **\|=** _assignment_
			| _assignment_ **<<=** _assignment_
			| _assignment_ **>>=** _assignment_
			| _assignment_ **>>>=** _assignment_
_conditional_: |  _binary_
			| _binary_ **?** expression **:** conditional
_binary_:		|  _unary_
			| _binary_ * _binary_
			| _binary_ **/** _binary_
			| _binary_ **%**  _binary_
			| _binary_ **+** _binary_
			| _binary_ **-** _binary_
			| _binary_ **<<** _binary_
			| _binary_ **>>** _binary_
			| _binary_ **>>>** _binary_
			| _binary_ **..** _binary_
			| _binary_ **==** _binary_
			| _binary_ **!=** _binary_
			| _binary_ **===** _binary_
			| _binary_ **!==** _binary_
			| _binary_ **<** _binary_
			| _binary_ **>** _binary_
			| _binary_ **>=** _binary_
			| _binary_ **<=** _binary_
			| _binary_ **<>** _binary_
			| _binary_ **<>=** _binary_
			| _binary_ **!>** _binary_
			| _binary_ **!<** _binary_
			| _binary_ **!>=** _binary_
			| _binary_ **!<=** _binary_
			| _binary_ **!<>** _binary_
			| _binary_ **!<>=** _binary_
			| _binary_ **&** _binary_
			| _binary_ **^** _binary_
			| _binary_ **\|** _binary_
			| _binary_ **&&** _binary_
			| _binary_ **\|\|** _binary_
			| _binary_ **new** _binary_
			| _binary_ **delete** _binary_
_unary_:		|  _term_
			| **+** _unary_
			| **-** _unary_
			| **~** _unary_
			| **&** _unary_
			| **!** _unary_
			| **++** _unary_
			| **--**_unary_
			| **new** _unary_
			| **delete** _unary_
		
Binary operators obey precedence that is not expressed in the above grammar.
The following table includes each binary operator.
Operators that appear in the same row have the same precedence.
All operators on the same row have the specified associativity.

For operators that are not found in C, special notes provide some indication of what the operators mean.

Operator(s) | Associativity | Special Notes
---- | ---- | ----
**\* /** **%**  | left
**+** **-** | left
**<<** **>>** **>>>** | left | The **>>>** operator is an unsigned right shift, regardless of the type of the left hand operand.
**..** | left | The result of the dot-dot operator is an vector of integers in the specified interval. Operands must have integral type.
**<** **>** **>=** **<=** **!>** **!<** **!>=** **!<=** **<>** **<>=** **!<>** **!<>=** | left | The **!** (not) variants of each operator means the opposite of the corresponding operator without the exclamation. If either operand is a floating-point NaN, the positive operators report false. If either operand of the not operators is a NaN, then the operator reports true.
**==** **!=** **===** **!==** | left | The **===** is identity, for pointer types to distinguish between a class-defined equality and an actual pointer compare. The **!==** operator is _not identical_.
**&** | left
**^** | left
**\|** | left
**&&** | left
**\|\|** | left
**new** **delete** | left | Binary new and delete operators take a type expression and possible constructor as a unary **new** and **delete** would, but take a left-hand argument that is a _memory allocator_.
**=** **+=** **-=** **\*=** **/=** **%=** **&=** **^=** **\|=** **<<=** **>>=** **>>>=** | right | The **>>>=** operator is a shift-assignment in which the left-hand operand does an unsigned right shift in-place, even if the integral tpye on the left is signed.

## Terms

 | Production
---- | ----
_term_:	|	  _atom_
			| _term_ **++**
			| _term_ **--**
			| _term_ **(** [ _parameter_list_ ] **)**
			| _term_ **[** [ _expression_ ] **]** [ _value_initializer_list_ ]
			| _term_ **[** _expression_ **:** [ _expression_ ] **]**
			| _term_ **...**
			| _term_ **.** _identifier_
			| _term_ **. bytes**
_value_initializer_list_: | **{** [ _value_initializer_ [ **,** _value_initializer_ ] ... ] **}**
_value_initializer_: |	  _assignment_

## Atoms

 | Production
---- | ----
_atom_: |		  _identifier_
			| _integer_
			| _character_
			| _string_
			| _floating_point_
			| **this**
			| **super**
			| **true**
			| **false**
			| **null**
			| **(** _expression_ **)**
			| **class** _class_body_
			| **function** _term_ [ _block_ ]
_integer_: | _nonzero_ [ _digit_ ] ...
 | **0** [ _octal_ ] ...
 | **0x** _hex_digit_ [ _hex_digit_ ] ...
_nonzero_: | **1** \| **2** \| **3** \| **4** \| **5** \| **6** \| **7** \| *8** \| **9**
_digit_: | _nonzero_
| **0**
_octal_: | **0** \| **1** \| **2** \| **3** \| **4** \| **5** \| **6** \| **7**
_hex_digit_: | _digit_
 | **a** \| **b** \| **c** \| **d** \| **e** \| **f** \| **A** \| **B** \| **C** \| **D** \| **E** \| **F**
_character_: | **'** _any_character_ **'**
 | **'** _escape_ **'**
_string_" | **"** [ _any_character_ \| _escape_ ] ... **"**
_escape_: | **\\a**
 | **\\b**
 | **\\f**
 | **\\n**
 | **\\r**
 | **\\t**
 | **\\v**
 | **\\0** _octal_
 | **\\0x** _hex_digit_ [ _hex_digit_ ] ...
 | **\\0X** _hex_digit_ [ _hex_digit_ ] ...
 | **\\u** _hex_digit_ [ _hex_digit_ ] ...
 | **\\U** _hex_digit_ [ _hex_digit_ ] ...

## Annotations