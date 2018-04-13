# CRTP Corriously Recuring Template Pattern
this is a strage name, but it means inherit from a template and the argument is you!

`class Application : public Implementation<Application>{..};`

# Name shadowing vs. virtual
The derived type `Application `is known at compile-time in the base-class `Implementation `via template parameter `ConcreteApplication`. Hence `this `can be static casted: `static_cast<ConcreteApplication>(this)` done in Method `This()`.

To access a member of a template use `this->`, but `this `is the scope of the class where it´s used, in this case `Implementation<Application>`. To access a member of the derived class `Application`, use `This()->` which casts `this ` to Application as described above.
Because `This()` is of type `Application*const`, the name resolution starts in that scope with the consequence, all names from the base-class are hidden, if the name is used in any way in Application. But with using base_type::name, it is possible to expand the scope, where the name is searched for, with `using base_type = Implementation<Application>;`

[Template Method Pattern with CRTP](https://github.com/GerdHirsch/Cpp-TemplateFactoryMethod/blob/master/TemplateFactoryMethod/TemplateFactoryMethodStaticPolimorphImplementationC%2B%2B.png)

![](https://github.com/GerdHirsch/Cpp-TemplateFactoryMethod/blob/master/TemplateFactoryMethod/TemplateFactoryMethodStaticPolimorphImplementationC%2B%2B.png)