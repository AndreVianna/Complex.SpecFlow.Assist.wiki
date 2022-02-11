There are two extension methods in the library:
* One for creating a single instance of a complex type: `CreateComplexInstance<T>()'
* One for creating a collection of instances (set) of a complex type: `CreateComplexSet<T>()'

Here is a list of the available extension methods:
```C#
public static T CreateComplexInstance<T>(this Table table);
public static T CreateComplexInstance<T>(this Table table, Func<T, T> getUpdatedInstance);
public static T CreateComplexInstance<T>(this Table table, Func<T, IDictionary<string, string?>, T> getUpdatedInstance);

public static T CreateComplexInstance<T>(this Table table, IDictionary<string, object> context);
public static T CreateComplexInstance<T>(this Table table, IDictionary<string, object> context, Func<T, IDictionary<string, object>, T> getUpdatedInstance);
public static T CreateComplexInstance<T>(this Table table, IDictionary<string, object> context, Func<T, IDictionary<string, object>, IDictionary<string, string?>, T> getUpdatedInstance);

public static IEnumerable<T> CreateComplexSet<T>(this Table table);
public static IEnumerable<T> CreateComplexSet<T>(this Table table, Func<T, T> getUpdatedInstance);
public static IEnumerable<T> CreateComplexSet<T>(this Table table, Func<T, int, IReadOnlyList<T>, IDictionary<string, string?>, T> getUpdatedInstance);

public static IEnumerable<T> CreateComplexSet<T>(this Table table, IDictionary<string, object> context);
public static IEnumerable<T> CreateComplexSet<T>(this Table table, IDictionary<string, object> context, Func<T, IDictionary<string, object>, T> getUpdatedInstance);
public static IEnumerable<T> CreateComplexSet<T>(this Table table, IDictionary<string, object> context, Func<T, IDictionary<string, object>, int, IReadOnlyList<T>, IDictionary<string, string?>, T> getUpdatedInstance);
```

See here their documentation with samples.
    * [CreateComplexInstance](https://github.com/AndreVianna/Complex.SpecFlow.Assist/wiki/2.1-Single-Instance)
    * [CreateComplexSet](https://github.com/AndreVianna/Complex.SpecFlow.Assist/wiki/2.2-collections)