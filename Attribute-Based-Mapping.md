The alternative to the Convention Based Mapping that MicroLite offers is Attribute Based Mapping. Attribute Based Mapping is _opt-in_ and achieved by applying attributes to the class and properties.

## Configuration

The Attribute Based Mapping is included in the main MicroLite assembly so you don't need to install an additional package. If you want to use Attribute Based Mapping, configure MicroLite to use the it in your application start-up:

```csharp
// Do this before calling Configure.Fluently()...
Configure.Extensions().WithAttributeBasedMapping();
```

## Mapping a Class to a Table

To specify the table name that the class is mapped to, apply the `MicroLite.Mapping.TableAttribute` to the class.

```csharp
[Table("Customers")]
public class Customer { }
```

If the database supports them, you an optionally specify a schema name.

```csharp
[Table("Sales", "Customers")]
public class Customer { }
```

## Mapping a Property to a Column

To specify the column name that a property is mapped to, apply the `MicroLite.Mapping.ColumnAttribute` to the property. Properties must also have a public `get` and `set` to be used by MicroLite.

```csharp
[Column("StatusId")] // Unless otherwise specified, the property can be inserted and updated.
public CustomerStatus Status { get; set; }
```

You can configure Insert or Update only properties.

```csharp
[Column("Created", allowInsert: true, allowUpdate: false)]
public DateTime Created { get; set; }

[Column("Updated", allowInsert: false, allowUpdate: true)]
public DateTime Updated { get; set; }
```

_Note: it is acceptable to have unmapped properties, if no `ColumnAttribute` is applied to a property, MicroLite will ignore it when generating Insert, Update or Select statements._

To specify the property which maps to the identifier column in the table and the identifier strategy, apply the `MicroLite.Mapping.IdentifierAttribute` to the property (this must be applied in addition to the ColumnAttribute).

```csharp
[Column("CustomerId")]
[Identifier(IdentifierStrategy.DbGenerated)]
public int Id { get; set; }
```

If you use `IdentifierStrategy.Sequence`, you also need to specify the sequence name:

```csharp
[Column("CustomerId")]
[Identifier(IdentifierStrategy.Sequence, "CustomerIdSequence")]
public int Id { get; set; }
```