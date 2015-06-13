Now, Red Bank does reference counting in an highly abstract way.

All objects, including Javascript Objects and non-Javascript Objects, are all reference-counted.

``` javascript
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
```