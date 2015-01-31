Clutter is stuff that impedes the readability of source code because it simply gets in your way.  I once worked on a code base where changes had been made by commenting out the old code and adding the new code next to it.  This resulted in commented-out function arguments, expressions, statements and entire blocks of code `#ifdef 0`'ed out.  This is an extreme example, but it illustrates the point.  Clutter has cognitive cost because it is in your visual field tickling your brain and distracting it.  It requires mental effort to intentionally ignore the clutter to focus on the code.

- simplify boolean expressions:
  - `if (x == true)` becomes `if (x)`
  - `if (x == false)` becomes `if (!x)`
  - `if (condition) b = true; else b = false;` becomes `b = condition;`
- remove void argument signature: `int f(void)` becomes `int f()`
- [delete `#ifdef`'ed out code](https://legalizeadulthood.wordpress.com/2008/12/21/refactoring-finding-dead-code/)
- collapse `#define` switch
