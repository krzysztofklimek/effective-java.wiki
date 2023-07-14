The Java libraries contain several annotation types. For the typical programmer, the most important of these is @Override . This annotation can be used only on method declarations, and it indicates that the annotated method declaration overrides a declaration in a supertype. If you consistently use this annotation, it will protect you from a large class of nefarious bugs.
```
public boolean equals(Bigram b) {
    return b.first == first && b.second == second;
}
```
Unfortunately, programmer of code above failed to override `equals`, overloading it instead (Item 52). To override `Object.equals`, you must define an equals method whose parameter is of type `Object`, but the parameter of Bigram ’s equals method is not of type `Object`, so Bigram inherits the equals method from `Object`. This equals method tests for object identity, just like the `==` operator.