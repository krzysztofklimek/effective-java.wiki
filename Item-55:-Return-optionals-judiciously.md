Prior to Java 8, there were two approaches you could take when writing a method
that was unable to return a value under certain circumstances. Either you could
throw an exception, or you could return null (assuming the return type was an
object reference type). Neither of these approaches is perfect. Exceptions should
be reserved for exceptional conditions (Item 69), and throwing an exception is
expensive because the entire stack trace is captured when an exception is created.
Returning null doesn’t have these shortcomings, but it has its own. If a method
returns null , clients must contain special-case code to deal with the possibility of
a null return, unless the programmer can prove that a null return is impossible. If a
client neglects to check for a null return and stores a null return value away in
some data structure, a NullPointerException may result at some arbitrary time
in the future, at some place in the code that has nothing to do with the problem.

In Java 8, there is a third approach to writing methods that may not be able to
return a value. The Optional<T> class represents an immutable container that can
hold either a single non-null T reference or nothing at all. An optional that
contains nothing is said to be empty. A value is said to be present in an optional
that is not empty. An optional is essentially an immutable collection that can hold
at most one element. Optional<T> does not implement Collection<T> , but it
could in principle. An Optional -returning method is more flexible and easier to use than
one that throws an exception, and it is less error-prone than one that returns null .

All you have to do
is to create the optional with the appropriate static factory. In this program, we use
two: Optional.empty() returns an empty optional, and Optional.of(value)
returns an optional containing the given non-null value. It is a programming error
to pass null to Optional.of(value) . If you do this, the method responds by
throwing a NullPointerException . The Optional.ofNullable(value) method
accepts a possibly null value and returns an empty optional if null is passed in.
Never return a null value from an Optional -returning method: it defeats the
entire purpose of the facility.

So how do you choose to return an optional instead of returning a null or
throwing an exception? Optionals are similar in spirit to checked exceptions
(Item 71), in that they force the user of an API to confront the fact that there may
be no value returned. Throwing an unchecked exception or returning a null allows
the user to ignore this eventuality, with potentially dire consequences. However,
throwing a checked exception requires additional boilerplate code in the client.





