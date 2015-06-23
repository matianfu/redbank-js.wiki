A function has:

locals, lexicals, arguments, and 'this'

The former two are internal to function object, while the latter two are bound to function object when call is invoked.

this can be interpreted to several possibilities.

If the call is applied to an member expression, such as a.b() or a['b'], then 'this' is pointing to the 'object' of 'member expression'.

If the call is applied to an identifier, such as a(), the compiler firstly looks up the identifier in locals, arguments, and lexicals. If the identifier is interpreted locally, then this is either 'global object' or 'undefined', depending on if 'strict mode' is used.

If the identifier is not found locally. Then it falls back to object model. 'this' is set to global or undefined. if the global is set, the identifier is considered to be an property of the global object.