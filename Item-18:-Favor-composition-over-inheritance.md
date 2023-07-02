As a reminder, this book uses the word “inheritance” to mean implementation inheritance (when one class extends another). The problems
discussed in this item do not apply to interface inheritance (when a class implements an interface or when one interface extends another).

Unlike method invocation, inheritance violates encapsulation. In other words, a subclass depends on the implementation details of its superclass for its proper function. The superclass’s implementation may change from release to release, and if it does, the subclass may break, even though its code has not been touched. As a consequence, a subclass must evolve in tandem with its superclass, unless the superclass’s authors have designed and documented it specifically for the purpose of being extended.

