[The NuGet package **CSF.Specifications**] provides a small API for consistent application of [the specification pattern]. It is usable by .NET Framework (v4.5 and higher) and "netstandard" (v1.0 and higher). This includes *all versions of Dotnet Core*.

## Writing specification classes
To get the most out of this library, you should encapsulate your specification logic within **classes**. This makes them reusable and avoids duplication. Your specification classes should implement one of the following two interfaces, from the namespace `CSF.Specifications`.

* `ISpecificationExpression<T>` - making it *a specification expression class*
* `ISpecificationFunction<T>` - making it *a specification function class*

### Specification expressions & functions
Where possible, *it's best to use specification expressions* rather than specification functions. A specification expression is more widely reusable because it can provide both an expression and a function. Filtering `IQueryable<T>` objects, for example, requires an expression.

The only advantage of specification functions is that they permit completely arbitrary logic.

## Using specifications
Once you have a specification object instance, there are a few things you may do with it.

* You may use it to [filter an appropriately-typed `IEnumerable<T>`]
* You may [compose them to form new specifications]
* You may [match individual objects] against the specification
* *(Expressions only)* You may use it to [filter an appropriately-typed `IQueryable<T>`]

## Other info
There are a few other [small pieces of functionality in this library].

Also, it might be helpful to read some advice about [good practices when using the specification pattern].

[The NuGet package **CSF.Specifications**]: https://www.nuget.org/packages/CSF.Specifications
[the specification pattern]: https://en.wikipedia.org/wiki/Specification_pattern
[filter an appropriately-typed `IEnumerable<T>`]: Filtering#Collections
[compose them to form new specifications]: ComposingSpecifications
[match individual objects]: ObjectMatching
[filter an appropriately-typed `IQueryable<T>`]: Filtering#Queryable
[small pieces of functionality in this library]: OtherFunctionality
[good practices when using the specification pattern]: SpecificationAdvice