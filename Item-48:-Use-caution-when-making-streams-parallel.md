Java 8 introduced streams,
which can be parallelized with a single call to the parallel method. Writing con-
current programs in Java keeps getting easier, but writing concurrent programs
that are correct and fast is as difficult as it ever was. Safety and liveness violations
are a fact of life in concurrent programming, and parallel stream pipelines are no
exception.

Do not parallelize stream pipelines indiscriminately. The
performance consequences may be disastrous.
As a rule, performance gains from parallelism are best on streams over
ArrayList , HashMap , HashSet , and ConcurrentHashMap instances; arrays; int
ranges; and long ranges. What these data structures have in common is that they
can all be accurately and cheaply split into subranges of any desired sizes, which
makes it easy to divide work among parallel threads. The abstraction used by the
streams library to perform this task is the spliterator, which is returned by the
spliterator method on Stream and Iterable .

Another important factor that all of these data structures have in common is
that they provide good-to-excellent locality of reference when processed sequen-
tially: sequential element references are stored together in memory. The objects
referred to by those references may not be close to one another in memory, which
reduces locality-of-reference. Locality-of-reference turns out to be critically
important for parallelizing bulk operations: without it, threads spend much of their
time idle, waiting for data to be transferred from memory into the processor’s
cache. The data structures with the best locality of reference are primitive arrays
because the data itself is stored contiguously in memory.

The nature of a stream pipeline’s terminal operation also affects the effective-
ness of parallel execution. If a significant amount of work is done in the terminal
operation compared to the overall work of the pipeline and that operation is inher-
ently sequential, then parallelizing the pipeline will have limited effectiveness.
The best terminal operations for parallelism are reductions, where all of the
elements emerging from the pipeline are combined using one of Stream ’s reduce
methods, or prepackaged reductions such as min , max , count , and sum . The short-
circuiting operations anyMatch , allMatch , and noneMatch are also amenable to
parallelism. The operations performed by Stream ’s collect method, which are
known as mutable reductions, are not good candidates for parallelism because the
overhead of combining collections is costly.

If you write your own Stream , Iterable , or Collection implementation and
you want decent parallel performance, you must override the spliterator
method and test the parallel performance of the resulting streams extensively.
Writing high-quality spliterators is difficult and beyond the scope of this book.

Not only can parallelizing a stream lead to poor performance, including
liveness failures; it can lead to incorrect results and unpredictable behavior
(safety failures). Safety failures may result from parallelizing a pipeline that uses
mappers, filters, and other programmer-supplied function objects that fail to adhere
to their specifications. The Stream specification places stringent requirements on
these function objects. For example, the accumulator and combiner functions
passed to Stream ’s reduce operation must be associative, non-interfering, and
stateless. If you violate these requirements (some of which are discussed in Item 46)
but run your pipeline sequentially, it will likely yield correct results; if you paral-
lelize it, it will likely fail, perhaps catastrophically.

To preserve the order displayed by the sequential version,
you’d have to replace the forEach terminal operation with forEachOrdered , which
is guaranteed to traverse parallel streams in encounter order.

In summary, do not even attempt to parallelize a stream pipeline unless you
have good reason to believe that it will preserve the correctness of the computation
and increase its speed. The cost of inappropriately parallelizing a stream can be a
program failure or performance disaster. If you believe that parallelism may be
justified, ensure that your code remains correct when run in parallel, and do careful
performance measurements under realistic conditions. If your code remains correct
and these experiments bear out your suspicion of increased performance, then and
only then parallelize the stream in production code.