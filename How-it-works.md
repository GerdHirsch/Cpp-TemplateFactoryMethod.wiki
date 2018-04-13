# CRTP Corriously Recuring Template Pattern
this is a strage name, but it means inherit from a template and the argument is you!

`class Application : public Implementation<Application>{..};`

# Name shadowing vs. virtual
The derived type `Application `is known at compile-time in the base-class `Implementation `via template parameter `ConcreteApplication`. Hence `this `can be static casted: `static_cast<ConcreteApplication>(this)` done in Method `This()`.

To access a member of a template use `this->`, but `this `is the scope of the class where it´s used, in this case `Implementation<Application>`. To access a member of the derived class `Application`, use `This()->` which casts `this ` to Application as described above.