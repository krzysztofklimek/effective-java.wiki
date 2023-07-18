The streams API was added in Java 8 to ease the task of performing bulk operations,
sequentially or in parallel. This API provides two key abstractions: the stream,
which represents a finite or infinite sequence of data elements, and the stream pipe-
line, which represents a multistage computation on these elements. The elements in
a stream can come from anywhere. Common sources include collections, arrays,
files, regular expression pattern matchers, pseudorandom number generators, and
other streams. The data elements in a stream can be object references or primitive
values. Three primitive types are supported: int , long , and double .

A stream pipeline consists of a source stream followed by zero or more
intermediate operations and one terminal operation. Each intermediate operation
transforms the stream in some way, such as mapping each element to a function of
that element or filtering out all elements that do not satisfy some condition.
Intermediate operations all transform one stream into another, whose element type
may be the same as the input stream or different from it. The terminal operation
performs a final computation on the stream resulting from the last intermediate
operation, such as storing its elements into a collection, returning a certain
element, or printing all of its elements.

Stream pipelines are evaluated lazily: evaluation doesn’t start until the
terminal operation is invoked, and data elements that aren’t required in order to
complete the terminal operation are never computed. This lazy evaluation is what
makes it possible to work with infinite streams. Note that a stream pipeline
without a terminal operation is a silent no-op, so don’t forget to include one.

The streams API is fluent: it is designed to allow all of the calls that comprise
a pipeline to be chained into a single expression. In fact, multiple pipelines can be
chained together into a single expression.

By default, stream pipelines run sequentially. Making a pipeline execute in
parallel is as simple as invoking the parallel method on any stream in the pipe-
line, but it is seldom appropriate to do so (Item 48).

When you start using streams, you may feel the urge to convert all your loops
into streams, but resist the urge. While it may be possible, it will likely harm the
readability and maintainability of your code base. As a rule, even moderately
complex tasks are best accomplished using some combination of streams and iter-
ation, as illustrated by the Anagrams programs above. So refactor existing code
to use streams and use them in new code only where it makes sense to do so.

As shown in the programs in this item, stream pipelines express repeated com-
putation using function objects (typically lambdas or method references), while
iterative code expresses repeated computation using code blocks. There are some
things you can do from code blocks that you can’t do from function objects:
• From a code block, you can read or modify any local variable in scope; from a
lambda, you can only read final or effectively final variables [JLS 4.12.4], and
you can’t modify any local variables.
• From a code block, you can return from the enclosing method, break or
continue an enclosing loop, or throw any checked exception that this method
is declared to throw; from a lambda you can do none of these things.

If a computation is best expressed using these techniques, then it’s probably not a
good match for streams. Conversely, streams make it very easy to do some things:
• Uniformly transform sequences of elements
• Filter sequences of elements
• Combine sequences of elements using a single operation (for example to add
them, concatenate them, or compute their minimum)
• Accumulate sequences of elements into a collection, perhaps grouping them by
some common attribute
• Search a sequence of elements for an element satisfying some criterion


