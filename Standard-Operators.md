This section describes the standard set of operators offered by *XtraLiteTemplates* library. Please note that the standard operator set is in use by the two standard dialects: [[Standard Dialect]] and [[Code Monkey Dialect]].

Any other dialect can make use of these operators by registering them with the [[Interpreter]].

### Operands and Primitive Type ###
The expression evaluation engine in *XtraLiteTemplates* operates on un-typed objects. In order to accommodate this
implementation and still provide meaningful results, all standard operators will convert those objects to whatever data type is suited for the operation.

There are five basic data types that can be operated upon: `Undefined`, `Boolean`, `String`, `Number` and `Object`. A special 6th type exists but is not actively used by the operators: `Sequence`.

The table below lists a few sample conversions between the primitive types. *Note that any object converts to `string` and the actual results of that conversion depend on many factors (including the selected culture)*:

|Type/Type|Boolean|String|Number|Sequence|
|-----|-------|------|------|--------|
|`Undefined`|false|"Undefined"|0|`Undefined`|
|false (Boolean)|false|"False"|0|[false]|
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

|Operator|Symbol|Type|Description|
|--------|:----:|:--:|----------:|
|Neutral|+|Unary|Operator has no effect on numeric operands. All other operand types will be converted to their numeric value|
|Negate|-|Unary|Toggles the sign of numeric operands (positive numbers turn to negative and vice-versa). Non-numeric operands will be converted to numbers beforehand.|
|Addition|+|Binary|If any of the operands is a string, string concatenation is performed, otherwise the operands are converted to numbers and summed.|
|Subtraction|-|Binary|Operands are converted to numbers and subtracted.|
|Multiplication|*|Binary|Operands are converted to numbers and multiplied.|
|Division|/|Binary|Operands are converted to numbers and multiplied.|
|Modulus|%|Binary|Operands are converted to numbers and the modulus operation is evaluated.|