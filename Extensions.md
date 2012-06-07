The MicroLite framework has been build with extension points.

Extensions are presented as extension methods to the IConfigureExtensions interface and can be used by installing an extension pack via NuGet and then in the application startup, loading them.

    using MicroLite;
    using MicroLite.Configuration;

    static void Main(string[] args)
    {
        // The IConfigureExtensions interface is exposed by the Configure.Extensions method:
        Configure.Extensions()

        // All extensions should be loaded before configuring the connection.
        Configure.Fluently().ForConnection("Northwind")...
    }

Extensions apply to all configured connections.

See [Logging](Logging) for an example of using a specific logging framework.