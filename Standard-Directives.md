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

##### Preserve Formatting (`{PREFORMATTED}...{END}`) #####
> **`{PRE}...{END}` in [[Code Monkey Dialect]]**

Instructs the evaluation context to keep the original formatting of the evaluated inner text. Standard dialects by default will strip all adjacent white-spaces and new-line characters. This directive will instruct the dialect to keep the original formatting of un-parsed text blocks.

Examples: 
* ```{PREFORMATTED}    1    {END}``` will output *"    1    "*, othewise it would have been *" 1 "*


##### Conditional Evaluation (`{IF $ THEN}...{END}`) #####
> **`{IF $}...{END}` in [[Code Monkey Dialect]]**

A compound directive consisting of two directives. The purpose of this directive is to allow conditional evaluation of a template's part if a given expression evaluates to `true`.

Examples: 
* `{IF ShowTestBanner THEN}This is a test version ({Version}) of the application. Use with care!{END}`. 
* `{IF Customer.Title}{Customer.Title}{END}` represents the long version of using the conditional interpolation directive.

##### Conditional Evaluation with Alternative (`{IF $ THEN}...{ELSE}...{END}`) #####
> **`{IF $}...{ELSE}...{END}` in [[Code Monkey Dialect]]**

Similar to conditional evaluation directive (`{IF $ THEN}...{END}`) but allows for an alternative evaluation path.

Examples: 
* `{IF IsTest THEN}This is STAGING!{ELSE}This is RELEASE!{END}`.
* `{IF Age < 18 THEN}Parent will be required at the gate.{ELSE}Have all the booze you like{END}`.

##### Unconditional Repeat (`{REPEAT $ TIMES}...{END}`) #####
> **Not available in [[Code Monkey Dialect]]**

Evaluates the contents of the directive for a given amount of iterations. The supplied expression is expected to evaluate to a 32-bit number. Any other data-type will be converted to a 32-bit number using the standard conversion rules (see [[Standard Operators]] for more details).

Examples: 
* `{REPEAT 10 TIMES}={END}` will output *"=========="*.
* `{REPEAT 1.99 TIMES}Repeat{END}` will output *"Repeat"*. The `Number` is truncated to a 32-bit value.
* `{REPEAT "a" TIMES}Hello{END}` will not evaluate.

##### Declaring Temporary Variable (`{USING ? AS $}...{END}`) #####
> **`{? AS $}...{END}` in [[Code Monkey Dialect]]**
> **Not available in [[Standard Dialect]]**

The supplied expression is added to the evaluation frame under the chosen name. The value becomes available to all child directives. In essence, this directive allows setting up a temporary variable.

Examples: 
* `{USING Name AS 'Johnny Bravo'}Hello, {Name}{END}` will output *"Hello, Johnny Bravo"*.
* `{SelfObjectMembers AS GetType().GetMembers()}{FOR Member IN SelfObjectMembers}{Member}{WITH},{END}{END}` will output all members in the `Self` object.

##### Sequence Enumeration (`{FOR EACH ? IN $}...{END}`) #####
> **`{FOR ? IN $}...{END}` in [[Code Monkey Dialect]]**

Evaluates the contents of the directive for each element of the provided sequence. The sequence is evaluated as part of the expression. Each element's value is then added to the evaluation frame under the chosen name. The value then becomes available to all child directives.

Examples: 
* `{FOR Index IN 1..3}{Index}{END}` will output *"123"*.
* `{FOR Name IN ('Hanna', 'John', 'Ellie')}{Name} {END}` will output *"Hanna John Ellie "*.
* `{FOR item IN 1}{item}{END}` will output *"1"*.
* `{FOR char IN "Hello"}{char}|{END}` will output *"H|e|l|l|o|"*.
* `{FOR item IN Undefined}{item}{END}` will not evaluate.

##### Sequence Enumeration With Optional Join (`{FOR EACH ? IN $}...{WITH}...{END}`) #####
> **Not available in [[Standard Dialect]]**

Very similar to Sequence Enumeration `{FOR EACH ? IN $}...{END}` directive with the added bonus of having an inter-evaluation join text. The contents between `{WITH}` and `{END}` are evaluated for each two elements and inserted between them.

Examples: 
* `{FOR Index IN 1..3}{Index}{WITH},{END}` will output *"1,2,3"*.
* `{FOR Name IN ('Hanna', 'John', 'Ellie')}{Name}{WITH} {END}` will output *"Hanna John Ellie"*.
* `{FOR item IN 1}{item}{WITH}+{END}` will output *"1"*.
* `{FOR char IN "Hello"}{char}{WITH}|{END}` will output *"H|e|l|l|o"*.
* `{FOR item IN Undefined}{item}{WITH},{END}` will not evaluate.

##### Short Form of Sequence Enumeration (`{FOR $}...{END}`) #####
> **Not available in [[Standard Dialect]]**

This directive is a short version of Sequence Enumeration directive (`{FOR EACH ? IN $}...{END}`). This is a more convenient version of the `{REPEAT $ TIMES}...{END}` directive. Instead of using `{REPEAT 10 TIME}...{END}`, one can type in `{FOR 1..10}...{END}` without actually needing to know each enumerated value.

Examples: 
* `{FOR 1..3}={END}` will output *"="*.
* `{FOR 'Hanna', 'John', 'Ellie'}...{END}` will output *"........."*.
* `{FOR 10}__{END}` will output *"__"*.
* `{FOR "Hello"}1{END}` will output *"11111"*.
* `{FOR Undefined}?{END}` will not evaluate.