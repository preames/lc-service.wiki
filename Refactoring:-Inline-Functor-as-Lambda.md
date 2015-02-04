With lambdas in C++11, one thing you might want to do on an older code base is to replace stateless functor classes with a lambda.  This is a special case of [Inline Class](http://refactoring.com/catalog/inlineClass.html), where the class is the functor.

Replace this:

```
class even
{
public:
    bool operator()(int i)
    {
        return i % 2 == 0;
    }
};

void worker()
{
    // ...
    std::copy_if(begin(v), end(v), begin(d), even());
}
```

with this:

```
void worker()
{
    // ...
    std::copy_if(begin(v), end(v), begin(d), [](int i) { return i % 2 == 0; });
}
```

The search for appropriate functors begins by matching the calls to the standard algorithms that accept functors and further matching the functor argument to an anonymous instantiation of a class.

Without human assistance, more global analysis must be done before the functor can be inlined.  It may be present to introduce an intention revealing name or to allow that functor to be reused in multiple algorithms.

If the functor class is in an anonymous namespace or at file-scope only, then we can analyze uses within the file to determine if there is only one.  Still, the intention revealing name may be more useful to readability and certainly only small functors like `even` should be inlined.

Therefore, this refactoring is likely to be human triggered and not blanket triggered like replace NULL with nullptr would be.