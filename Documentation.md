The _**Complex.SpecFlow.Assist**_ package adds extension methods to the Table object to help create **strongly typed** complex objects from a table definition in the `.feature` file.

Most of the time the domain objects, DTOs, or entities of your system contain more than simple properties.
The standard extension methods, that are provided in the _TechTalk.SpecFlow.Assist_ namespace, do not do the proper automatic mapping from the table definition to those complex objects.
The developer is left to do those mappings manually. 

The complex objects can have properties that represent primitive types, collections, dictionaries, tuples, and other complex types.

The library allows the creation of a **single instance from a vertical table** or **an array of instances from a horizontal table**.

With the combination of the table definition, the special keys introduced with this library, and the delegate method that allows post-creation configuration, it is possible to define a table that represents a **tree of objects** or even a **many-to-many SQL relationship**.

* [Instalation](https://github.com/AndreVianna/Complex.SpecFlow.Assist/wiki/1-Instalation)
* [The Basics](https://github.com/AndreVianna/Complex.SpecFlow.Assist/wiki/2-the-basics)
    * [Single Instance](https://github.com/AndreVianna/Complex.SpecFlow.Assist/wiki/2.1-single-instance)
    * [Collections](https://github.com/AndreVianna/Complex.SpecFlow.Assist/wiki/2.2-collections)
* [Using a Context](https://github.com/AndreVianna/Complex.SpecFlow.Assist/wiki/3-deserialization-context)
* [The GetUpdatedInstance delegate](https://github.com/AndreVianna/Complex.SpecFlow.Assist/wiki/4-GetUpdatedInstance-Delegate)
