Allowing a class’s instances to be serialized can be as simple as adding the words
implements Serializable to its declaration. Because this is so easy to do, there
was a common misconception that serialization requires little effort on the part of
the programmer. The truth is far more complex. While the immediate cost to make
a class serializable can be negligible, the long-term costs are often substantial.

* A major cost of implementing Serializable is that it decreases the
flexibility to change a class’s implementation once it has been released.When
a class implements Serializable , its byte-stream encoding (or serialized form)
becomes part of its exported API. Once you distribute a class widely, you are
generally required to support the serialized form forever, just as you are required
to support all other parts of the exported API. If you do not make the effort to
design a custom serialized form but merely accept the default, the serialized form
will forever be tied to the class’s original internal representation. In other words, if
you accept the default serialized form, the class’s private and package-private
instance fields become part of its exported API, and the practice of minimizing
access to fields (Item 15) loses its effectiveness as a tool for information hiding.

* A second cost of implementing Serializable is that it increases the likeli-
hood of bugs and security holes (Item 85). Normally, objects are created with
constructors; serialization is an extralinguistic mechanism for creating objects.
Whether you accept the default behavior or override it, deserialization is a “hidden
constructor” with all of the same issues as other constructors. Because there is no
explicit constructor associated with deserialization, it is easy to forget that you
must ensure that it guarantees all of the invariants established by the constructors
and that it does not allow an attacker to gain access to the internals of the object
under construction. Relying on the default deserialization mechanism can easily
leave objects open to invariant corruption and illegal access (Item 88).

* A third cost of implementing Serializable is that it increases the testing
burden associated with releasing a new version of a class. When a serializable
class is revised, it is important to check that it is possible to serialize an instance in
the new release and deserialize it in old releases, and vice versa. The amount of
testing required is thus proportional to the product of the number of serializable
classes and the number of releases, which can be large. You must ensure both that
the serialization-deserialization process succeeds and that it results in a faithful
replica of the original object. The need for testing is reduced if a custom serialized
form is carefully designed when the class is first written (Items 87, 90).

Classes designed for inheritance (Item 19) should rarely implement
Serializable , and interfaces should rarely extend it. Violating this rule places
a substantial burden on anyone who extends the class or implements the interface.
There are times when it is appropriate to violate the rule. For example, if a class or
interface exists primarily to participate in a framework that requires all
participants to implement Serializable , then it may make sense for the class or
interface to implement or extend Serializable .

Inner classes (Item 24) should not implement Serializable . They use
compiler-generated synthetic fields to store references to enclosing instances and
to store values of local variables from enclosing scopes. How these fields corre-
spond to the class definition is unspecified, as are the names of anonymous and
local classes. Therefore, the default serialized form of an inner class is ill-defined.
A static member class can, however, implement Serializable .
