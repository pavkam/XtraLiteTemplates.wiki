This section describes the properties and behavior of the [Code Monkey Dialect](https://github.com/pavkam/XtraLiteTemplates/blob/master/XtraLiteTemplates/Dialects/Standard/CodeMonkeyDialect.cs)

This dialect is a derivative of [[Standard Dialect]] with less emphasis on verbosity. It is designed for use by primarily be software developers (as a replacement for the good-old `String.Format`).

###### Core dialect characters: ######
* Tag start (`{`),
* Tag end (`}`),
* String literal start and end (`'`),
* String literal escape (`\`),
* Numeric literal decimal point (`culture specific`).

To insert a literal value of `{` a sequence of two consecutive `{{` characters is required.

###### The following operators are supposed by the standard dialect: ######
* Arithmetic neutral (`+`),
* Arithmetic negation (`-`),
* Arithmetic addition (`+`),
* Arithmetic subtraction (`-`),
* Arithmetic multiplication (`*`),
* Arithmetic division (`/`),
* Arithmetic modulo (`%`),
* Bitwise complement of two (`~`),
* Bitwise and (`&`),
* Bitwise or (`|`),
* Bitwise xor (`^`),
* Bitwise shift left (`<<`),
* Bitwise shift right (`>>`),
* Logical not (`!`),
* Logical and (`&&`),
* Logical or (`||`),
* Relational equals (`==`),
* Relational not equals (`!=`),
* Relational greater than (`>`),
* Relational greater than or equals (`>=`),
* Relational less than (`<`),
* Relational less than or equals (`<=`),
* Sequence (`..`),
* Format (`:`).

For more details see [[Standard Operators]].

###### The following expression flow characters are used in the standard dialect: ######
* Group open (`(`),
* Group close (`)`),
* Group separator (`,`),
* Member access (`.`).

For more details see [[Standard Operators]].

###### The following directives are supported: ######
* Interpolation (`{$}`),
* Conditional Interpolation (`{$ IF $}`),
* Preserve Formatting (`{PRE}...{END}`),
* Conditional Evaluation (`{IF $}...{END}`),
* Conditional Evaluation with Alternative (`{IF $}...{ELSE}...{END}`),
* Sequence Enumeration (`{FOR ? IN $}...{END}`).
* Sequence Enumeration (short form) (`{FOR $}...{END}`).
* Sequence Enumeration (with join) (`{FOR ? IN $}...{WITH}...{END}`).

For more details see [[Standard Directives]].

###### Un-parsed text default behavior ######
The default is to trim excessive white-space characters for all un-parsed text. That means that all non-space characters will be replaced by space characters, and all adjacent white-spaces will be trimmed.

The `{PRE}...{END}` directive can be used to disable this behavior for parts of the template.
 