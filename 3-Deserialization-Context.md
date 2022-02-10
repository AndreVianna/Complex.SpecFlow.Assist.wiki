## The problem
A complex type can, very quickly, require a very big table definition in the feature file.

Consider the following types:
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

public class Complex {
    public int Id { get; set; }
    public ICollection<Basic> Children { get; set; }
    public Complex? Reference { get; set; }
}
```
A full table definition could become very big, like this:
```Gherkin
| Field                        | Value                                  |
| Id                           | 5                                      |
| Children[0].Id               | 100                                    |
| Children[0].String           | Some string.                           |
| Children[0].Integer          | 42                                     |
| Children[0].Decimal          | 3.141592                               |
| Children[0].Boolean          | True                                   |
| Children[0].DateTime         | '2020-02-20T12:34:56.789'              |
| Children[0].Guid             | "1f576fa6-16c9-4905-95f8-e00cad6a8ded" |
| Children[1].Id               | 101                                    |
| Children[1].String           | Some string.                           |
| Children[1].Integer          | 42                                     |
| Children[1].Decimal          | 3.141592                               |
| Children[1].Boolean          | True                                   |
| Children[1].DateTime         | '2020-02-20T12:34:56.789'              |
| Children[1].Guid             | "1f576fa6-16c9-4905-95f8-e00cad6a8ded" |
| Children[2].Id               | 102                                    |
| Children[2].String           | Some string.                           |
| Children[2].Integer          | 42                                     |
| Children[2].Decimal          | 3.141592                               |
| Children[2].Boolean          | True                                   |
| Children[2].DateTime         | '2020-02-20T12:34:56.789'              |
| Children[2].Guid             | "1f576fa6-16c9-4905-95f8-e00cad6a8ded" |
| Children[3].Id               | 103                                    |
| Children[3].String           | Some string.                           |
| Children[3].Integer          | 42                                     |
| Children[3].Decimal          | 3.141592                               |
| Children[3].Boolean          | True                                   |
| Children[3].DateTime         | '2020-02-20T12:34:56.789'              |
| Children[3].Guid             | "1f576fa6-16c9-4905-95f8-e00cad6a8ded" |
| Reference.Id                 | 11                                     |
| Reference.String             | Some string.                           |
| Reference.Integer            | 42                                     |
| Reference.Decimal            | 3.141592                               |
| Reference.Boolean            | True                                   |
| Reference.DateTime           | '2020-02-20T12:34:56.789'              |
| Reference.Guid               | "1f576fa6-16c9-4905-95f8-e00cad6a8ded" |
| Reference.Reference.Id       | 111                                    |
| Reference.Reference.String   | Some string.                           |
| Reference.Reference.Integer  | 42                                     |
| Reference.Reference.Decimal  | 3.141592                               |
| Reference.Reference.Boolean  | True                                   |
| Reference.Reference.DateTime | "2020-02-20T12:34:56.789"              |
| Reference.Reference.Guid     | "1f576fa6-16c9-4905-95f8-e00cad6a8ded" |
```

In this case, the types are not even very complicated, the `Children` collection property has only 4 items, and the `Reference` property has only 2 levels of self-reference.

If you need to get a collection of this type using a horizontal table it became even worst.
The size of each line would make the table unreadable.

A horizontal table definition presents another challenge for collection properties.
It becomes impossible to define a variable number of items per row with that syntax.

An alternative to reduce the size and complexity of the table definition is to pass pre-defined values and collections to the object builder via a deserialization context.

Both extension methods accept an optional parameter of type `IDictionary<string, object>`.
This parameter allows you to register pre-defined values or collections to pass down into the type builder.

## Usage 
You just need to add the value to the context with a name and pass it to the method.
Here is an example:
```c#
    [Given(@"I define a table like")]
    public void GivenIDefineATableLike(Table table) {
        var context = new Dictionary<string, object> {
            ["SavedObject"] = new Complex { /* Some property values */ },
            ["SavedArray"] = new [] {
                new Basic { /* Some property values */ },
                new Basic { /* Some property values */ },
                new Basic { /* Some property values */ },
                new Basic { /* Some property values */ }
            }
        };
        var input = table.CreateComplexInstance<Basic>(context);

        // the input variable will be seeded with the data in the above table.
    }
```

With the context set, you can define the table like:
```Gherkin
| Field     | Value         |
| Id        | 5             |
| Children  | [SavedArray]  |
| Reference | {SavedObject} |
```
Notice that to assign a value as a collection you must use the angled brackets ('[' and `]`) and for a single instance you must use the curly brackets (`{` and `}`).

You can also use indexes to get a subset of a collection.
For instance:
* `[SavedArray:0,2]` would return a collection with only the first and the third items from the collection stored in "SavedArray" 
* `{SavedArray:1}` would return only the second item from the collection stored in "SavedArray" as a single object

The numbers correspond to the indexes of the item in the collection.

You will receive error messages (Exceptions) in the following cases:
* If the key is not found in the context;
* If the indexes are invalid (not-integers, less than zero, or greater than the size of the collection minus one);
* If you try to apply an index to a stored object that is not a collection (derived from IEnumerable);
* If you try to apply more than one index when assigning to an object (`{SavedArray:0,1}`);

## Special context keys "\_prevoius\_", "\_index\_", and "\_extra\_"
When dealing with collections, there are 2 special keys that are present in the deserialization context:
* \_previous\_ => Contains a collection of all the previous items added to the current collection.
* \_index\_ => Contains the index of the current element being added, relative to the whole collection.
* \_extra\_ => Contains a `IDictionary<string, string?>` with data marked not to be added to the main object. Just add an exclamation mark (`!`) to the beginning of the name of the column and it will be sent to the dictionary in the "\_extra\_" key.

## Tree example
Here is a sample that uses the "_previous_" key to create a simple tree.
Consider the type:
```c#
public class Node {
    public int Id { get; set; }
    public Node? Parent { get; set; }
    public string Payload { get; set; }
}
```

Here is the table definition that could creates the tree:
```Gherkin
| Id        | Parent         | Payload | !Color |                             
| {_index_} |                | Root    | Red    | #Id will be 0, Parent will be null,       In the context["_extra_"]["Color"] will have "Red"  
| {_index_} | {_previous_:0} | NodeA   | Green  | #Id will be 1, Parent will contain Root,  In the context["_extra_"]["Color"] will have "Green"
| {_index_} | {_previous_:1} | NodeB   |        | #Id will be 2, Parent will contain NodeA, In the context["_extra_"]["Color"] will be null
| {_index_} | {_previous_:0} | NodeC   | Green  | #Id will be 3, Parent will contain Root,  In the context["_extra_"]["Color"] will have "Green"
| {_index_} | {_previous_:2} | NodeD   | Red    | #Id will be 4, Parent will contain NodeB, In the context["_extra_"]["Color"] will have "Red"
| {_index_} | {_previous_:2} | NodeE   | Blue   | #Id will be 5, Parent will contain NodeB, In the context["_extra_"]["Color"] will have "Blue"
```
Here is the produced tree:
```
           Root
       _____|_____
     NodeA     NodeC
       |
     NodeB
  _____|_____
NodeD      NodeE
```

## Complete example
Here is a full example that illustrates the power of the context:
```Gherkin
Given I store a collection of strings as 'Guids'
| {self}                               |
| E7BD910E-B939-4711-978E-C6D81AC037D8 |
| 3346B887-5219-43DE-980D-213985D33847 |
| CADA29E3-A126-48F7-81BD-F07083773A6A |
| B7B95D5B-CE20-4FE4-987D-694511AF880C |
| 5E882615-E83A-45BD-A950-AD61633BEE9A |
| BE61A824-52B0-42BC-978B-A23AF10B06EB |
| 30D73007-9D42-48B8-8D09-E67485EC01D7 |
And I store a collection of strings as 'Dates'
| {self}                    |
| '2020-02-20T12:34:56.789' |
| '2020-02-21T12:35:00.000' |
| '2020-02-22T23:55:55.111' |
And I store a collection of Basic objects as 'Children'
| Id        | String           | Integer | Decimal  | Boolean | DateTime  | Guid      |
| {_index_} | Some string.     | 42      | 3.141592 | True    | {Dates:0} | {Guids:0} |
| {_index_} | Other string.    | 13      | 6.283185 | False   | {Dates:2} | {Guids:1} |
| {_index_} | One more string. | 7       | 2.718282 | True    | {Dates:1} | {Guids:2} |
| {_index_} | Last string.     | -3127   | 1.414214 | False   | {Dates:1} | {Guids:3} |
And I store a collection of complex objects as 'List'
| Id | Children       | Reference      |
| 1  | [Children:0,1] |                |
| 2  | [Children:2]   | {_previous_:0} |
| 3  | [Children]     | {_previous_:0} | 
| 4  | [Children:0,1] | {_previous_:0} |
| 5  | [Children:2,1] | {_previous_:1} |
```
```C#
    private readonly IDictionary<string, object> _context = new Dictionary<string, object>();

    [Given(@"I store a collection of strings as '([^']*)'")]
    public void GivenIStoreACollectionOfStringsAs(string key, Table table) {
        _context[key] = table.CreateComplexSet<string>(_context);
    }

    [Given(@"I store a collection of Basic objects as '([^']*)'")]
    public void GivenIStoreACollectionOfBasicObjectsAs(string key, Table table) {
        _context[key] = table.CreateComplexSet<Basic>(_context);
    }

    [Given(@"I store a Complex object as '([^']*)'")]
    public void GivenIStoreAComplexObjectAs(string key, Table table) {
        _context[key] = table.CreateComplexInstance<Complex>(_context);
    }

    [Given(@"I store a collection of complex objects as '([^']*)'")]
    public void GivenIStoreACollectionOfComplexObjectsAs(string key, Table table) {
        _context[key] = table.CreateComplexSet<Complex>(_context);
    }
```
