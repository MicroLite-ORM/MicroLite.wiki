Logging support in MicroLite is completely abstracted from the actual logging framework. This means that you can tell MicroLite to use the logging framework of your choice, it doesn't force you to use any specific framework. If you're already using logging framework X, great just plug it in & MicroLite will write to the same log.

To ease the configuration of logging, there are currently extension packages for MicroLite to use Log4Net or NLog (probably the 2 most popular logging frameworks for .net). To use either of these, simply install the MicroLite.Extensions.Log4Net or MicroLite.Extensions.NLog package. You then simply call the `.WithLog4Net()` or `.WithNLog()` method in your configuration code:

    using MicroLite;
    using MicroLite.Configuration;

    static void Main(string[] args)
    {
        Configure
            .Extensions()
            .WithLog4Net(); // or .WithNLog();
    }

It is recommended that you set the logger before any other extensions to give them the opportunity to write to the log.

The log4net and NLog extensions assume that any configuration of the logging framework is done before they are registered with MicroLite. They do not setup any configuration themselves.

To find out more about extensions, check out the [Extensions](Extensions) guide.

The details for the MicroLite logging extensions can be found at:

[MicroLite.Extensions.Log4Net wiki](https://github.com/TrevorPilley/MicroLite.Extensions.Log4Net/wiki)

[MicroLite.Extensions.NLog wiki](https://github.com/TrevorPilley/MicroLite.Extensions.NLog/wiki)