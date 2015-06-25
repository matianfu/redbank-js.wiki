Catch Block有一个参数，identifier，在重名时它的优先级最高，相当于Argument；

Catch Block可以嵌套；

Catch Block的实现需要一个副栈；

Catch Block的离开方式有多种，包括break, continue语句；在出现调转语句时需要沿着ast树向上爬，如果发现了离开Catch Block，需要恢复副栈状态。