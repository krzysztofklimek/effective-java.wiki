The six basic functional interfaces are summarized below:
![The six basic functional interfaces](https://github.com/krzysztofklimek/effective-java/blob/master/src/main/resources/images/i44.png)

There are also three variants of each of the six basic interfaces to operate on the
primitive types int , long , and double . Their names are derived from the basic
interfaces by prefixing them with a primitive type. So, for example, a predicate that
takes an int is an IntPredicate , and a binary operator that takes two long values
and returns a long is a LongBinaryOperator . None of these variant types is
parameterized except for the Function variants, which are parameterized by return
type. For example, LongFunction<int[]> takes a long and returns an int[] . There are nine additional variants of the Function interface, for use when the
result type is primitive. The source and result types always differ, because a func-
tion from a type to itself is a UnaryOperator . If both the source and result types are
primitive, prefix Function with Src To Result, for example LongToIntFunction
(six variants). If the source is a primitive and the result is an object reference, prefix
Function with <Src> ToObj , for example DoubleToObjFunction (three variants).
There are two-argument versions of the three basic functional interfaces for
which it makes sense to have them: BiPredicate<T,U> , BiFunction<T,U,R> ,
and BiConsumer<T,U> . There are also BiFunction variants returning the three
relevant primitive types: ToIntBiFunction<T,U> , ToLongBiFunction<T,U> , and
ToDoubleBiFunction<T,U> . There are two-argument variants of Consumer that
take one object reference and one primitive type: ObjDoubleConsumer<T> ,
ObjIntConsumer<T> , and ObjLongConsumer<T> . In total, there are nine two-
argument versions of the basic interfaces.
Finally, there is the BooleanSupplier interface, a variant of Supplier that
returns boolean values. This is the only explicit mention of the boolean type in
any of the standard functional interface names, but boolean return values are
supported via Predicate and its four variant forms. The BooleanSupplier
interface and the forty-two interfaces described in the previous paragraphs
account for all forty-three standard functional interfaces. Admittedly, this is a lot
to swallow, and not terribly orthogonal. On the other hand, the bulk of the
functional interfaces that you’ll need have been written for you and their names
are regular enough that you shouldn’t have too much trouble coming up with one
when you need it.

Most of the standard functional interfaces exist only to provide support for
primitive types. Don’t be tempted to use basic functional interfaces with boxed
primitives instead of primitive functional interfaces. While it works, it violates
the advice of Item 61, “prefer primitive types to boxed primitives.” The perfor-
mance consequences of using boxed primitives for bulk operations can be deadly.



