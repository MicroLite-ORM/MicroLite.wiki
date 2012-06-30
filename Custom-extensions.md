There are a number of ways to extend the MicroLite framework:

1. Listeners - listeners are called at various points within an `ISession` e.g. `BeforeInsert` or `BeforeUpdate`.
2. Loggers - If you use a logging framework other than log4net or NLog (for which extensions already exist).
3. Mapping Convention - If you don't like attributes and want to use xml or some other method of mapping classes to tables.

### Listeners
If you want to create your own listeners (to do validation or such like) you can create and add your own `IListener`. The easiest way to do this is to inherit from `MicroLite.Listeners.Listener` which is an abstract class which implements `IListener` however it implements all the methods as virtual with no specific implementation. This makes it easy to just deal with the methods you are interested in by simply overriding them and not having to have other methods with no body.

    public class MyListener : MicroLite.Listeners.Listener
    {
        public override void BeforeInsert(object instance)
        {
            // do something with the object.
        }
    }

Then to make sure it is called, in your application startup:

    using MicroLite.Listeners;

    Listener.Listeners.Add<MyListener>();