# C++ template based GoF Template Method Pattern
This project is intended to be used as an area to experiment with the C++ template based (CRTP) implementation of the GoF Template Method Pattern.

There are Template Methods, Hook Methods, pure abstract Hook Methods, i.e. Factory Methods, overloaded HookMethods and Hook Template Methods and even static HookMethods. There is also a non polymorphic NonHookMethod().

They are called in the **base-class**
[Implementation ](https://github.com/GerdHirsch/Cpp-TemplateFactoryMethod/blob/master/TemplateFactoryMethod/src/Implementation.h)
in `TemplateMethod()` and in the **derived-class** 
[`Application`](https://github.com/GerdHirsch/Cpp-TemplateFactoryMethod/blob/master/TemplateFactoryMethod/src/Application.h) 
in `TemplateHookMethod()`. It demonstrates the polymorphic use of non virtual operations in different contexts:
1. context of base-class
2. context of derived-class
## base-class demonstrates
* how to access the context of the **derived-class** (`This()->`) to call polymorphic methods by name shadowing, which is the static polymorphic way to call methods.

The `TemplateMethod()`demonstrates:
call of ( all static / non static)
* a non polymorphic method via `this->`
* a polymorphic method via `This()->`
* a non polymorphic overridden method, don´t do this at home!
* a redefined polymorphic method
* a non redefined polymorphic method (indeed, calls base_type::method)
* a pure abstract defined polymorphic method
* a polymorphic template method (TemplateHookMethod)

To redefine a non polymorphic method is never a good idea, regardless of dynamic or static polymorphism.
Because the effect is, you send the same message to the same object resulting in different effects, depending on the calling context: in dynamic context Base* or Derived* pointer, in static context using of `this` or `This()`.

## derived-class demonstrates 
* how to give access to protected and private members to the base-class (`friend class Implementation<Application>`)
* how to give access to shadowed names of base-class (using base_type::name)

**derived-class**
TemplateHookMethod demonstrates
call of (all static / non static)
* a pure abstract method (cause it´s not declared in base-type)
* method only defined in base-type
* method defined in base-type and this-type (overridden)
* call of base-type::method of overridden method 



Try to redefine different methods, Application specific types and use it in the base type, multiple base classes, and so on... and learn from the output.


The project
[Visitor](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki)
and project [Layers](https://github.com/GerdHirsch/Layers)
are based on the technique described here in this repository.

# Definitions
## Hook Methods
Hook Methods are variation points, the hot spots of the design. They can be overridden to redefine behavior of a specialization. They are typically are protected or private! Because they must not be used outside of the context the are intended to.

Some of them have default implementaions, some are abstract and must be overridden.
## Template Methods 
Template Methods define a step by step procedure or algorithm in terms of Hook Methods.They typically cannot be overridden.
## Template Hook Methods
define a step by step procedure like Template Methods, but can be overridden to insert a special step or to remove one.

