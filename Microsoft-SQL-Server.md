## Connection String

Add a named connection string using the SqlClient provider provided with the .NET framework.

```xml
<connectionStrings>
    <add name="NorthwindDB"
         connectionString="Data Source=localhost;Initial Catalog=Northwind;Persist Security Info=False;Integrated Security=SSPI;"
         providerName="System.Data.SqlClient" />
</connectionStrings>
```

## Configuring the Connection

Create a session factory using the `ForMsSqlConnection` extension method supplying the name of the connection string you added to the app.config/web.config.

```csharp
using MicroLite;
using MicroLite.Configuration;

static void Main(string[] args)
{
    var sessionFactory = Configure
        .Fluently()
        .ForMsSqlConnection("NorthwindDB")
        .CreateSessionFactory();

    ...
}
```