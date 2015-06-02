## File Structure

_file_:                   _statement_list_

_statement-list_:
			  _statement_  
			| _statement-list_ _statement_

_statement-list_ _opt_:
			  /* empty */  
			| _statement-list_
			
The top-level structure of a Parasol source file is a sequence of _statements_.

Note that the statements can include executable code expressions as well as declarations with initializers.
The executable code that appears at the file level is performed in lexical order within each file.

The designated _main file_ of a Parasol application will have its top-level code performed last of all files.
Otherwise, the order of execution of top-level code in supporting files is unspecified.
In general, top-level code should not rely on initialization code having run in another file.

If the main file contains a function named **main** that takes a single array-of-string argument and returns an int value, that function is called after all top-level code has been executed.
The parameters do not include the name of the program being invoked.

## Statements

_statement_:	  **;**  
		| _expression_ **;**  
		| _expression_ _catch_clause_  
		| _block_  
		| _visibility declaration_  
		| _declaration_  
		| **break ;**  
		| **case** _expression_ **:** _statement_  
		| **continue ;**  
		| **default :** _statement_  
		| **do** _statement_ **while (** _expression_ **) ;**  
		| **for (** _expression opt_ **;** _expression opt_ **;** _expression opt_ **)** _statement_  
		| FOR LEFT_PARENTHESIS expression IDENTIFIER COLON expression RIGHT_PARENTHESIS statement  
		| FOR LEFT_PARENTHESIS expression IDENTIFIER EQUALS expression SEMI_COLON expression_opt   SEMI_COLON expression_opt RIGHT_PARENTHESIS statement
		| IF LEFT_PARENTHESIS expression RIGHT_PARENTHESIS statement else_opt  
		| RETURN expression_opt SEMI_COLON  
		| SWITCH LEFT_PARENTHESIS expression RIGHT_PARENTHESIS statement  
		| THROW expression SEMI_COLON  
		| TRY block catch_clause  
		| WHILE LEFT_PARENTHESIS expression RIGHT_PARENTHESIS statement  
		| import  
		| **namespace** _namespace_ **;**  



## Namespaces

## Declarations

## Classes

## Enums

## Control Flow

## Expressions

## Terms

## Atoms

## Annotations