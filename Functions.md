There are three types of functions in red bank or ecma script specification:

1. Native Function

Contrary to common sense (such as in Java etc.), ecma script specification defines the function object written in Javascript as the native function. In red bank, native function is always compiled into bytecode and executed within virtual machine by bytecode intepretter.

2. Host Function

Host function is the function object implemented in host language. In redbank-js, it is implemented in Javascript. In redbank-c, they are implemented in C. All built-in functions are host functions.

3. Abstract Function or Abstract Method

ecma script specification defines many abstract methods to explain to semantics and abstract operations. These abstract methods may not be strictly implemented.