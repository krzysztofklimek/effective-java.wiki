Welcome to the effective-java book coverage (Joshua Bloch - Effective Java (3rd) - 2018)!


Items i didn't cover:
* Item 5: Prefer dependency injection to hardwiring resources
* Item 8:Avoid finalizers and cleaners
* Item 8:Avoid finalizers and cleaners

Short cover:
* Item 12: Always override toString: Providing a good toString implementation makes your class much more pleasant to use and makes systems using the class easier to debug. The toString method is automatically invoked when an object is passed to println, printf, the string concatenation operator, or assert, or is printed by a debugger. Even if you never call toString on an object, others may. For example, a component that has a reference to your object may include the string representation of the object in a logged error message. If you fail to override toString, the message may be all but useless. It makes no sense to write a toString method in a static utility class (Item 4). Nor should you write a toString method in most enum types (Item 34) because Java provides a perfectly good one for you. You should, however, write a toString method in any abstract class whose subclasses share a common string representation. For example, the toString methods on most collection implementations are inherited from the abstract collection classes.

