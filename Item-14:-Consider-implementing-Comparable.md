Unlike the other methods discussed in this chapter, the `compareTo` method is not declared in Object. Rather, it is the sole method in the Comparable interface. It is similar in character to Object ’s equals method, except that it permits order comparisons in addition to simple equality comparisons, and it is generic. By implementing `Comparable`, a class indicates that its instances have a natural ordering. For example, the following program, which relies on the fact that String implements `Comparable`, prints an alphabetized list of its command-line arguments with duplicates eliminated:
```
public class WordList {
    public static void main(String[] args) {
        Set<String> s = new TreeSet<>();
        Collections.addAll(s, args);
        System.out.println(s);
    }
}
```
If you are writing a value class with an obvious natural ordering, such as alphabetical order, numerical order, or chronological order, you should implement the `Comparable` interface:
```
public interface Comparable<T> {
    int compareTo(T t);
}
```
The general contract of the `compareTo` method is similar to that of equals: Compares this object with the specified object for order. Returns a negative integer, zero, or a positive integer as this object is less than, equal to, or greater than the specified object. Throws `ClassCastException` if the specified object’s type prevents it from being compared to this object. In the following description, the notation sgn (expression) designates the mathematical signum function, which is defined to return - 1, 0, or 1, according to whether the value of expression is negative, zero, or positive.
* The implementor must ensure that `sgn(x.compareTo(y)) == -sgn(y.compareTo(x))` for all `x` and `y`. (This implies that `x.compareTo(y)` must throw an exception if and only if `y.compareTo(x)` throws an exception.)
* The implementor must also ensure that the relation is transitive: `(x.compareTo(y) > 0 && y.compareTo(z) > 0)` implies `x.compareTo(z) > 0`.
* Finally, the implementor must ensure that `x.compareTo(y) == 0` implies that `sgn(x.compareTo(z)) == sgn(y.compareTo(z))`, for all `z`.
* It is strongly recommended, but not required, that `(x.compareTo(y) == 0) == (x.equals(y))`. Generally speaking, any class that implements the `Comparable` interface and violates this condition should clearly indicate this fact. The recommended language is “Note: This class has a natural ordering that is inconsistent with equals.”

Just as a class that violates the `hashCode` contract can break other classes that depend on hashing, a class that violates the `compareTo` contract can break other classes that depend on comparison. Classes that depend on comparison include the sorted collections `TreeSet` and `TreeMap` and the utility classes Collections and Arrays , which contain searching and sorting algorithms.

The final paragraph of the `compareTo` contract, which is a strong suggestion rather than a true requirement, simply states that the equality test imposed by the `compareTo` method should generally return the same results as the equals method. If this provision is obeyed, the ordering imposed by the `compareTo` method is said to be consistent with equals . If it’s violated, the ordering is said to be inconsistent with equals . A class whose `compareTo` method imposes an order that is inconsistent with equals will still work, but sorted collections containing elements of the class may not obey the general contract of the appropriate collection interfaces (Collection , Set , or Map). This is because the general contracts for these interfaces are defined in terms of the equals method, but sorted collections use the equality test imposed by `compareTo` in place of `equals`. It is not a catastrophe if this happens, but it’s something to be aware of. For example, consider the `BigDecimal` class, whose `compareTo` method is inconsistent with `equals`. If you create an empty `HashSet` instance and then add `new BigDecimal("1.0")` and `new BigDecimal("1.00")`, the set will contain two elements because the two `BigDecimal` instances added to the set are unequal when compared using the equals method. If, however, you perform the same procedure using a `TreeSet` instead of a `HashSet`, the set will contain only one element because the two `BigDecimal` instances are equal when compared using the `compareTo` method.



In Java 8, the Comparator interface was outfitted with a set of comparator
construction methods, which enable fluent construction of comparators. These
comparators can then be used to implement a compareTo method, as required by
the Comparable interface. Many programmers prefer the conciseness of this
approach, though it does come at a modest performance cost. When using this
approach, consider using Java’s static import facility so you can refer to static
comparator construction methods by their simple names for clarity and brevity.
Here’s how the compareTo method for PhoneNumber looks using this approach:
```
// Comparable with comparator construction methods
private static final Comparator<PhoneNumber> COMPARATOR = 
        comparingInt((PhoneNumber pn) -> pn.areaCode)
          .thenComparingInt(pn -> pn.prefix)
          .thenComparingInt(pn -> pn.lineNum);

public int compareTo(PhoneNumber pn) {
    return COMPARATOR.compare(this, pn);
}
```
In the previous example, `comparingInt` takes a lambda () that extracts the area code from a `PhoneNumber` and returns a `Comparator<PhoneNumber>` that orders phone numbers according to their area codes. Note that the lambda explicitly specifies the type of its input parameter `(PhoneNumber pn)`. It turns out that in this situation, Java’s type inference isn’t powerful enough to figure the type out for itself, so we’re forced to help it in order to make the program compile. If two phone numbers have the same area code, we need to further refine the comparison, and that’s exactly what the second comparator construction method, `thenComparingInt`, does. It is an instance method on Comparator that takes an int key extractor function, and returns a comparator that first applies the original comparator and then uses the extracted key to break ties. You can stack up as many calls to `thenComparingInt` as you like, resulting in a lexicographic ordering. Note that we did not have to specify the parameter type of the key extractor function passed to either of the calls to `thenComparingInt`: Java’s type inference was smart enough to figure this one out for itself.

In summary, whenever you implement a value class that has a sensible ordering, you should have the class implement the Comparable interface so that its instances can be easily sorted, searched, and used in comparison-based collections. When comparing field values in the implementations of the `compareTo` methods, avoid the use of the `<` and `>` operators. Instead, use the static compare methods in the boxed primitive classes or the comparator construction methods in the `Comparator` interface (Java 7, static compare methods were added to all of Java’s boxed primitive classes. Use of the relational operators < and > in compareTo methods is verbose and error-prone and no longer recommended).

vomparable interface vs comparator interface
https://stackoverflow.com/questions/420223/what-is-the-difference-between-compare-and-compareto
