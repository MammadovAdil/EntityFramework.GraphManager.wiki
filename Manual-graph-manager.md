After automatically adding or updating entities `AddOrUpdate` and `DefineState` methods returns `IManualGraphManager<TEntity>` interface to continue working and manually managing entities. 

# IManualGraphManager

Currently we can think of this interface as wrapper for DbContext for manual operations.

## EntityCollection

This property stores entities, state of which has been defined using `AddOrUpdate` or `DefineState` method.

## Entry

Is used to get entry relevant to entity. Returns `IEntryHelper<TEntity>`.

***

# IEntryHelper

Helper interface similar to `Entry` from _EntityFramework_. Is used to change _State_ of entity or to mange properties.

## State

Get or set state of entry.

## Property

Get property of entry to manage. Returns `IEntryPropertyHelper<TProperty>`

***

# IEntryPropertyHelper

Helper interface to manage individual properties of entry. 

## IsModified

Is used to get or set if property is modified and should be updated.

## Value

Is used to get current value of property.

**Note:** New features can be added to `IManualGraphManager` as needed. You can also request if you need any.
