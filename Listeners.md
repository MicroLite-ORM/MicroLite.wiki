Listeners are one of the ways you can inject custom code into the MicroLite pipeline.

Some common uses for Listeners are:

* Auditing records (created by/updated by)
* Assigning user generated identifier values (e.g. Guids)

There are currently 6 methods defined by the `IListener` interface which are called during write operations:

```csharp
void AfterDelete(object instance, int rowsAffected);
void AfterInsert(object instance, object executeScalarResult);
void AfterUpdate(object instance, int rowsAffected);
void BeforeDelete(object instance);
void BeforeInsert(object instance);
void BeforeUpdate(object instance);
```

There is also a `Listener` class which implements each method as `virtual` with no implementation which is more convenient if you only want to implement part of the interface.

## Invocation

The `Listeners` collection acts in the same way as a stack with each item added at the top, keep this in mind if you need your listeners invoked in a specific order.

```csharp
Listener.Listeners.Add(new Listener1());
Listener.Listeners.Add(new Listener2()); // Listener2 will be added above Listener1 at the top of the collection
```

For example, when an object is inserted they will be invoked in the following order:

```csharp
// Listener2 will be called first as it was the last item added to the collection
Listener2.BeforeInsert(object instance)
Listener1.BeforeInsert(object instance)
// The listeners are then called in reverse order for the AfterX methods.
Listener1.AfterInsert(object instance, object executeScalarResult)
Listener2.AfterInsert(object instance, object executeScalarResult)
```

## Example 1 - Auditing

Firstly, define an interface which exposes the audit properties which can be implemented by any of your classes:

```csharp
public interface IAuditable
{
	public DateTime Created { get; set; }
	public string CreatedBy { get; set; }
	public DateTime? LastModified { get; set; }
	public string LastModifiedBy { get; set; }
}
```

Secondly, define an `IListener` which acts upon the interface:

```csharp
using MicroLite.Listeners;

public class AuditListener : Listener
{
    protected override void BeforeInsert(object instance)
    {
        // cast the instance safely in case not all entities implement IAuditable.
        var auditable = instance as IAuditable;
 
        if (auditable != null)
        {
            auditable.Created = DateTime.Now;
            auditable.CreatedBy = Environment.UserName;
        }
    }

    protected override void BeforeUpdate(object instance)
    {
        // cast the instance safely in case not all entities implement IAuditable.
        var auditable = instance as IAuditable;
 
        if (auditable != null)
        {
            auditable.LastModified = DateTime.Now;
            auditable.LastModifiedBy = Environment.UserName;
        }    
    }
}
```

Lastly, in your application startup:

```csharp
using MicroLite.Configuration;
using MicroLite.Listeners;

// Register the custom AuditListener.
Listener.Listeners.Add(new AuditListener());

...

Configure
    .Fluently()
    ...
```

## Example 2 - Assigning User Generated Identifier Values

If you don't use database generated (identity/auto increment) keys for some classes you use with MicroLite but instead rely on Guids generated in code, you can still move this concern into the infrastructure by creating a listener which is responsible for populating the ID with a new Guid:

```csharp
using System;
using MicroLite.Listeners;
using MicroLite.Mapping;
 
public class GuidListener : Listener
{
    public override void BeforeInsert(object instance)
    {
        var objectInfo = ObjectInfo.For(instance.GetType());
 
        if (objectInfo.TableInfo.IdentifierStrategy == IdentifierStrategy.Assigned
            && objectInfo.TableInfo.IdentifierColumn.PropertyInfo.PropertyType == typeof(Guid))
        {
            var identifier = Guid.NewGuid();
 
            objectInfo.SetIdentifierValue(instance, identifier);
        }
    }
}
```

Then register it in the application startup:

```csharp
using MicroLite.Configuration;
using MicroLite.Listeners;

// Register the custom GuidListener.
Listener.Listeners.Add(new GuidListener());

...

Configure
    .Fluently()
    ...
```