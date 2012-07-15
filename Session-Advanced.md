The [ISession](Session) also exposes an advanced property which exposes some additional methods.

## Delete by Identifier

If you only have the identifier value (e.g. in a WcfService or MVC Controller), it is not necessary to read an object to simply delete it. Delete returns a boolean value indicating whether the record was deleted successfully or not. If you choose to do so, you can act upon this to inform the user whether the delete was successful.

    bool deleted;

    using (var session = sessionFactory.OpenSession())
    {
        using (var transaction = session.BeginTransaction())
        {
            // Supply the type you want to delete and the identifier for it.
            deleted = session.Advanced.Delete(typeof(Customer), 123456);

            transaction.Commit();
        }
    }

## Execute

## ExecuteScalar

Execute Scalar can be used to execute a query that returns a single result such as performing a count.

    using (var session = sessionFactory.OpenSession())
    {
        var query = new SqlQuery("SELECT COUNT(CustomerId) FROM Customers");

        int customerCount = session.Advanced.ExecuteScalar<int>(query);
    }

Next: [Querying](Querying)