Prior to Java 8, there were two approaches you could take when writing a method that was unable to return a value under certain circumstances. Either you could throw an exception, or you could return null (assuming the return type was an object reference type). Neither of these approaches is perfect. Exceptions should be reserved for exceptional conditions (Item 69), and throwing an exception is
expensive because the entire stack trace is captured when an exception is created. Returning null doesn’t have these shortcomings, but it has its own. If a method returns null , clients must contain special-case code to deal with the possibility of a null return, unless the programmer can prove that a null return is impossible. If a client neglects to check for a null return and stores a null return value away in some data structure, a `NullPointerException` may result at some arbitrary time in the future, at some place in the code that has nothing to do with the problem.

In Java 8, there is a third approach to writing methods that may not be able to return a value. The `Optional<T>` class represents an immutable container that can hold either a single non-null `T` reference or nothing at all. An optional that contains nothing is said to be empty. A value is said to be present in an optional that is not empty. An optional is essentially an immutable collection that can hold at most one element. `Optional<T>` does not implement `Collection<T>`, but it could in principle. An Optional-returning method is more flexible and easier to use than one that throws an exception, and it is less error-prone than one that returns null .

All you have to do is to create the optional with the appropriate static factory. In this program, we use two: `Optional.empty()` returns an empty optional, and `Optional.of(value)` returns an optional containing the given non-null value. It is a programming error to pass null to `Optional.of(value)`. If you do this, the method responds by throwing a `NullPointerException`. The `Optional.ofNullable(value)` method accepts a possibly null value and returns an empty optional if null is passed in. Never return a null value from an Optional-returning method: it defeats the entire purpose of the facility.

So how do you choose to return an optional instead of returning a null or throwing an exception? `Optionals` are similar in spirit to checked exceptions (Item 71), in that they force the user of an API to confront the fact that there may be no value returned. Throwing an unchecked exception or returning a null allows the user to ignore this eventuality, with potentially dire consequences. However, throwing a checked exception requires additional boilerplate code in the client.

If a method returns an optional, the client gets to choose what action to take if
the method can’t return a value. You can specify a default value:
```
// Using an optional to provide a chosen default value
String lastWordInLexicon = max(words).orElse("No words...");
```
or you can throw any exception that is appropriate. Note that we pass in an
exception factory rather than an actual exception. This avoids the expense of
creating the exception unless it will actually be thrown:
```
// Using an optional to throw a chosen exception
Toy myToy = max(toys).orElseThrow(TemperTantrumException::new);
```

Not all return types benefit from the optional treatment. Container types,
including collections, maps, streams, arrays, and optionals should not be
wrapped in optionals. Rather than returning an empty Optional<List<T>> , you
should simply return an empty List<T> (Item 54). Returning the empty container
will eliminate the need for client code to process an optional. The ProcessHandle
class does have the arguments method, which returns Optional<String[]> , but
this method should be regarded as an anomaly that is not to be emulated.

So when should you declare a method to return Optional<T> rather than T ?
As a rule, you should declare a method to return Optional<T> if it might not
be able to return a result and clients will have to perform special processing if
no result is returned. That said, returning an Optional<T> is not without cost.

Returning an optional that contains a boxed primitive type is prohibitively
expensive compared to returning a primitive type because the optional has two
levels of boxing instead of zero. Therefore, the library designers saw fit to provide
analogues of Optional<T> for the primitive types int , long , and double . These
optional types are OptionalInt , OptionalLong , and OptionalDouble . They
contain most, but not all, of the methods on Optional<T> . Therefore, you should
never return an optional of a boxed primitive type, with the possible exception
of the “minor primitive types,” Boolean , Byte , Character , Short , and Float .

Thus far, we have discussed returning optionals and processing them after they
are returned. We have not discussed other possible uses, and that is because most
other uses of optionals are suspect. For example, you should never use optionals as
map values. If you do, you have two ways of expressing a key’s logical absence
from the map: either the key can be absent from the map, or it can be present and
map to an empty optional. This represents needless complexity with great
potential for confusion and errors. More generally, it is almost never appropriate
to use an optional as a key, value, or element in a collection or array.

This leaves a big question unanswered. Is it ever appropriate to store an
optional in an instance field? Often it’s a “bad smell”: it suggests that perhaps you
should have a subclass containing the optional fields. But sometimes it may be
justified. Consider the case of our NutritionFacts class in Item 2. A
NutritionFacts instance contains many fields that are not required. You can’t
have a subclass for every possible combination of these fields. Also, the fields
have primitive types, which make it awkward to express absence directly. The best
API for NutritionFacts would return an optional from the getter for each
optional field, so it makes good sense to simply store those optionals as fields in
the object.

In summary, if you find yourself writing a method that can’t always return a
value and you believe it is important that users of the method consider this
possibility every time they call it, then you should probably return an optional.
You should, however, be aware that there are real performance consequences
associated with returning optionals; for performance-critical methods, it may be
better to return a null or throw an exception. Finally, you should rarely use an
optional in any other capacity than as a return value.