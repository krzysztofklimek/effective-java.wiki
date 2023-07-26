Item 51 says that you should use interfaces rather than classes as parameter types.
More generally, you should favor the use of interfaces over classes to refer to
objects. If appropriate interface types exist, then parameters, return values,
variables, and fields should all be declared using interface types. The only
time you really need to refer to an object’s class is when you’re creating it with a
constructor.

It is entirely appropriate to refer to an object by a class rather than an
interface if no appropriate interface exists. For example, consider value
classes, such as String and BigInteger . Value classes are rarely written with
multiple implementations in mind. They are often final and rarely have
corresponding interfaces. It is perfectly appropriate to use such a value class as a
parameter, variable, field, or return type.

A second case in which there is no appropriate interface type is that of objects
belonging to a framework whose fundamental types are classes rather than
interfaces. If an object belongs to such a class-based framework, it is preferable to
refer to it by the relevant base class, which is often abstract, rather than by its
implementation class. Many java.io classes such as OutputStream fall into this
category.

A final case in which there is no appropriate interface type is that of classes
that implement an interface but also provide extra methods not found in the
interface—for example, PriorityQueue has a comparator method that is not
present on the Queue interface. Such a class should be used to refer to its instances
only if the program relies on the extra methods, and this should be very rare.