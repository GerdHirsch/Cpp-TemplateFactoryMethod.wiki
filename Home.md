# C++ template based GoF Template Method Pattern
This project is intended to be used as an area to experiment with the C++ template based (CRTP) implementation of the GoF Template Method Pattern.

There are Template Methods, Hook Methods, pure abstract Hook Methods, i.e. Factory Methods, overloaded HookMethods and Hook Template Methods and even static HookMethods. 
They are called in the base-class 
[Implementation ](https://github.com/GerdHirsch/Cpp-TemplateFactoryMethod/blob/master/TemplateFactoryMethod/src/Implementation.h)
in `TemplateMethod()` and in the derived-class 
[`Application`](https://github.com/GerdHirsch/Cpp-TemplateFactoryMethod/blob/master/TemplateFactoryMethod/src/Application.h) 
in `TemplateHookMethod()`. It demonstrates the polymorphic use of non virtual operations in diffrent contexts.


Try to redefine different methods, Application specific types and use it in the base type, multiple base classes, and so on... and learn from the output.


The project
[Visitor](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki)
and project [Layers](https://github.com/GerdHirsch/Layers)
are based on the technique described here in this repository.

# Definitions
## Hook Methods
Hook Methods are variation points, the hot spots of the design. They can be overridden to redefine behavior of a specialization. They are typically are protected or private!

Some of them have default implementaions, some are abstract and must be overridden.
## Template Methods 
Template Methods define a step by step procedure or algorithm in terms of Hook Methods.They typically cannot be overridden.
## Template Hook Methods
define a step by step procedure like Template Methods, but can be overridden to insert a special step or to remove one.

