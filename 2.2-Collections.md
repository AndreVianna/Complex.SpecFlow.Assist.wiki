In order to create multiple instances of an object, you need to define a horizontal table using the same flat hierarchical description of the object defined in the [Single Instance](https://github.com/AndreVianna/Complex.SpecFlow.Assist/wiki/Single-Instance) case but with the fields in the header and each of the rows of the table will correspond to one instance.

## The basics
### Multiple instances of an object
For objects with only primitive properties, the method behaves exactly like the `CreateSet<T>()` extension method provided in the standard _TechTalk.SpecFlow.Assist_ namespace. 

Consider the same basic a class defined in the first single instance sample:
```c#
public class Basic {
    public int Id { get; set; }
    public string String { get; set; }
    public int Integer { get; set; }
    public decimal Decimal { get; set; }
    public bool Boolean { get; set; }
    public DateTime DateTime { get; set; }
    public Guid Guid { get; set; }
}
```

In the `.feature` file, you could define a horizontal table like:
```Gherkin
Given I define a table like
| Id | String           | Integer | Decimal  | Boolean | DateTime                  | Guid                                   |
| 1  | Some string.     | 42      | 3.141592 | True    | '2020-02-20T12:34:56.789' | "8D8CDA94-861B-42E4-9836-D972E2F3235B" |
| 2  | Another string.  | 43      | 6.283185 | True    | '2020-02-21T12:35:00.000' | "72346CA1-B732-4674-9685-491A1C9020D0" |
| 3  | One more string. | 44      | 2.718282 | False   | '2020-02-22T23:55:55.111' | "0562F255-A838-415F-9082-3D4A00F06C07" |
```
As you can see, in the case of a horizontal table, the names in the header are the names of the fields and the values defined in each of the rows of the table.

In the class that contains the steps definition, you could define the corresponding method as:
```c#
    [Given(@"I define a table like")]
    public void GivenIDefineATableLike(Table table) {
        var input = table.CreateComplexSet<Basic>();

        // the input variable will be seeded with an array of Basic type objects containing (in this case) 3 items.
    }
```

You could also create an argument transformation method like:

```c#
    [StepArgumentTransformation]
    public static IEnumerable<Basic> AsComplexSet(Table table)
        => table.CreateComplexInstance<Basic>()!;
```

And instead, define the above method as:
```c#
    [Given(@"I define a table like")]
    public void GivenIDefineATableLike(IEnumerable<Basic> items) {

        // the items parameter will be seeded with the above array of objects.
    }
```

## Dealing with complex types
The rules for the names in the headers follow the same rules for the vertical table of a [single instance](https://github.com/AndreVianna/Complex.SpecFlow.Assist/wiki/Single-Instance).