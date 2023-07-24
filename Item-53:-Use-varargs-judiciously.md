Varargs methods, formally known as variable arity methods [JLS, 8.4.1], accept
zero or more arguments of a specified type. The varargs facility works by first
creating an array whose size is the number of arguments passed at the call site,
then putting the argument values into the array, and finally passing the array to the
method. For example, here is a varargs method that takes a sequence of int arguments
and returns their sum. As you would expect, the value of sum(1, 2, 3) is 6 , and
the value of sum() is 0.

Sometimes it’s appropriate to write a method that requires one or more argu-
ments of some type, rather than zero or more. There’s a way to achieve the desired effect. Declare the
method to take two parameters, one normal parameter of the specified type and one varargs parameter of this type. This solution corrects all the deficiencies of the
previous one:
```
// The right way to use varargs to pass one or more arguments
static int min(int firstArg, int... remainingArgs) {
    int min = firstArg;
    for (int arg : remainingArgs)
        if (arg < min)
            min = arg;
    return min;
}
```
Exercise care when using varargs in performance-critical situations. Every
invocation of a varargs method causes an array allocation and initialization. If you
have determined empirically that you can’t afford this cost but you need the
flexibility of varargs, there is a pattern that lets you have your cake and eat it too.
Suppose you’ve determined that 95 percent of the calls to a method have three or
fewer parameters. Then declare five overloadings of the method, one each with
zero through three ordinary parameters, and a single varargs method for use when
the number of arguments exceeds three:
```
public void foo() {}
public void foo(int a1) {}
public void foo(int a1, int a2) {}
public void foo(int a1, int a2, int a3) {}
public void foo(int a1, int a2, int a3, int... rest) {}
```
Now you know that you’ll pay the cost of the array creation only in the 5 percent
of all invocations where the number of parameters exceeds three. Like most
performance optimizations, this technique usually isn’t appropriate, but when it is,
it’s a lifesaver.
The static factories for EnumSet use this technique to reduce the cost of creat-
ing enum sets to a minimum. This was appropriate because it was critical that
enum sets provide a performance-competitive replacement for bit fields (Item 36).
