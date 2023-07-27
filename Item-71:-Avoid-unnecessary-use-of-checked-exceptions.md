Many Java programmers dislike checked exceptions, but used properly, they can
improve APIs and programs. Unlike return codes and unchecked exceptions, they
force programmers to deal with problems, enhancing reliability. That said, overuse of
checked exceptions in APIs can make them far less pleasant to use. If a method throws
checked exceptions, the code that invokes it must handle them in one or more catch
blocks, or declare that it throws them and let them propagate outward. Either way, it
places a burden on the user of the API. The burden increased in Java 8, as methods
throwing checked exceptions can’t be used directly in streams (Items 45–48).

The easiest way to eliminate a checked exception is to return an optional of
the desired result type (Item 55). Instead of throwing a checked exception, the
method simply returns an empty optional. The disadvantage of this technique is
that the method can’t return any additional information detailing its inability to
perform the desired computation. Exceptions, by contrast, have descriptive types,
and can export methods to provide additional information (Item 70).

In summary, when used sparingly, checked exceptions can increase the
reliability of programs; when overused, they make APIs painful to use. If callers
won’t be able to recover from failures, throw unchecked exceptions. If recovery
may be possible and you want to force callers to handle exceptional conditions,
first consider returning an optional. Only if this would provide insufficient
information in the case of failure should you throw a checked exception.