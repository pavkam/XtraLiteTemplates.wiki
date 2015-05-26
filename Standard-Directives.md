This section lists all standard directives offered by *XtraLiteTemplates* library. Please note that the standard operator set is in use by the two standard dialects: [[Standard Dialect]] and [[Code Monkey Dialect]].

> Note, the exemplified directives are described using the *tag markup* as used by the library. The provided markup is just a reference default.

##### Interpolation (`{$}`) #####

The interpolation directive has an extremely simple function: to evaluate its component expression and write the result of the evaluation to the output.

Examples: 
* `{100}` will output *"100"*.
* `{"hello"}` will output *"hello"*.
* `{0 / 0}` will output *"NaN"*.
* `{Customer.FirstName + ' ' + Customer.LastName}` will output the value of the `FirstName` and `LastName` properties separated by a space. Same result can be obtained by writing this: `{Customer.FirstName} {Customer.LastName}`. Your choice!

##### Conditional Interpolation (`{$ IF $}`) #####

Similar to the standard interpolation directive (`{$}`) with the addition of a conditional element. The value of the first expression is interpolated only if the second one evaluates to `true`.

Examples: 
* `{"," IF CommaRequired}` will output *","* if variable `CommaRequired` evaluates to `true`.
* `{Customer.Title IF Customer.Title}` will output the contents of `Customer.Title` property if said property contains a non-empty string.

##### Conditional Evaluation (`{IF $ THEN}...{END}`) #####

A compound directive consisting of two directives. The purpose of this directive is to allow conditional evaluation of a template's part if a given expression evaluates to `true`.

Examples: 
* `{IF ShowTestBanner THEN}This is a test version ({Version}) of the application. Use with care!{END}`. 
* `{IF Customer.Title}{Customer.Title}{END}` represents the long version of using the conditional interpolation directive.

##### Conditional Evaluation with Alternative (`{IF $ THEN}...{ELSE}...{END}`) #####

Similar to conditional evaluation directive (`{IF $ THEN}...{END}`) but allows for an alternative evaluation path.

Examples: 
* `{IF IsTest THEN}This is STAGING!{ELSE}This is RELEASE!{END}`.
* `{IF Age < 18 THEN}Parent will be required at the gate.{ELSE}Have all the booze you like{END}`.

