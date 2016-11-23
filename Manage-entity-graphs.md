All entity graphs/models are managed through extenison methods from `EFGraphExtensions` class which is in the `Ma.EntityFramework.GraphManager`. Simply add `using Ma.EntityFramework.GraphManager;` line to your code and you are ready to go. There are a few methods with different overloads. They are the main methods which you need to use. Let's get familiar with them:

## AddOrUpdate

This the _main method_ of this API. You can automatically define state of entity graph with dozens of childs using single line of code. The overloaded version also takes list of entities to make things easier. This method will add entity to approriate _set_ in context, define state, deal with duplicates and much more. Child entities will also undergo same processes. In return you will get `IManualGraphManager<TEntity>` to continue working on entity _manually_. Usage:

`var manualGraphManager = context.AddOrUpdate(entity);`

## DefineState

This is alternative to `AddOrUpdate` method, but it will not add entity to set for you. Use this method instead of `AddOrUpdate` if you want to manage adding entity yourself. It also will define state of entity, if entity already exists in the source and values has not been altered, set the state to `Unchanged`, else if values has been changed set the state of **changed properties only** to `Modified`, otherwise set the state of entity to `Added`. This method has overload, in which you can define stete of entity itself and ignore child entities. Please note that, overload which takes _no argumets_ will define state of **all entities** in the context (`context.DefineState();`).  Keep in mind that, using `AddOrUpdate` is recomended instead of using `DefineState`. This method also has overload which takes list of entities for convenience. Usage

```
context.Persons.Add(person);
var manualGraphManager = context.DefineState(entity, false);
```

## DetachWithDependants

Helper method to detach entity together with all its child entities. Usage:

`context.DetachWithDependants(entity);`

## GetPrimaryKeys

Helper method to get primary key names according to entity type name. This method can be useful when logging. For example, you can get primary key names and add them to log table when exception is thrown, to find entity and exception situation easily. Usage:

```
List<string> primaryKeys = context
    .GetPrimaryKeys(typeof(Person).Name);
```

## GetUniqueProperties

Helper method to get unique key names according to entity type name. This is similar method to `GetPrimaryKeys` and can be used for similar reasons. This will return unique keys that you configured using `HasUnique` method. Usage:

```
List<string> uniqueKeys = context
    .GetUniqueProperties(typeof(Person).Name);
```
