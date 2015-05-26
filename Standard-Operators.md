This section describes the standard set of operators offered by *XtraLiteTemplates* library. Please note that the standard operator set is in use by the two standard dialects: [[Standard Dialect]] and [[Code Monkey Dialect]].

Any other dialect can make use of these operators by registering them with the [Interpreter](https://github.com/pavkam/XtraLiteTemplates/blob/master/XtraLiteTemplates/Evaluation/Interpreter.cs).

### Operands and Primitive Type ###
The expression evaluation engine in *XtraLiteTemplates* operates on un-typed objects. In order to accommodate this
implementation and still provide meaningful results, all standard operators will convert those objects to whatever data type is suited for the operation.

There are five basic data types that can be operated upon: `Undefined`, `Boolean`, `String`, `Number` and `Object`. A special 6th type exists but is not actively used by the operators: `Sequence`.

The table below lists a few sample conversions between the primitive types. *Note that any object converts to `string` and the actual results of that conversion depend on many factors (including the selected culture)*:

|Type/Type|Boolean|String|Number|Sequence|
|-----|-------|------|------|--------|
|`Undefined`|`false`|"Undefined"|0|`Undefined`|
|false (Boolean)|`false`|"False"|0|[false]|
|`true` (Boolean)|`true`|"True"|1|[true]|
|"" (String)|`false`|""|`NaN`|[]|
|"..." (String)|`true`|"..."|`NaN`|[.,.,.]|
|"NaN" (String)|`true`|"NaN"|`NaN`|[N,a,N]|
|"Infinite" (String)|`true`|"Infinite"|`NaN`|[I,n,f,i,n,i,t,e]|
|0 (Number)|`false`|"0"|0|[0]|
|199.55 (Number)|`true`|"199.55"|199.55|[199.55]|
|`Infinite` (Number)|`false`|"Infinite"|`Infinite`|[`Infinite`]|
|`NaN` (Number)|`false`|"NaN"|`NaN`|[`NaN`]|

### Arithmetic Operators ###
Arithmetic operators convert all operands to numbers beforehand. The only exception is the *Sum* (`+`) operator, which will use string concatenation if one of the operands is a `String`. The unary `+` operator can be used to convert any operand to `Number`.

|Operator|Symbol|Type|
|--------|:----:|:--:|
|Neutral|`+`|Unary|
|Negate|`-`|Unary|
|Addition|`+`|Binary|
|Subtraction|`-`|Binary|
|Multiplication|`*`|Binary|
|Division|`/`|Binary|
|Modulus|`%`|Binary|

### Bitwise Operators ###

Bitwise operators convert the numeric operands to 32-bit integers beforehand. All non-numeric operands are initially converted to numbers and then to 32-bit integers. Hacks such as `variable >> 0` or `~~variable` can help one to convert an operand to an 32-bit integer.

|Operator|Symbol|Type|
|--------|:----:|:--:|
|Two's Complement|`~`|Unary|
|And|`&&`|Binary|
|Or|`||`|Binary|
|Exclusive Or|`^`|Binary|
|Shift Left|`<<`|Binary|
|Shift Right|`>>`|Binary|

### Logical Operators ###

Logical operators convert their operands to `Boolean` data-type beforehand.

|Operator|Symbol|Type|
|--------|:----:|:--:|
|Not|`!`|Unary|
|And|`&`|Binary|
|Or|`|`|Binary|

Both `&`and `|` operators support short-circuit logical evaluation.

### Relational Operators ###

Relational operators operate on two data-types: `String` and `Number`. If at least one of the operands is a `String`, the second is converted to `String`, and a string comparison is performed. Otherwise both operands are converted to `Number` and a numeric comparison is performed.

|Operator|Symbol|Type|
|--------|:----:|:--:|
|Equal|`==`|Binary|
|Not Equals|`!=`|Binary|
|Greater Than|`>`|Binary|
|Greater Than Or Equal|`>=`|Binary|
|Less Than|`<`|Binary|
|Less Than Or Equal|`=<`|Binary|

### Special Operators ###

|Operator|Symbol|Type|Notes|
|--------|:----:|:--:|:----:
|Format|`:`|Binary|Formats an operand with a given format string. Example `100.56:'N'` of `amount : 'D6'`. Format strings are standard .NET format strings that apply to their specific type.|
|Sequence|`..`|Binary|Generates a sequence of numbers given a `min` and a `max`. Requires that `min` is less than `max`. Example: `1..20` will generate a sequence from *1* to *20* (inclusive). Useful for iterative constructs such as `{FOR EACH index IN 1..200}`|
|New Group|`(`|Unary|Starts a new group that resets the current precedence tree. Example: `(1 + 3) * 5`.|
|Close Group|`)`|*|Closes the current group.|
|Group Separator|`,`|Binary|Acts as a sub-group delimiter. Example: `(1,2,3)`. If present, the group will evaluate to a sequence whose elements are each delimited sub-group. For example this is valid: `{FOR ITEM IN (var1, 100, var2 +10)}`|
|Member Access|`.`|Binary|Retrieves the value of an object's property. Example: `"hello".Length` or `Order.Customer.FirstName`.|