# Definitions
## Hook Methods
Hook Methods are variation points, the hot spots of the design. They can be overridden to redefine behavior of a specialization. They are typically protected or private! Because they must not be used outside of the context they are intended to.

Some of them have default implementations, some are abstract and must be overridden.
## Template Methods 
Template Methods define a step by step procedure or algorithm in terms of Hook Methods.They typically cannot be overridden. They define in this way the invariant of the order of the steps of an algorithm.
## Template Hook Methods
define a step by step procedure like Template Methods, but can be overridden to insert special steps or to remove some.
Just to replace one, overridde the Hook-Method.

