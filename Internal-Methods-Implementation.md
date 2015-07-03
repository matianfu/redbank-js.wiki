## `[[GetProperty]]`

### ECMA definition

SpecOp (propertyName) -> Undefined or Property Descriptor`

Returns the fully populated Property Descriptor of the named property of this object, or undefined if absent.`

### Usage

This function are called in the following abstract methods:

`8.7.1 GetValue`
`8.7.2 PutValue`
`8.12.3 Get`
`8.12.4 CanPut`
`8.12.5 Put`
`8.12.6 HasProperty`
`10.5 Declaration Binding Instantiation`

### Modification

Parameter P is an interned string value.

Returns 0 for undefined or (redbank specific) property object.