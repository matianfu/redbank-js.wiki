Now, Red Bank does reference counting in a highly abstract way.

All objects, including both Javascript Objects and non-Javascript Objects, are all reference-counted.

``` javascript

var property = {
    type : 'property',
    OUT : {
      child : child,
      name : name,
      nextInObject : 0,
      nextInSlot : 0,
    },
    IN : {
      count : 0,
      referrer : []
    },
    ...
    ...
}
```