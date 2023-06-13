Static factories (it is not static factory method) and constructors share a limitation: they do not scale well to large numbers of optional parameters. 

Telescoping Constructor Pattern

Traditionally, programmers have used the _telescoping constructor pattern_, in which you provide a constructor with only the required parameters, another with a single optional parameter, a third with two optional parameters, and so on, culminating in a constructor with all the optional parameters. In short, the telescoping constructor pattern works, but it is hard to write client code when there are many parameters, and harder still to read it.