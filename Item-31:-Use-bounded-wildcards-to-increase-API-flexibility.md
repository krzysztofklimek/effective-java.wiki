As noted in Item 28, parameterized types are invariant. In other words, for any
two distinct types Type1 and Type2 , List<Type1> is neither a subtype nor a
supertype of List<Type2> . Although it is counterintuitive that List<String> is
not a subtype of List<Object> , it really does make sense. You can put any object
into a List<Object> , but you can put only strings into a List<String> . Since a
List<String> can’t do everything a List<Object> can, it isn’t a subtype (by the
Liskov substitution principal, Item 10).