Here are some thoughts on workflow for C++ programming on an existing code base.  The sections below are arranged roughly in the order in which the workflow proceeds, but as work progresses we may transition back and forth between various states.

# [[Normalize|Workflow: Normalize]]

When I come into a piece of code, I sometimes want to normalize that code first.  This could be because it is legacy code, or because the sentiments of the team regarding "normal" have changed since the code was originally written, but there wasn't a good tool to renormalize the code base en masse to follow the changing standard.

# [[Modernize|Workflow: Modernize]]

The difference between normalizing and modernizing code may be one of opinion.

When modernizing code, I want to replace C style code habits with C++ habits.  Some of these transformations are trivial and some are not.  A trivial transformation is to use the built-in `bool` instead of a typedef `BOOL` for `int` and `true`/`false` boolean literals instead of `TRUE`/`FALSE` integer constants.  A non-trivial transformation is to use `std::string` instead of C style `char *` strings.

# [[Remove Clutter|Workflow: Remove Clutter]]

Clutter is stuff that impedes the readability of source code because it simply gets in your way.  I once worked on a code base where changes had been made by commenting out the old code and adding the new code next to it.  This resulted in commented-out function arguments, expressions, statements and entire blocks of code `#ifdef 0`'ed out.  This is an extreme example, but it illustrates the point.  Clutter has cognitive cost because it is in your visual field tickling your brain and distracting it.  It requires mental effort to intentionally ignore the clutter to focus on the code.

# [[Lift|Workflow: Lift]]

When I'm working on code, I may stop to refactor the code to produce better understanding.  I call this sort of refactoring "lifting", as in lifting the code up to a higher level of abstraction or maintainability.

# [[Modify|Workflow: Modify]]

When I'm modifying code, I'm performing [test-driven development](http://en.wikipedia.org/wiki/Test-driven_development) and writing tests to drive the changes that I'm making.  The changes could be a bug fix or they could be a feature addition; either way I'm characterizing new behavior with tests before I make the change.  Generally the sorts of refactorings I want in this phase of the development are ones that make code unit testable before I make a change.

# [[Integration Testing|Workflow: Integration Testing]]

After performing a modification where all my unit tests are passing, I now need to ensure that my changes do not introduce any problems when integrated with the rest of the system.

# [[Monitoring|Workflow: Monitoring]]
