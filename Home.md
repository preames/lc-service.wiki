## Workflow

Some thoughts on C++ [[programming workflows|Workflow]] and their associated refactorings.

## Refactorings

Some thoughts on individual refactorings:
- [[Rename|Refactoring: Rename]]; see [clang-rename](https://github.com/llvm-mirror/clang-tools-extra/tree/master/clang-rename) in clang-tools-extra trunk, this may be coming sooner than we thought :smiley_cat:

A list of existing refactorings specific to C/C++:
- [Sort Members by Visibility](https://legalizeadulthood.wordpress.com/2013/08/01/refactoring-sort-members-by-visibility/)
- [Split Module](https://legalizeadulthood.wordpress.com/2009/07/22/refactoring-split-module/)
- [Extract Type Invariant Base From Template Class](https://eugenedruy.wordpress.com/2009/07/19/refactoring-template-bloat/)
- [Reverse Boolean](https://legalizeadulthood.wordpress.com/2009/07/14/refactoring-reverse-boolean/)
- [Guard Macro Body](https://legalizeadulthood.wordpress.com/2007/12/20/refactoring-guard-macro-body/)
- [Replace Integer with Boolean](https://legalizeadulthood.wordpress.com/2007/05/18/refactoring-replace-integer-with-boolean/)
- [Convert C to C++](https://legalizeadulthood.wordpress.com/2007/05/18/refactoring-convert-c-to-c/)
- [[Inline Functor as Lambda|Refactoring: Inline Functor as Lambda]]

## Navigation Aids

The [Kythe](https://github.com/google/kythe) system is intended as a general infrastructure for tools that work with source code.  There might be stuff in there that is useful to lc-service.  [LLVM Dev Meeting talk](http://llvm.org/devmtg/2014-10/#talk21)

The [Frappe](http://llvm.org/devmtg/2014-10/#talk23) system for visualizing large code bases may have some relevant ideas as well.

## Working with Diffs

For presenting diffs, we may want to leverage an existing code review tool:
- [Review Board](https://www.reviewboard.org/)
- [gerrit](https://code.google.com/p/gerrit/)
- [Phabricator](http://phabricator.org/)

Review Board has a nice [REST api](https://www.reviewboard.org/docs/manual/dev/webapi/) that is easily incorporated into a service.

Gerrit has a more simplistic [REST api](https://gerrit-review.googlesource.com/Documentation/rest-api.html) than Review Board.

Phabricator has a [REST api](https://secure.phabricator.com/book/phabdev/article/conduit/), but they explicitly warn that it is experimental and you should set your expectations low.

## Related Links

[oclint](http://oclint.org/) is a new C++ linting tool based on clang libtooling.  We should look into that.

[Modernize your C++ code](http://www.jarchitect.com/Blog/?p=1566)

[Refactoring Catalog](http://refactoring.com/catalog/)

[CERT C++ Coding Standard](https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=637) outlines many things that could be checked for statically and fixed automatically.

[PRQA C++](http://www.programmingresearch.com/products/qacpp/) is a commercial static analysis tool that identifies many of the issues int he CERT coding standard for C++.

[Build EAR](https://github.com/rizsotto/Bear), a tool for constructing a `compile_commands.json` from a non-CMake build on Unix.

[Copy/paste detection with clang](http://llvm.org/devmtg/2015-02/slides/sargsyan-code-clone.pdf)

[Task Queueing in Django with ZeroMQ](http://glitterbug.in/blog/task-queuing-in-django-with-zeromq-5/show/) describes how to integrate into a distributed system with Django.