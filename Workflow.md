Here are some thoughts on workflow for C++ programming on an existing code base.  The sections below are arranged roughly in the order in which the workflow proceeds, but as work progresses we may transition back and forth between various states.

# Normalize

When I come into a piece of code, I sometimes want to normalize that code first.  This could be because it is legacy code, or because the sentiments of the team regarding "normal" have changed since the code was originally written, but there wasn't a good tool to renormalize the code base en masse to follow the changing standard.

- code formatting/indent
  - [clang-format](http://clang.llvm.org/docs/ClangFormat.html)
  - [Artistic Style](http://astyle.sourceforge.net/)
- rename include guards that [start with `_`](http://en.cppreference.com/w/cpp/language/identifiers)
- split variable declaration
- localize variables
- split temporaries
- remove useless assignments
- replace postfix increment/decrement with prefix increment/decrement for iterators
- initialize all POD members in the constructor
- reorder initializers to match declarations
- use forward declarations where possible in the header (see [include what you use](https://code.google.com/p/include-what-you-use/))
- [sort members by visibility](https://legalizeadulthood.wordpress.com/2013/08/01/refactoring-sort-members-by-visibility/)
- [guard macro body](https://legalizeadulthood.wordpress.com/2007/12/20/refactoring-guard-macro-body/)
- [convert C with C++](https://legalizeadulthood.wordpress.com/2007/05/18/refactoring-convert-c-to-c/)

# Modernize

The difference between normalizing and modernizing code may be one of opinion.

When modernizing code, I want to replace C style code habits with C++ habits.  Some of these transformations are trivial and some are not.  A trivial transformation is to use the built-in `bool` instead of a typedef `BOOL` for `int` and `true`/`false` boolean literals instead of `TRUE`/`FALSE` integer constants.  A non-trivial transformation is to use `std::string` instead of C style `char *` strings.

- [replace integral type with `bool`](https://legalizeadulthood.wordpress.com/2007/05/18/refactoring-replace-integer-with-boolean/)
- [replace `NULL`/`0` with `nullptr`](http://clang.llvm.org/extra/UseNullptrTransform.html)
- [replace iterative `for` with range `for`](http://clang.llvm.org/extra/LoopConvertTransform.html)
- [add `override`](http://clang.llvm.org/extra/AddOverrideTransform.html)
- inline struct/union `typedef`:
  - `typedef struct tagXXX { } XXX;` becomes `struct XXX { };`
  - `struct tagXXX { }; typedef struct tagXXX XXX;` becomes `struct XXX { };`
- replace C style cast with C++ cast operator
- replace C style string with `std::string`:
  - `strcat(dst, src)` becomes `dst += src`
  - `strncat(dst, src, n)` becomes `dst += src.substr(0, n)`
  - `strlen(src)` becomes `src.length()`
  - `strcasecmp(lhs, rhs)` becomes ?
  - `strcpy(dst, src)` becomes `dst = src`
  - `index(s, c)` becomes `s.find(c)`
  - `stpcpy(dest, src)` becomes ?
  - `strchr(s, c)` becomes `s.find(c)`
  - `strcmp(lhs, rhs)` becomes `lhs.compare(rhs)`
  - `strcoll(lhs, rhs)` becomes ?
  - `dup = strdup(src)` becomes `dup = src`
  - `strfry(s)` becomes ?
  - `c_function(s)` becomes `c_function(s.c_str())`
- replace hand-written containers with standard library containers

# Remove Clutter

Clutter is stuff that impedes the readability of source code because it simply gets in your way.  I once worked on a code base where changes had been made by commenting out the old code and adding the new code next to it.  This resulted in commented-out function arguments, expressions, statements and entire blocks of code `#ifdef 0`'ed out.  This is an extreme example, but it illustrates the point.  Clutter has cognitive cost because it is in your visual field tickling your brain and distracting it.  It requires mental effort to intentionally ignore the clutter to focus on the code.

- simplify boolean expressions:
  - `if (x == true)` becomes `if (x)`
  - `if (x == false)` becomes `if (!x)`
  - `if (condition) b = true; else b = false;` becomes `b = condition;`
- remove void argument signature: `int f(void)` becomes `int f()`
- [delete `#ifdef`'ed out code](https://legalizeadulthood.wordpress.com/2008/12/21/refactoring-finding-dead-code/)
- collapse `#define` switch

# Lift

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

# Modify

When I'm modifying code, I'm performing [test-driven development](http://en.wikipedia.org/wiki/Test-driven_development) and writing tests to drive the changes that I'm making.  The changes could be a bug fix or they could be a feature addition; either way I'm characterizing new behavior with tests before I make the change.  Generally the sorts of refactorings I want in this phase of the development are ones that make code unit testable before I make a change.

- rename
- extract function
- extract method
- extract interface
- extract template parameter
- decouple for test
- refactor to patterns
- change for defect
- change for enhancement
- change packaging:
  - replace exe with library
  - split library
  - extract library
- build refactorings:
  - reorganize source files
  - split include directory
- [split module](https://legalizeadulthood.wordpress.com/2009/07/22/refactoring-split-module/)

# Integration Testing

After performing a modification where all my unit tests are passing, I now need to ensure that my changes do not introduce any problems when integrated with the rest of the system.

- Build test
- [static analysis test](https://legalizeadulthood.wordpress.com/2014/12/07/adding-static-analysis-to-your-c-github-repository/)
- automated integration tests: [FitNesse](http://www.fitnesse.org)
- [fuzz test](http://lcamtuf.coredump.cx/afl/)
- [symbolic execution test](https://klee.github.io/)
- manual test

# Monitoring

Unless I have good automated coverage of the entire system, I may need to monitor the results of the features impacted by my changes.  For large code bases, I may approach a refactoring incrementally and need to transition the refactoring in stages over time.  I also want to generally keep track of what's going on with my code to see if there are problems growing in some areas.

- TODO comments
- email notifications
- transitional refactoring
- change tracking