An attribute that distinguishes expert programmers from less experienced ones is that experts strive for and usually achieve a high degree of code reuse. Exceptions are no exception to the rule that code reuse is a good thing. The Java libraries provide a set of exceptions that covers most of the exception-throwing needs of most APIs. Reusing standard exceptions has several benefits. Chief among them is that it
makes your API easier to learn and use because it matches the established conventions that programmers are already familiar with. A close second is that programs using your API are easier to read because they aren’t cluttered with unfamiliar exceptions. Last (and least), fewer exception classes means a smaller memory footprint and less time spent loading classes.

* `IllegalArgumentException`: Non-null parameter value is inappropriate
* `IllegalStateException`: Object state is inappropriate for method invocation
* `NullPointerException`: Parameter value is null where prohibited
* `IndexOutOfBoundsException`: Index parameter value is out of range
* `ConcurrentModificationException`: Concurrent modification of an object has been detected where it is prohibited
* `UnsupportedOperationException`: Object does not support method

If an exception fits your needs, go ahead and use it, but only if the conditions under which you would throw it are consistent with the exception’s documentation: reuse must be based on documented semantics, not just on name. Also, feel free to subclass a standard exception if you want to add more detail (Item 75), but remember that exceptions are serializable (Chapter 12). That alone is reason not to write your own exception class without good reason.

