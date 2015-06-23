Redbank vm use an array to store references to all objects, not only Javascript one.

Each object is referenced using its reference id, that is, the index in object reference array.

In JS version, there is an `Objects[]` in vm module. We call this array as Object Heap.

All objects, including Javascript objects and non-Javascript objects, are reference counted.

They have these common fields:

1. isJSObject
2. isPrimitive (for JSObject)
3. type
4. ref

There are following types:

## addr

addr is the address used for fetch, store, and assign instructions. For example, pushing an `addr` object onto stack first, which contains information where the target slot are referenced, say, local 0 or lexical 2, then issuing an `fetch` instruction, the vm should fetch the object from the referenced slot and put it onto stack (TOS).

addr object has two fields:

1. addrType

From where the target is addressed. The valid value includes LOCAL, PARAM, LEXICAL, OBJECT (GLOBAL).

2. value

if addrType is Local, Param, or Lexical, the value is an integer index; if addrType is Property, the value is a string.

1. Link

isJSObject : no

type : 'link'

Link is used to store lexical variables.

2. Property

isJSObject : no

type : 'property'

3. null

isJSObject : yes

isPrimitive : yes

type : 'null'

4. undefined

isJSObject : yes

isPrimitive : yes

type : 'undefined'

5. boolean

isJSObject : yes

isPrimitive : yes

type : 'boolean'

6. number

isJSObject : yes

isPrimitive : yes

type : 'number'

7. string

isJSObject : yes

isPrimitive : yes

type : 'string'

interned : yes or no

hash : hash value for interned string

8. javascript object

isJSObject : yes

isPrimitive : no

type : 'object'

9. javascript function

isJSObject : yes

isPrimitive : no

type : 'function'

native : yes or no

10. array, regexp, ....


