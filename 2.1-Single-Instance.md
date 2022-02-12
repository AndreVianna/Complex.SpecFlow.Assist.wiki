In order to create a single instance of an object, you need to define a vertical table using a flat hierarchical description of the object.

## The basics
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

## Dealing with complex types
Here are samples of some complex types with different types of properties supported by the library:

### Sample 1 - Nullable values
The following values would set the value of the property as default (`null` in case of reference types and the default values of value types): 
* 'null' (case-insensitive)
* 'default' (case-insensitive)
* an empty cell
* omitting the property from the list

To set an empty string use `""` or `''`.

For example:
```c#
public class Nullables {
    public string? String { get; set; }
    public int? Integer { get; set; }
    public decimal? Decimal { get; set; }
    public bool? Boolean { get; set; }
    public DateTime? DateTime { get; set; }
    public Guid? Guid { get; set; }
}
```

In the `.feature` file, you could define the table as:
```
| Field    | Value   |
| String   | null    |
| Integer  | NULL    |
| Decimal  | Null    |
| Boolean  | default |
| DateTime |         |
| Guid     | DEFAULT |
| Complex  | Default |
```

### Sample 2 - Collections
Any property with collections interfaces (like `ICollection<>`, `IEnumerble<>`, etc) or concrete types (like `Arrays`, `Lists<>`, etc) are supported.
Even multi-dimensional collections are supported.

```c#
public class Colletions {
    public ICollection<string> Lines { get; set; }
    public int[] Numbers { get; set; }
    public ICollection<ICollection<ICollection<int>>> Items { get; set; }
}
```

In the `.feature` file, you could define the table as:
```
| Field          | Value           |
| Lines[0]       | "Some line."    |
| Lines[1]       | ""              |
| Lines[2]       | "Another line." |
| Lines[3]       | "Last line."    |
| Numbers[0]     | 101             |
| Numbers[1]     | -201            |
| Numbers[2]     | 0               |
| Items[0][0][0] | 1               |
| Items[0][0][1] | 2               |
| Items[0][0][2] | 3               |
| Items[0][1][0] | 4               |
| Items[0][1][1] | 5               |
| Items[0][1][2] | 6               |
| Items[1][0][0] | 7               |
| Items[1][0][1] | 8               |
| Items[1][0][2] | 9               |
| Items[1][1][0] | 10              |
| Items[1][1][1] | 11              |
| Items[1][1][2] | 12              |
| Items[1][2][0] | 13              |
| Items[1][2][1] | 14              |
| Items[1][2][2] | 15              |
| Items[2][0][0] | 16              |
| Items[2][0][1] | 17              |
| Items[2][0][2] | 18              |
| Items[2][1][0] | 19              |
| Items[2][1][1] | 20              |
| Items[2][1][2] | 21              |
| Items[2][2][0] | 22              |
| Items[2][2][1] | 23              |
| Items[2][2][2] | 24              |
| Items[3][0][0] | 25              |
| Items[3][0][1] | 26              |
| Items[3][0][2] | 27              |
```
The indexes must be defined in a sequence.
That means they must start at 0 and always increment by one.

A table definition with an invalid index will throw an `InvalidDataException`.

### Sample 3 - Complex properties
Any combination of complex types or collections is supported including self-reference properties.

```c#
public class Colletions {
    public int Id { get; set; }
    public Basic Complex { get; set; }
    public ICollection<Nullables> Children { get; set; }
    public Complex Complex { get; set; }
}
```

In the `.feature` file, you could define the table as:
```
| Field                      | Value                                  |
| Id                         | 5                                      |
| Basic.Id                   | 50                                     |
| Basic.String               | "Some string."                         |
| Basic.Integer              | 42                                     |
| Basic.Decimal              | 3.141592                               |
| Basic.Boolean              | True                                   |
| Basic.DateTime             | "2020-02-20T12:34:56.789"              |
| Basic.Guid                 | "1f576fa6-16c9-4905-95f8-e00cad6a8ded" |
| Children[0].Id             | 51                                     |
| Children[0].String         | "Some string."                         |
| Children[0].Integer        | 42                                     |
| Children[1].Id             | 52                                     |
| Children[1].Decimal        | 3.141592                               |
| Children[1].Boolean        | False                                  |
| Children[1].DateTime       | "2020-02-20T12:34:56.789"              |
| Complex.Id                 | 53                                     |
| Complex.Basic.Id           | 531                                    |
| Complex.Basic.String       | "Some string."                         |
| Complex.Basic.Integer      | 42                                     |
| Complex.Basic.Decimal      | 3.141592                               |
| Complex.Basic.Boolean      | True                                   |
| Complex.Basic.DateTime     | "2020-02-20T12:34:56.789"              |
| Complex.Basic.Guid         | "1f576fa6-16c9-4905-95f8-e00cad6a8ded" |
| Complex.Complex.Id         | 532                                    |
| Complex.Complex.Complex.Id | 5321                                   |
```

As you can see the combination of complex properties and collections can produce a wild range of possibilities.

### Sample 4 - Dictionaries and Tuples
Dictionaries are defined the same way as complex typed properties, but the keys are not limited to the names of the fields/properties as in a strongly typed property.
Tuples must follow the numeric item name ('Item1', 'Item2', etc). Even named Tuples have to follow that definition, although the final object will have the named fields correctly filled.

```c#
public class Colletions {
    public IDictionary<string, string?> Family { get; set; }
    public (int Number, string Street) Address { get; set; }
    public ICollection<(int, int)> Points { get; set; }
}
```

In the `.feature` file, you could define the table as:
```
| Field           | Value         |
| Family.Father   | "John"        |
| Family.Mother   | "Jane"        |
| Family.Son      | "Billy"       |
| Family.Daughter | "Cindy"       |
| Address.Item1   | 555           |
| Address.Item2   | "Back Street" |
| Points[0].Item1 | 100           |
| Points[0].Item2 | 200           |
| Points[1].Item1 | 300           |
| Points[1].Item2 | 400           |
| Points[2].Item1 | 500           |
| Points[2].Item2 | 600           |
```
Notice that the Address properties are defined in the table as `Address.Item1` and `Address.Item2`, but in the final object the `Address.Number` and `Address.Street` will have the correct values set. 
