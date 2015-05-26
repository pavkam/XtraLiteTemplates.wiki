This section lists all standard directives offered by *XtraLiteTemplates* library. Please note that the standard operator set is in use by the two standard dialects: [[Standard Dialect]] and [[Code Monkey Dialect]].

Any other dialect can make use of these directives by registering them with the [[Interpreter]].


##### Interpolation (`{$}`) #####

The interpolation directive has an extremely simple function: to evaluate its component expression and write the result of the evaluation to the output.

Examples: 
* `{100}` will output a text: *"100"*
* `{"hello"}` will output a text: *"hello"*
* `{0 / 0}` will output a text: *"NaN"*
* `{Customer.FirstName + ' ' + Customer.LastName}` will output the value of the `FirstName` and `LastName` properties separated by a space. Same result can be obtained by writing this: `{Customer.FirstName} {Customer.LastName}`. Your choice!
