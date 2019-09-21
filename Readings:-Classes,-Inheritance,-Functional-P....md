### Context
Keyword 'this' has a context similar to a variable's scope. We can change context using .call(), .apply(), and .bind().
Call and apply work once, and bind saves the changed context.
Call takes for parameters the desired context and any params you need to pass through. Apply also takes desired context, but passed-through params need to be in an array.

### Inheritance
Delegation / Differential Inheritance:

- Classes, constructor functions, factory functions

- Checks for properties up the chain of prototypes the way variables check for values up the chain of scope.

- Method delegation can preserve memory resources because you only need one copy of each method to be shared by all instances.

Concatenative Inheritance / Cloning / Mixins:

- Object.assign() copies props to new object without a reference between them so they can be safely modified.

Functional Inheritance:

- Uses factory function + concatenative inheritance

- Functional Mixin: a function that extends and existing object's props
