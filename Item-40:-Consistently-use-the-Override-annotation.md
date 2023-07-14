The Java libraries contain several annotation types. For the typical programmer, the most important of these is @Override . This annotation can be used only on method declarations, and it indicates that the annotated method declaration overrides a declaration in a supertype. If you consistently use this annotation, it will protect you from a large class of nefarious bugs.
```
public boolean equals(Bigram b) {
    return b.first == first && b.second == second;
}
```
Unfortunately, programmer of code above failed to override `equals`, overloading it instead (Item 52). To override `Object.equals`, you must define an equals method whose parameter is of type `Object`, but the parameter of Bigram ’s equals method is not of type `Object`, so Bigram inherits the equals method from `Object`. This equals method tests for object identity, just like the `==` operator.

Luckily, the compiler can help you find this error, but only if you help it by telling it that you intend to override `Object.equals`. To do this, annotate `Bigram.equals` with `@Override`, as shown here:
```
@Override public boolean equals(Bigram b) {
    return b.first == first && b.second == second;
}
```
If you insert this annotation and try to recompile the program, the compiler will generate an error message like this:
```
Bigram.java:10: method does not override or implement a method
from a supertype
@Override public boolean equals(Bigram b) {
^
```
Therefore, you should use the Override annotation on every method declaration that you believe to override a superclass declaration. There is one minor exception to this rule. If you are writing a class that is not labeled abstract and you believe that it overrides an abstract method in its superclass, you needn’t bother putting the Override annotation on that method. In a class that is not declared abstract, the compiler will emit an error message if you fail to override an abstract superclass method. However, you might wish to draw attention to all of the methods in your class that override superclass methods, in which case you should feel free to annotate these methods too. Most IDEs can be set to insert Override annotations automatically when you elect to override a method.

The Override annotation may be used on method declarations that override declarations from interfaces as well as classes. With the advent of default methods, it is good practice to use `Override` on concrete implementations of interface methods to ensure that the signature is correct. If you know that an interface does not have default methods, you may choose to omit Override annotations on concrete implementations of interface methods to reduce clutter.

In summary, the compiler can protect you from a great many errors if you use the `Override` annotation on every method declaration that you believe to override a supertype declaration, with one exception. In concrete classes, you need not annotate methods that you believe to override abstract method declarations (though it is not harmful to do so).