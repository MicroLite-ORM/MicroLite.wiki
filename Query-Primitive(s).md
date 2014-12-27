## Primitive Queries
MicroLite supports returning primitive types, this allows you to specify `string`, `int`, `bool`, `DateTime` etc as the return type and retrieve an instance of that type containing the column value specified in the `SqlQuery`.

Primitive types can be used with the following methods:

* `ISession.Include.Many<T>();`
* `ISession.Include.Single<T>(SqlQuery);`
* `ISession.Fetch<T>();`
* `ISession.FetchAsync<T>();`
* `ISession.Paged<T>();`
* `ISession.PagedAsync<T>();`
* `ISession.Single<T>(SqlQuery);`
* `ISession.SingleAsync<T>(SqlQuery);`

### Example

```
// Create an ad-hoc query, this could select a single column from a table.
var query = new SqlQuery("SELECT DoB FROM Customers");

// Execute the query and return the results.
var results = session.Fetch<DateTime>(query);
 
foreach (var result in results)
{
    // The result will be the type
    Console.WriteLine(result);
}
```

This is supported in MicroLite 4.0 onwards and supports any primitive type or any type for which a [Type Converter](https://github.com/TrevorPilley/MicroLite/wiki/Type-Converters) is registered.