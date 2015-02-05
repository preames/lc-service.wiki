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
- [convert C to C++](https://legalizeadulthood.wordpress.com/2007/05/18/refactoring-convert-c-to-c/)
- remove redundant includes; i.e. same header included twice in a translation unit
- remove redundant forward declarations; i.e. same entity forward declared twice in a header or translation unit