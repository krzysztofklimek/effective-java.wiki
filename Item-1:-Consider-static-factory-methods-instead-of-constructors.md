### Advantages of static factory method:
* unlike constructors, they have names
* unlike constructors, they are not required to create a new object each time they’re invoked
* unlike constructors, they can return an object of any subtype of their return type
* the class of the returned object can vary from call to call as a function of the input parameters
* class of the returned object need not exist when the class containing the method is written

### Disadvantages of static factory method:
* the main limitation of providing only static factory methods is that classes without public or protected constructors cannot be subclassed
* a second shortcoming of static factory methods is that they are hard for programmers to find