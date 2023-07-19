You may hear it said that streams are now the obvious choice to return a
sequence of elements, but as discussed in Item 45, streams do not make iteration
obsolete: writing good code requires combining streams and iteration judiciously.
If an API returns only a stream and some users want to iterate over the returned
sequence with a for-each loop, those users will be justifiably upset. It is especially
frustrating because the Stream interface contains the sole abstract method in the
Iterable interface, and Stream ’s specification for this method is compatible with
Iterable ’s. The only thing preventing programmers from using a for-each loop to
iterate over a stream is Stream ’s failure to extend Iterable .