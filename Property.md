Property is an independent (non-JS) object in Red Bank. It has the following fields:

type : 'property'

parent : the Object id

child : the referenced Object id

nextInObject : used to chain the property into an linked list in (JS) object.

nextInSlot: used to chain the properties into an linked list in property hash table.

Noting that the property could be dangling. A dangling property have parent set, but no child (set to zero), which means the property doesn't exist.



