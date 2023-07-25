The float and double types are designed primarily for scientific and engineering calculations. They perform binary floating-point arithmetic, which was carefully designed to furnish accurate approximations quickly over a broad range of magnitudes. They do not, however, provide exact results and should not be used where exact results are required. The float and double types are particularly ill-suited for monetary calculations because it is impossible to represent 0.1 (or any other negative power of ten) as a float or double exactly.

The right way to solve this problem is to use `BigDecimal`, int , or long for monetary calculations. Here’s a straightforward transformation to use the `BigDecimal` type in place of `double`. Note that `BigDecimal`’s String constructor is used rather than its double constructor. This is required in order to avoid introducing inaccurate values into the computation.

There are, however, two disadvantages to using `BigDecimal`: it’s a lot less convenient than using a primitive arithmetic type, and it’s a lot slower. The latter disadvantage is irrelevant if you’re solving a single short problem, but the former may annoy you.



