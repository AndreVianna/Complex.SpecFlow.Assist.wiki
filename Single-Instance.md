In order to create a single instance of an object, you need to define a vertical able using a flat hierarchical description of the object.

### Object with only primitive properties
For objects with only primitive properties, the method behaves exactly like the `CreateInstance<T>()` extension method provided in the standard _TechTalk.SpecFlow.Assist_ namespace. 

Consider a class defined as:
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

In the `.feature` file, you could define a vertical table like:
```Gherkin
Given I define a table like
| Field    | Value                                  |
| Id       | 2                                      |
| String   | Some string.                           |
| Integer  | 42                                     |
| Decimal  | 3.141592                               |
| Boolean  | True                                   |
| DateTime | '2020-02-20T12:34:56.789'              |
| Guid     | "1f576fa6-16c9-4905-95f8-e00cad6a8ded" |
```
In the case of a vertical table, the names in the header are ignored.
Notice that the string values can be defined using double quotes ("), single quotes ('), or as an unquoted text.
The quotes can be used when you want a number or boolean value to be interpreted as a string.

In the class that contains the steps definition, you could define the corresponding method as:

```c#
    [Given(@"I define a table like")]
    public void GivenIDefineATableLike(Table table) {
        var input = table.CreateComplexInstance<Basic>();

        // the input variable will be seeded with the data in the above table.
    }
```

You could also create an argument transformation method like:

```c#
    [StepArgumentTransformation]
    public static Basic AsComplexObject(Table table)
        => table.CreateComplexInstance<Basic>()!;
```

And instead, define the above method as:
```c#
    [Given(@"I define a table like")]
    public void GivenIDefineATableLike(Basic input) {

        // the input parameter will be seeded with the above table.
    }
```
