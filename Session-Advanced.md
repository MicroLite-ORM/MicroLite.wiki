The [ISession](Session) also exposes an advanced property which exposes some additional methods.

## Delete by Identifier

If you only have the identifier value (e.g. in a WcfService or MVC Controller), it is not necessary to read an object to simply delete it.

    using (var session = sessionFactory.OpenSession())
    {
        using (var transaction = session.BeginTransaction())
        {
            // Supply the type you want to delete and the identifier for it.
            session.Advanced.Delete(typeof(Customer), 123456);

            transaction.Commit();
        }
    }

## Execute

## ExecuteScalar

Next: [Querying](Querying)