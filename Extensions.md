The MicroLite framework has been build with extension points.

Extensions are presented as extension methods to the IConfigureExtensions interface and can be used by installing an extension pack via NuGet and then in the application startup, loading them.

    using MicroLite;
    using MicroLite.Configuration;

    static void Main(string[] args)
    {
        // The IConfigureExtensions interface is exposed by the Configure.Extensions method:
        Configure
            .Extensions()
            //.WithLog4Net() or .WithMvc()

        // All extensions should be loaded before configuring the connection.
        Configure.Fluently().ForConnection("Northwind")...
    }

Extensions apply to all configured connections.

*Optional Performance Tweak available in MicroLite 1.2 onwards:*

All Identifier Strategiess are implemented as IListener implementations and by default, all are loaded. However if you know you are only using one strategy in your application (e.g. all classes are mapped using Identity) you can explicitly just load the 'IdentityListener` which will reduce the number of actions that occur in the session pipeline.

    using MicroLite.Listeners;

    static void Main(string[] args)
    {
        Listener.Listeners.Clear(); // Clear all default IListeners.
        Listener.Listeners.Add<IdentityListener>(); // We are only using Identity so load that on it's own.
    }

See [Logging](Logging) for an example of using a specific logging framework.

Also, see [Custom Extensions](Custom Extensions) if you want to create your own extensions.