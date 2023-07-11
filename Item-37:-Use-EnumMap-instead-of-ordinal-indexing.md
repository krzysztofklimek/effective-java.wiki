Occasionally you may see code that uses the ordinal method (The order of an instance of enum is returned via the ordinal() function, Item 35) to index into an array or list. There is a much better way to achieve the same effect. The array is effectively serving as a map from the enum to a value, so you might as well use a `Map`. More specifically, there is a very fast Map implementation designed for use with enum keys, known as `java.util.EnumMap`. The reason that `EnumMap` is comparable in speed to an ordinal-indexed array is that `EnumMap` uses such an array internally, but it hides this implementation detail from the programmer, combining the richness and type safety of a `Map` with the speed of an array.




