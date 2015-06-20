In Javascript, Array is a one-for-all collection data structure.

It has all operations for various different collection class, including:

1. random access by index, like an array
2. for in traversal like linked list
3. push/pop or shift/unshift like an stack
4. unshift/push like a fifo or shift/pop in the reversed direction
5. insert/erase/splice like a tree

In the terms of grammer, it 'hijacked' some property names, that is, the string that can be parsed to zero or an positive integer. The object should have a mark something like 'isArray' to allow this hijacking to work. Otherwise, all property names should be interpreted as literal string.

Since Red Bank is targetted as memory constraint device, using C array to implement JS Array is definitely not a choice.

A linked list, with each node has a fixed (or power of 2) size buffer, should be used as underlying data structure. To improve the performance further, a tree should be organized from the linked list. Two reference design can meet this requirements:

segmented array or AVL array. Both fits.

This implementation is based on the fact that we do not infer anything from context code. For example, if we are sure the array is only used as indexed array, a real array would have far better performance. The code can accordingly compile Array into different data types. But for now, let's pretend to be happy with the one-rule-them-all solution. O(logN) for any operation isn't bad.