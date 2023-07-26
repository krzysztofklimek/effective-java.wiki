The string concatenation operator ( + ) is a convenient way to combine a few strings
into one. It is fine for generating a single line of output or constructing the string
representation of a small, fixed-size object, but it does not scale. Using the string
concatenation operator repeatedly to concatenate n strings requires time qua-
dratic in n. This is an unfortunate consequence of the fact that strings are immutable
(Item 17). When two strings are concatenated, the contents of both are copied.