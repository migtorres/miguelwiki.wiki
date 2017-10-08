* Super

When invoked Ruby sends a message  to the parent of the current object asking to invoke a method with the same name. It passes the same parameters that were passed to super.

_should be used in initialize_

* Modules

A module can't have instances, because a module is not a class. But we can include a model in a class definition.
When included module methods become instance methods.

include: for modules
require: for files