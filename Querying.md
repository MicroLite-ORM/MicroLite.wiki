The way to query data from a SQL database is by writing an SQL query. Therefore, MicroLite ORM does not provide any custom query language, OO facade or Linq provider. These always have limitations and ultimately just end up producing SQL anyway. It is always easier and more performant to simply write an SQL statement.

Any queries that MicroLite generates are parameterised and it is recommended that all user created queries are parameterised. MicroLite will always generate parameters as `@p0`, `@p1`, `@p2` etc. It is recommended that you use the same syntax unless you are calling a stored procedure in which case you would need to specify the parameter names.

The MicroLite `SqlQuery` object encapsulates the query text and any parameter values required for the query.

_NOTE: In all queries (including those shown using `SqlBuilder`, the SQL statement (select list, where clause & order by) should always refer to the column names in the table, not the property names._

A basic query with no parameters.

    var query = new SqlQuery("SELECT [CustomerId], [Name], [DoB], [StatusId] FROM [Customers]");

A parameterised query.

    var query = new SqlQuery("SELECT [CustomerId], [Name], [DoB], [StatusId] FROM [Customers] WHERE [Dob] > @p0", new DateTime(1980, 1, 1));

_Note - Objects will be populated based upon the values in the select list which allows you to choose which properties are populated, however take care if you then want to issue an update based upon a partially read object as it could result in data loss (e.g. nulling or zeroing existing values)._

A query which executes a stored procedure. The syntax has been simplified, you just add the parameter names and the values in the order specified in the query text.

    var query = new SqlQuery("EXEC CustomersByStatus @StatusId", CustomerStatus.Active);

The recommended approach for queries is to create a class that contains them per type being queried. This allows you to maintain them easily and easily see what queries you already have to promote re-use and reduce duplication. It also makes it easier to unit test code to ensure that the correct query is being used.

    public static class CustomerQueries
    {
        // Use a field to store the selection criteria and table as they will usually be the same for each query of a specific type.
        private const string selectFrom = "SELECT [CustomerId], [Name], [DoB], [StatusId] FROM [Customers] ";

        public static SqlQuery FindByStatus(CustomerStatus customerStatus)
        {
            return new SqlQuery(selectFrom + "WHERE [StatusID] = @p0", customerStatus);
        }

        ...
    }

To use it, you can then call

    var query = CustomerQueries.FindByStatus(CustomerStatus.Active);

There are times when you need to add additional constraints to a query (e.g. when performing a search on varying input combinations). To make this easier, MicroLite includes a SqlBuilder class which can be used to easily build up a query conditionally.

To use the `SqlBuilder`, add a using statement for the namespace it lives in `using MicroLite.Query;`

You can then write queries as follows:

The basic example shown above:

    var query = SqlBuilder.Select("CustomerId", "Name", "DoB", "StatusId")
        .From("Customers")
        .ToSqlQuery();

The parameterised example shown above:

    var query = SqlBuilder.Select("CustomerId", "Name", "DoB", "StatusId")
        .From("Customers")
        .Where("DoB > @p0", new DateTime(1980, 1, 1))
        .ToSqlQuery();

A slightly more complex example:

    var query = SqlBuilder.Select("CustomerId", "Name", "DoB", "StatusId")
        .From("Customers")
        .Where("Name LIKE @p0", "%John Smith%")
        .AndWhere("StatusId = @p0", CustomerStatus.Active)
        .OrderByAscending("DoB")
        .ToSqlQuery();

There is also a convenience method to pre specify all columns and the table name, it shortcuts the Select() and From() methods so you can add where and order by statements after.

    var query = SqlBuilder.SelectFrom(typeof(Customer)).ToSqlQuery();

    var query = SqlBuilder.SelectFrom(typeof(Customer)).Where("DoB > @p0", new DateTime(1980, 1, 1)).ToSqlQuery();

There are a few things to note and understand about the SqlBuilder.

* Although we have gone through the fluent api in a single chain, we could pass the result of `Select().From().Where()` to other methods to conditionally append values.
* The fluent API will return the valid options after each method call, when you have built up the query, call `.ToSqlQuery()` to return the query as an `SqlQuery` (the type shown in the examples above).
* The parameters are named `@pX` where X is the zero indexed position of the argument value in the argument parameters.
* Each time we add to the where clause, we start at zero again.
* We can refer to the same argument value multiple times

    `var customerName = !string.IsNullOrEmpty(customerNameTextBox.Text) ? customerNameTextBox.Text : null;`

    `.Where("Name LIKE @p0 OR @p0 IS NULL", customerName)`

* `.AndWhere()` will AND the criteria, there is also an `.OrWhere()` which will OR the criteria however it is important to understand that these are all appended.

So the following query

    .Where("Name = @p0", "Fred")
    .AndWhere("StatusId = @p0", CustomerStatus.Active)
    .OrWhere("StatusId = @p0", CustomerStatus.Disabled)

would produce the following SQL:

    WHERE (Name = @p0) AND (StatusId = @p1) OR (StatusId = @p2)

If you wanted to produce 

    WHERE (Name = @p0) AND (StatusId = @p1 OR StatusId = @p2)

you would need to construct the query as follows:

    .Where("Name = @p0", "Fred")
    .AndWhere("StatusId = @p0 OR StatusId = @p1", CustomerStatus.Active, CustomerStatus.Disabled)

Next: [Logging](Logging)