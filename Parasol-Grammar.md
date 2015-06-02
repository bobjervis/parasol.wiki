## File Structure

Rule | Production
------ | ------
_file_:   |                _statement-list_
_statement-list_: |	  _statement_  
		| _statement-list_ _statement_ 
 _statement-list_ _opt_: | _\*empty\*_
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

Rule | Production 
---- | ----
_statement_:	|  **;**  
		| _expression_ **;**  
		| _expression_ _catch-clause_  
		| _block_  
		| _visibility declaration_  
		| _declaration_  
		| **break ;**  
		| **case** _expression_ **:** _statement_  
		| **continue ;**  
		| **default :** _statement_  
		| **do** _statement_ **while (** _expression_ **) ;**  
		| **for (** _expression opt_ **;** _expression opt_ **;** _expression opt_ **)** _statement_  
		| **for (** _expression identifier_ **:** _expression_ **)** _statement_  
		| **for (** _expression identifier_ **=** _expression_ **;** _expression opt_ **;** _expression opt_ **)** _statement_  
		| **if (** _expression_ **)** _statement else opt_  
		| **return** _expression opt_ **;**  
		| **switch (** _expression_ **)** _statement_  
		| **throw** _expression_ **;**  
		| **try** _block catch-clause_  
		| **while (** _expression_ **)** _statement_  
		| _import_  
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