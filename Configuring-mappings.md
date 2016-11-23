# ExtendedEntityTypeConfiguration

All entity mapping configurations should be written inside mapping classes which inherits `ExtendedEntityTypeConfiguration<TEntity>`. This class itself inherits `EntityTypeConfiguration<TEntity>` so you can write all normal **Fluent API** mappings freely. This class below handy functions for configuration:

## HasUnique

This is used to mark properties as unique. Either single property or combination of them can be marked as unique like:

`this.HasUnique(m => m.DocNumber);`

or

`this.HasUnique(m => new { m.DocType, m.DocNumber });`

Unique properties are used to define state of entity. Please note that, query is generated according to unique properties _if only primary key(keys) has default value_. Only _primitive properties_ can be marked as unique.

## HasStateDefiner

Mark properties _state of which has to be defined before entity itself_ in order to be able to correctly define state of entity itself. These properties are those uniqueness of which can be determined easily according to their property values. Properties from which state of entity is dependant from and which are in **one-to-one relationship** with this entity should be marked. Parents of entity or entities which are in many-to-one relationship with this entity should not be marked, they are automatically ordered. For example, imagine that you have top level `Party` model and two main models called `Person` and `Company`. `Party` model is used to relate _Adresses_ and etc.:

```C#
public class Party
{
    public int PartyId { get; set; }
    public short TypeId { get; set; }

    // Navigation properties
    public Person Person { get; set; }
    public Company Company { get; set; }

    public ICollection<AddressRelation> AddressRelations { get; set; }
}
```

```C#
public class Person
{
    public int PersonId { get; set; }
    public string DocumentNumber { get; set; } // Unique property

    // Navigation properties
    public Party Party { get; set; }
}
```

```C#
public class Company
{
    public int CompanyId { get; set; }
    public int RegistrationNumber { get; set; } // Unique property

    // Navigation properties
    public Party Party { get; set; }
}
```

Here we can easily define state of `Person` and `Company`, thanks to unique properties `DocumentNumber` and `RegistrationNumber` respectively. We do not have any unique key to define state of `Party` model, but, if we define state of `Person` or `Company`, we can define state of `Party` model using its primary key (_primary key(s) of entity is set and synchronized when defining its state using this API_). Shortly, `Person` or `Company` can define state of `Party`. We can tell this to API in the mapping configuration of `Party` model, using this method like below:

```
this.HasStateDefiner(m => m.Person);
this.HasStateDefiner(m => m.Company);
```

Now, API will define state of `Person` or `Company` before trying to define state of `Party`.

## ExtendedProperty

This method is helper method to configure properties of entity _separately_. It is equivalent to `Property` method of `EntityTypeConfiguration`. Returns `ExtendedPropertyHelper` to be able to work on property. Usage is as following:

`this.ExtendedProperty(m => m.Surname);`


***

# ExtendedPropertyHelper

This helper class to configure individual properties and to preserve fluent mapping.

## ShouldNotBeCompared

Mark property as _should not be compared_ to define if entity or property should be updated. This property _will not be checked against database_ value to detect if values has been changed. If _any_ other property has been changed this property will also be _updated to its current value_. For example, if our model has `EditDate` property, and this property is set to `DateTime.Now` in the model constructor, then even if no other property has been changed _update_ query will be sent to update `EditDate` property. As it is not intended behaviour, we can eliminate this using `ShouldNotBeCompared` like:

```
this.ExtendedProperty(m => m.EditDate)
    .ShouldNotBeCompared();
```

Now, if nothing has changed update query will not be sent to update `EditDate`, but if any of properties altered then `EditDate` will also be updated to current value.

## NotUpdatable

Mark property as _not updatable_. Not updatable properties _will not be updated after inserted_. Not updatable properties _will not be checked against database_ to define if value of property has been changed. For example, it is not reasonable to update `RegistrationDate` property. Even if it has different value in our model, we should not send update query for this property. We can mark it as not updatable as following:

```
this.ExtendedProperty(m => m.RegistrationDate)
    .NotUpdatable();
```