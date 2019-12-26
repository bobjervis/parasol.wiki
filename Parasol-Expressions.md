# Expressions

| | Production
---- | ----
_expression_:	|  _assignment_
|			| _expression_ **,** _assignment_
_assignment_:	|  _conditional_
|			| _assignment_ **=** _assignment_
|			| _assignment_ **+=** _assignment_
|			| _assignment_ **-=** _assignment_
|			| _assignment_ **\*=** _assignment_
|			| _assignment_ **/=** _assignment_
|			| _assignment_ **%=**  _assignment_
|			| _assignment_ **&=** _assignment_
|			| _assignment_ **^=** _assignment_
|			| _assignment_ **\|=** _assignment_
|			| _assignment_ **<<=** _assignment_
|			| _assignment_ **>>=** _assignment_
|			| _assignment_ **>>>=** _assignment_
_conditional_: |  _binary_
|			| _binary_ **?** expression **:** conditional
_binary_:		|  _unary_
|			| _binary_ * _binary_
|			| _binary_ **/** _binary_
|			| _binary_ **%**  _binary_
|			| _binary_ **+** _binary_
|			| _binary_ **-** _binary_
|			| _binary_ **<<** _binary_
|			| _binary_ **>>** _binary_
|			| _binary_ **>>>** _binary_
|			| _binary_ **..** _binary_
|			| _binary_ **==** _binary_
|			| _binary_ **!=** _binary_
|			| _binary_ **===** _binary_
|			| _binary_ **!==** _binary_
|			| _binary_ **<** _binary_
|			| _binary_ **>** _binary_
|			| _binary_ **>=** _binary_
|			| _binary_ **<=** _binary_
|			| _binary_ **<>** _binary_
|			| _binary_ **<>=** _binary_
|			| _binary_ **!>** _binary_
|			| _binary_ **!<** _binary_
|			| _binary_ **!>=** _binary_
|			| _binary_ **!<=** _binary_
|			| _binary_ **!<>** _binary_
|			| _binary_ **!<>=** _binary_
|			| _binary_ **&** _binary_
|			| _binary_ **^** _binary_
|			| _binary_ **\|** _binary_
|			| _binary_ **&&** _binary_
|			| _binary_ **\|\|** _binary_
|			| _binary_ **new** [ _placement_ ] _binary_
|			| _binary_ **delete** _binary_
_unary_:		|  _term_
| | _reduction_
|			| **+** _unary_
|			| **-** _unary_
|			| **~** _unary_
|			| **&** _unary_
|			| **!** _unary_
|			| **++** _unary_
|			| **--**_unary_
|			| **new** [ _placement_ ] _unary_
|			| **delete** _unary_
_placement_:		| **(** _expression_ **)**
_reduction_: | **+=** _unary_

Binary operators obey precedence that is not expressed in the above grammar.
The following table includes each binary operator.
Operators that appear in the same row have the same precedence.
All operators on the same row have the specified associativity.

For operators that are not found in C, special notes provide some indication of what the operators mean.

| Operator(s) | Associativity | Special Notes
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
**=** **+=** **-=** **\*=** **/=** **%=** **&=** **^=** **\|=** **<<=** **>>=** **>>>=** | right | The **>>>=** operator is a shift-assignment in which the left-hand operand does an unsigned right shift in-place, even if the integral type on the left is signed.

For an explanation of how types are assigned to expressions, see:

[Types in Expressions](https://github.com/bobjervis/parasol/wiki/Types-in-Expressions)

# Terms

| | Production
---- | ----
_term_:	|	  _atom_
|			| _term_ **++**
|			| _term_ **--**
|			| _term_ **(** [ _argument_list_ ] **)**
|			| _term_ **[** [ _expression_ ] **]**
|			| _term_ **[** _expression_ **:** [ _expression_ ] **]**
|			| _term_ **...**
|			| _term_ **.** _identifier_
|			| _term_ **. bytes**
|   | **[** [ _value_initializer_ [ **,** _value_initializer_ ] ... [ **,** ] ] **]**
|   | **{** [ _value_initializer_ [ **,** _value_initializer_ ] ... [ **,** ] ] **}**
_argument_list_: | _expression_ [ **,** _expression_ ] ...
_value_initializer_: |	  [ _assignment_ **:** ] _assignment_

# Atoms

| | Production
---- | ----
_atom_: |		  _identifier_
|			| _integer_
|			| _character_
|			| _string_
|			| _floating_point_
|			| **this**
|			| **super**
|			| **true**
|			| **false**
|			| **null**
|			| **(** _expression_ **)**
|			| **class** _class_body_
|			| **function** _term_ [ _block_ ]
_integer_: | _nonzero_ [ _digit_ ] ...
| | **0** [ _octal_ ] ...
| | **0x** _hex_digit_ [ _hex_digit_ ] ...
_nonzero_: | **1** \| **2** \| **3** \| **4** \| **5** \| **6** \| **7** \| **8** \| **9**
_digit_: | _nonzero_
| | **0**
_octal_: | **0** \| **1** \| **2** \| **3** \| **4** \| **5** \| **6** \| **7**
_hex_digit_: | _digit_
| | **a** \| **b** \| **c** \| **d** \| **e** \| **f** \| **A** \| **B** \| **C** \| **D** \| **E** \| **F**
_character_: | **'** _any_character_ **'**
| | **'** _escape_ **'**
_string_: | **"** [ _any_character_ \| _escape_ ] ... **"**
_escape_: | **\\a**
| | **\\b**
| | **\\f**
| | **\\n**
| | **\\r**
| | **\\t**
| | **\\v**
| | **\\0** _octal_
| | **\\x** _hex_digit_ [ _hex_digit_ ] ...
| | **\\X** _hex_digit_ [ _hex_digit_ ] ...
| | **\\u** _hex_digit_ [ _hex_digit_ ] ...
| | **\\U** _hex_digit_ [ _hex_digit_ ] ...
