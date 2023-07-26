Java has a two-part type system, consisting of primitives, such as int , double , and
boolean , and reference types, such as String and List . Every primitive type has
a corresponding reference type, called a boxed primitive. The boxed primitives
corresponding to int , double , and boolean are Integer , Double , and Boolean .
As mentioned in Item 6, autoboxing and auto-unboxing blur but do not erase
the distinction between the primitive and boxed primitive types. There are real dif-
ferences between the two, and it’s important that you remain aware of which you
are using and that you choose carefully between them.

There are three major differences between primitives and boxed primitives.
First, primitives have only their values, whereas boxed primitives have identities
distinct from their values. In other words, two boxed primitive instances can have
the same value and different identities. Second, primitive types have only fully
functional values, whereas each boxed primitive type has one nonfunctional value,
which is null , in addition to all the functional values of the corresponding primi-
tive type. Last, primitives are more time- and space-efficient than boxed primitives.
All three of these differences can get you into real trouble if you aren’t careful.

When comparing autoboxed values `<` and `>` force unboxing, but `==` wokrs on objects, so it compares references.

So when should you use boxed primitives? They have several legitimate uses.
The first is as elements, keys, and values in collections. You can’t put primitives in
collections, so you’re forced to use boxed primitives. This is a special case of a
more general one. You must use boxed primitives as type parameters in
parameterized types and methods (Chapter 5), because the language does not
permit you to use primitives. For example, you cannot declare a variable to be of
type ThreadLocal<int> , so you must use ThreadLocal<Integer> instead.
Finally, you must use boxed primitives when making reflective method invocations
(Item 65).
