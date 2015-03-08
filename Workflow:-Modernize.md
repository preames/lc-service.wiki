The difference between normalizing and modernizing code may be one of opinion.

When modernizing code, I want to replace C style code habits with C++ habits.  Some of these transformations are trivial and some are not.  A trivial transformation is to use the built-in `bool` instead of a typedef `BOOL` for `int` and `true`/`false` boolean literals instead of `TRUE`/`FALSE` integer constants.  A non-trivial transformation is to use `std::string` instead of C style `char *` strings.

- [replace integral type with `bool`](https://legalizeadulthood.wordpress.com/2007/05/18/refactoring-replace-integer-with-boolean/)
- [replace `NULL`/`0` with `nullptr`](http://clang.llvm.org/extra/UseNullptrTransform.html)
- [replace iterative `for` with range `for`](http://clang.llvm.org/extra/LoopConvertTransform.html)
- [add `override`](http://clang.llvm.org/extra/AddOverrideTransform.html)
- migrate from namespace `std::tr1` to namespace `std`
- migrate from `boost::shared_ptr` to `std::shared_ptr`
- migrate from `boost::unique_ptr` to `std::unique_ptr`
- migrate from `boost::weak_ptr` to `std::weak_ptr`
- inline struct/union `typedef`:
  - `typedef struct tagXXX { } XXX;` becomes `struct XXX { };`
  - `struct tagXXX { }; typedef struct tagXXX XXX;` becomes `struct XXX { };`
- replace `typedef` with [type alias](http://en.cppreference.com/w/cpp/language/type_alias)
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
- prefer constructor initialization of members over assignment in constructor body