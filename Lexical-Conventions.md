Parasol programs consist of a set of one or more text source files, one of which is designated as the 'main file'.
Each source file consists of a stream of _tokens_ identified by a single forward pass over the source text possibly separated by runs of white space.
With a handful of exceptions, white space has no effect on tokenization other than to separate otherwise indistinguishable tokens.

Text may appear in any encoding, but the following documentation assumes some form of Unicode.
If your compiler does not support Unicode, it must describe how its supported character set is mapped to Unicode.
Parasol only assigns special meaning to Unicode characters in the 7-bit US-ASCII character range.
Currently all other Unicode characters are treated as identifier characters, allowing you to use extended alphabets and ideographs in your identifiers.

Use of Unicode code points that are classified as white space, digits or otherwise might share a glyph with an ASCII character is unwise.
Future revisions of this language specification may re-classify extended Unicode code points.

## Identifiers

An identifier is a sequence of one or more characters beginning with a letter or underline character.
Subsequent characters may be letters, digits or underlines.

An identifier can be of any length and all characters are significant.

### Escaped Identifiers

An arbitrary string of characters can be enclosed in grave accent (\`) characters to represent an identifier.
Between grave accents, backslash may appear as an escape and the resulting character is exactly as if the same escape sequence appeared in a string or character literal.

Identifiers enclosed in grave accent characters that are lexically identical to unenclosed identifiers are treated as the same identifier.

An unescaped newline character may not appear within an escaped identifier.

### Keywords

The following identifiers are treated as keywords and may not appear as normal identifiers unless they are escaped (using grave accents):

* abstract
* break
* bytes
* case
* class
* continue
* default
* delete
* do
* else
* enum
* extends
* false
* for
* function
* if
* implements
* import
* namespace
* new
* null
* private
* protected
* public
* return
* static
* super
* switch
* this
* true
* while

## Annotations

An unescaped identifier preceded by an at-sign (@) is an annotation.

## Special Tokens

These tokens are composed of one or more printable non-alphanumeric characters (the name of the token follows each character sequence):

* & Ampersand - either Address-of or Bitwise And
* && Logical And
* &= And assignment
* | Bitwise inclusive or
* |= Inclusive or assignment
* ^ Bitwise exclusive or
* ^= Exclusive or assignment
* + Plus
* += Plus assignment
* ++ Increment
* - Minus
* -= Minus assignment
* \-\- Decrement
* / Division
* /= Divide assignment
* % Remainder
* %= Remainder assignment
* * Asterisk - either Indirection or multiplication
* *= Multiply assignment
* , Comma
* ; Semi-colon
* : Colon
* ~ Bit complement
* . Dot
* .. Range
* ... Ellipsis
* == Equal
* === Identical
* < Less than
* <= Less than or equal
* <> Less than or greater than
* <>= Less than, greater than or equal (not a NaN)
* > Greater than
* >= Greater than or equal
* ! Logical Not
* != Not equal
* !== Not identical
* !< Not less than
* !<= Not less than or equal
* !<> Not less than or greater than
* !<>= Not less than, greater than or equal (is a NaN)
* !> Not greater than
* !>= Not greater than or equal
* ( Left parenthesis
* ) Right parenthesis
* [ Left square bracket
* ] Right square bracket
* { Left curly brace
* } Right curly brace

## Numbers

Numbers are sequences of one or more digits and other characters that comprise a single numeric value.
The type of a number depends on the form, value and context of the number itself.
Integer constants have some integral type and floating point numbers have some floating type.
Integer constants have the smallest signed integral type that can represent the constant's value.
Floating point numbers have the smallest floating type that can represent the constant's magnitude and will have a representation in the native numeric format closest in value to the exact value of the constant.
A floating point number with a type specifier (letter f) has float type and must be representable as a float.

### Decimal Integers

A sequence of one or more decimal digits beginning with a non-zero digits is a _decimal integer_.
The value of the constant is the decimal value of the digits.

### Hexadecimal Integers

A sequence of one or more hexadecimal digits (0-9, a-f or A-F) preceded by a 0x is a _hexadecimal integer_.
The value of the constant is the value of the digits following the 0x in the hexadecimal number system.

### Octal Integers

A sequence of one or more octal digits (0-7) beginning with a zero digit is an _octal integer_.
The value of the constant is the value of the digits in octal number system.

### Floating Point Numbers

A sequence of two or more decimal digits with a period (decimal point) contained between two of the digits followed by an optional exponent and/or an optional type specifier is a _floating point number_.
An exponent is the letter **e** or **E** followed by an optional plus (+) or minus (-) sign and one or more decimal digits.
A type specifier is the letter **f** or **F**.

## String Literals

A sequence of characters enclosed in quotation marks is a string literal.
Unescaped newline characters may not appear within a string literal.

## Character Literals

A sequence of characters enclosed in apostrophes is a character literal.
Unescaped newline characters may not appear within a character literal.

The text within a character literal may only represent a single character.
Thus the text can be a single character itself, or a single escape sequence that represents a character.

## Escape Sequences

Within string literals, character literals or escaped identifiers, the backslash character (\\) may be used to initiate an _escape sequence_.
Each escape sequence represents a single character.
Two escape sequences that produce the same Unicode code point are equivalent.

The following are the defined two-character escape sequences (and their equivalent ASCII character value):
* \\\\ Backslash
* \a Audible Bell
* \b Backspace
* \f Form Feed
* \n Newline
* \r Carriage Return
* \t Horizontal Tab
* \v Vertical Tab
* \" Quotation Mark
* \' Apostrophe
* \\` Grave Accent

Longer escape sequences begin with the following pair:
* \u _or_
* \U Unicode code point escape. The initial characters are followed by one or more hexadecimal digits. The value of the hexadecimal number must be a valid Unicode code point.
* \x _or_
* \X Hexadecimal escape. The initial characters are followed by one or more hexadecimal digits. The value of the hexadecimal number must be between 0 and 255 decimal.
* \0 _or_
* \1 _or_
* \2 _or_
* \3 _or_
* \4 _or_
* \5 _or_
* \6 _or_
* \7 Octal escape. The initial characters are followed by zero or more octal digits. The value of the octal number must be between 0 and 255 decimal.

A backslash character followed by a newline itself is a special escape sequence that represents no character at all.
Instead, it may appear within a literal to allow the literal to span two or more lines of text.

All other characters following a backslash are invalid escape sequences.

Any token containing an invalid escape sequence or a sequence whose value is out of range is an invalid token.
