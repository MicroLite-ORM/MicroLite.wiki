The session factory is a thread safe object which can safely exist as a singleton for the duration of your application lifecycle. It can be registered in your IOC container as a singleton or simply stored as a static property if you do not use an IOC container. It is used to open individual sessions to the target database.

You can call the configuration process multiple times if you need to target different databases within the same application.

    class Program
    {
        // For this example, create static properties. Ideally these would be registered in an IOC container instead.
        public static ISessionFactory NorthwindSessionFactory { get; private set; }
        public static ISessionFactory PubsSessionFactory { get; private set; }

        static void Main(string[] args)
        {
            Program.NorthwindSessionFactory = Configure
                .Fluently() 
                .ForConnection("NorthwindDB")
                .CreateSessionFactory();

            Program.PubsSessionFactory = Configure
                .Fluently()
                .ForConnection("PubsDB")
                .CreateSessionFactory();
        }
    }

Next: [Querying](Querying)