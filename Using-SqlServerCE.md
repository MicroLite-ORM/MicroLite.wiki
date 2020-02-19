## Version Support

MicroLite is built to work with any version of SQL Server Compact Edition from 4.0 onwards but requires Microsoft.SqlServer.Compact to be installed as the .NET framework does not ship a native provider for SqlServerCe.

**Support for SQL Server Compact Edition is being removed in MicroLite 7.0**

## Installing the Provider

Install the [Microsoft.SqlServer.Compact](http://www.nuget.org/packages/Microsoft.SqlServer.Compact) nuget package:

    Install-Package Microsoft.SqlServer.Compact

## Register the Provider

Add the section to your app.config/web.config so that the .NET framework knows about the Microsoft.SqlServer.Compact provider:

```xml
<system.data>
    <DbProviderFactories>
      <remove invariant="System.Data.SqlServerCe.4.0" />
      <add name="Microsoft SQL Server Compact Data Provider 4.0"
           invariant="System.Data.SqlServerCe.4.0"
           description=".NET Framework Data Provider for Microsoft SQL Server Compact"
           type="System.Data.SqlServerCe.SqlCeProviderFactory, System.Data.SqlServerCe,
                 Version=4.0.0.0, Culture=neutral, PublicKeyToken=89845dcd8080cc91" />
    </DbProviderFactories>
</system.data>
```

_Make sure that the version specified matches the version you have installed or you will get an exception thrown by the .NET runtime at startup when it tries to resolve the assembly._

## Connection String

Add a named connection string for your Database specifying the provider name.

```xml
<connectionStrings>

    <add name="SqlServerCeDb"
         connectionString="Data Source=C:\Source\SqlCe.sdf"
         providerName="System.Data.SqlServerCe.4.0" />

</connectionStrings>
```

## Configuring the Connection

Create a session factory using the `ForSqlServerCeConnection` extension method supplying the name of the connection string you added to the app.config/web.config.

```csharp
using MicroLite;
using MicroLite.Configuration;

static void Main(string[] args)
{
    var sessionFactory = Configure
        .Fluently()
        .ForSqlServerCeConnection("SqlServerCeDb")
        .CreateSessionFactory();

    ...
}
```

## Supported Identifier Strategies

MicroLite supports the following Identifier Strategies for SqlServerCe:

* Assigned
* DbGenerated (using identity columns) 

## Additional Notes

* Applications which use the SqlServerCe provider must be compiled as 32bit
* When performing paged queries, you must specify an ORDER BY clause (Order by the id if you do not want to order by another column)

See the [Getting Started](https://github.com/TrevorPilley/MicroLite/wiki#getting-started) guide for further details on using MicroLite.