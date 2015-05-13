在Javascript设计中，一切皆对象，包括Function也是对象；但Javascript的Function既不同于C的Function指针，也不完全等同于C++的Functor；所以在本文档中首先说一下Function，然后再介绍更加泛化的Object。

Javascript的Function创建有两个阶段，第一个是在函数声明时，第二个是在函数调用时；在两个过程中均有涉及对象的创建和绑定过程。

```Javascript
var a = function(x) { console.log("hello " + x) }
a("world")
```

第一句是函数声明，在assign给变量a时，发生的动作是：

1. 创建一个Function类型的Object
2. 在Interpreter内绑定ast执行节点
3. 绑定Scope chain，Scope Chain指的是该function的parent function (container function)的Scope，以及parent的parent的Scope，一直到Global scope；

第二句是函数调用，在调用时，发生的动作是：

1. 创建当前函数对象的Scope
2. 将Scope内所有变量初始化为undefined
3. 绑定this变量
4. 赋值参数列表

....待续



