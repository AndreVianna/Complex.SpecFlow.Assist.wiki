There are two extension methods in the library:
* One for creating a single instance of a complex type: `CreateComplexInstance<T>()'
* One for creating a collection of instances (set) of a complex type: `CreateComplexSet<T>()'

Here are their full signature, and links to their full documentation:
* `T CreateComplexInstance<T>(this Table table, IDictionary<string, object>? context = null)`
    * [Reference](https://github.com/AndreVianna/Complex.SpecFlow.Assist/wiki/2.1-Single-Instance)
* `IEnumerable<T> CreateComplexSet<T>(this Table table, IDictionary<string, object>? context = null)`
    * [Reference](https://github.com/AndreVianna/Complex.SpecFlow.Assist/wiki/2.2-collections)