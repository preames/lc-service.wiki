Rename is one of the most used refactorings, but it is also one of the most difficult refactorings to implement properly for C++.  The [refactoring test suite](https://github.com/LegalizeAdulthood/refactor-test-suite) has almost 100 test cases for various things that can be renamed and it is surely incomplete.

There is a [basic rename tool](https://github.com/r4nt/clang-tools-workshop/tree/workshop) in the code used by Manual Klimek for his clang tools workshop.

## Questions

- How to rename macro arguments?
- How to rename macros?
- How to rename different file-scope structs with the same name across files?
- How to rename typedefs?
- How to specify ABI constraints to prevent renames?
