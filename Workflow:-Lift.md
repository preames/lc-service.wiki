When I'm working on code, I may stop to refactor the code to produce better understanding.  I call this sort of refactoring "lifting", as in lifting the code up to a higher level of abstraction or maintainability.

- [reverse boolean](https://legalizeadulthood.wordpress.com/2009/07/14/refactoring-reverse-boolean/): `if (!dontprint)` becomes `if (print)`
- add `const` to single assignment local variables
- replace macro with `const`
- replace macros with `enum`
- replace `enum` with `enum class`
- replace macro with `inline` function
- replace `static` definition with anonymous `namespace` definition
- [extract non-template base from template](https://eugenedruy.wordpress.com/2009/07/19/refactoring-template-bloat/)
- replace definitions in header with declarations
- replace if/then/else assignment with ternary assignment
- [compose method](http://industriallogic.com/xp/refactoring/composeMethod.html)
- replace function/method with functon/method object
- replace `memset` with `std::fill`/`std::fill_n`
- replace pointer/reference parameter with pointer/reference to `const`
- replace `size() == 0` with `empty()` for standard library containers
- [cppcheck](http://cppcheck.sourceforge.net/) fixes
