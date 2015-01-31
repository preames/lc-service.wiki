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