# Welcome to the effective-java book coverage (Joshua Bloch - Effective Java (3rd) - 2018)!

## Short cover:
### Item 1: Consider static factory methods instead of constructors: 
* Advantages of static factory method: 1. Unlike constructors, they have names. 2. Unlike constructors, they are not required to create a new object each time they’re invoked. 3. Unlike constructors, they can return an object of any subtype of their return type 4. The class of the returned object can vary from call to call as a function of the input parameters 5. Class of the returned object need not exist when the class containing the method is written
* Disadvantages of static factory method: 1. The main limitation of providing only static factory methods is that classes without public or protected constructors cannot be subclassed. 2. A second shortcoming of static factory methods is that they are hard for programmers to find

### Item 12: Always override toString: 
Providing a good `toString` implementation makes your class much more pleasant to use and makes systems using the class easier to debug. The `toString` method is automatically invoked when an object is passed to `println`, `printf`, the string concatenation operator, or `assert`, or is printed by a debugger. Even if you never call `toString` on an object, others may. For example, a component that has a reference to your object may include the string representation of the object in a logged error message. If you fail to override `toString`, the message may be all but useless. It makes no sense to write a `toString` method in a static utility class (Item 4). Nor should you write a `toString` method in most enum types (Item 34) because Java provides a perfectly good one for you. You should, however, write a `toString` method in any abstract class whose subclasses share a common string representation. For example, the `toString` methods on most collection implementations are inherited from the abstract collection classes. 

## Items i didn't cover:
* Item 5: Prefer dependency injection to hardwiring resources
* Item 8:Avoid finalizers and cleaners

