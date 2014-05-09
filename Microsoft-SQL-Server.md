## Version Support

MicroLite is built to work with any version of Microsoft SQL Server from 2005 onwards and uses the SqlClient provider supplied with the .NET framework.

## Connection String

Add a named connection string for your Database specifying the provider name.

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

See the [Getting Started](https://github.com/TrevorPilley/MicroLite/wiki#getting-started) guide for further details on using MicroLite.