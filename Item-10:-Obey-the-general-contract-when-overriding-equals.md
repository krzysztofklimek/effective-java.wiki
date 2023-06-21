Overriding the equals method seems simple, but there are many ways to get it wrong, and consequences can be dire. The easiest way to avoid problems is not to override the equals method, in which case each instance of the class is equal only to itself. This is the right thing to do if any of the following conditions apply:
* Each instance of the class is inherently unique. This is true for classes such as Thread that represent active entities rather than values. The equals implementation provided by Object has exactly the right behavior for these classes.
* There is no need for the class to provide a “logical equality” test. For example, java.util.regex.Pattern could have overridden equals to check whether two Pattern instances represented exactly the same regular expression, but the designers didn’t think that clients would need or want this functionality. Under these circumstances, the equals implementation inherited from Object is ideal.
* A superclass has already overridden equals, and the superclass behavior is appropriate for this class. For example, most `Set` implementations inherit their equals implementation from `AbstractSet`, `List` implementations from `AbstractList`, and `Map` implementations from `AbstractMap`.
* The class is private or package-private, and you are certain that its equals method will never be invoked.

When you override the equals method, you must adhere to its general contract. Here is the contract, from the specification for Object. The equals method implements an equivalence relation. It has these properties:
* Reflexive: For any non-null reference value x , `x.equals(x)` must return `true`.
* Symmetric: For any non-null reference values x and y, `x.equals(y)` must return true if and only if `y.equals(x)` returns `true`.
* Transitive: For any non-null reference values x , y , z , if `x.equals(y)` returns true and `y.equals(z)` returns `true`, then `x.equals(z)` must return `true`.
* Consistent: For any non-null reference values x and y , multiple invocations of `x.equals(y)` must consistently return true or consistently return false, provided no information used in equals comparisons is modified.
* For any non-null reference value x, `x.equals(null)` must return `false`.

Transitivity—The third requirement of the equals contract says that if one object is equal to a second and the second object is equal to a third, then the first object must be equal to the third. It turns out that this is a fundamental problem of equivalence relations in object-oriented languages. There is no way to extend an instantiable class and add a value component while preserving the equals contract, unless you’re willing to forgo the benefits of object-oriented abstraction.
```
// Broken - violates Liskov substitution principle (page 43)
@Override public boolean equals(Object o) {
    if (o == null || o.getClass() != getClass())
        return false;
    Point p = (Point) o;
    return p.x == x && p.y == y;
}
```
While there is no satisfactory way to extend an instantiable class and add a value component, there is a fine workaround: Follow the advice of Item 18,“Favor composition over inheritance.”

There are some classes in the Java platform libraries that do extend an instantiable class and add a value component. For example, `java.sql.Timestamp` extends `java.util.Date` and adds a nanoseconds field. The equals implementation for Timestamp does violate symmetry and can cause erratic behavior if Timestamp and Date objects are used in the same collection or are otherwise intermixed. This behavior of the Timestamp class was a mistake and should not be emulated.

Consistency—The fourth requirement of the equals contract says that if two objects are equal, they must remain equal for all time unless one (or both) of them is modified. Whether or not a class is immutable, do not write an equals method that depends on unreliable resources. It’s extremely difficult to satisfy the consistency requirement if you violate this prohibition. For example, `java.net.URL`’s equals method relies on comparison of the IP addresses of the hosts associated with the URLs. Translating a host name to an IP address can require network
access, and it isn’t guaranteed to yield the same results over time. This can cause the URL equals method to violate the equals contract and has caused problems in practice. The behavior of URL ’s equals method was a big mistake and should not be emulated. Unfortunately, it cannot be changed due to compatibility requirements. To avoid this sort of problem, equals methods should perform only deterministic computations on memory-resident objects.


Non-nullity—The final requirement lacks an official name, so I have taken the liberty of calling it “non-nullity.” It says that all objects must be unequal to null. While it is hard to imagine accidentally returning true in response to the invocation `o.equals(null)`, it isn’t hard to imagine accidentally throwing a `NullPointerException`. The general contract prohibits this. Many classes have equals methods that guard against it with an explicit test for null. This test is unnecessary. To test its argument for equality, the equals method must first cast its argument to an appropriate type so its accessors can be invoked or its fields accessed. Before doing the cast, the method must use the instanceof operator to check that its argument is of the correct type. If this type check were missing and the equals method were passed an argument of the wrong type, the equals method would throw a `ClassCastException`, which violates the equals contract. But the `instanceof` operator is specified to return false if its first operand is null , regardless of what type appears in the second operand. Therefore, the type check will return false if null is passed in, so you don’t need an explicit null check.



