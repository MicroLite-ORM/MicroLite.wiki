### 2.0.2
Released 7th October 2012

**Changes**
* #114 - Expand the scope of the lock in ObjectInfo.For

***

### 2.0.1
Released 27th September 2012

**Changes**
* #93 - SqlBuilder produces invalid Sql if OrderBy is called multiple times.
* #94 - Session.ExecuteAllQueries should not combine queries if only one query.
* #95 - Make SqlUtil.ReNumberParameters more efficient.
* #96 - Check argument count before command text in SqlQuery.Equals.
* #98 - Look at removing locking in ObjectInfo.For.
* #100 - Consolidate all database specific logic.
* #102 - SqlQuery.GetCommandType should return Text for batch queries.
* #103 - SqlQuery.GetCommandText should return full command Text for batch queries.
* #105 - Object methods visible in API.
* #106 - IHideObjectMembers should only be implemented in interfaces.

***

### 2.0.0
Released 18th September 2012

**Changes**
* #4 - Add support for a projection
* #61 - Add the ability to include an associated object as a single batch query.
* #63 - Add a TotalResults property to PagedResult<T>.
* #64 - Create a chm help file.
* #65 - Add the ability to include many associated objects as a single batch query.
* #74 - Review and update exception messages to be as helpful as possible.
* #75 - Refactor ISqlBuilder to allow other databases to be supported.
* #76 - Add a helper method for 'Select Count' to SqlBuilder.
* #77 - **Breaking** Update SqlBuilder Api.
* #79 - Add a helper method for 'Select Sum' to SqlBuilder.
* #80 - Add a helper method for 'Select Min' to SqlBuilder.
* #81 - Add a helper method for 'Select Max' to SqlBuilder.
* #82 - Add a helper method for 'Select Avgerage' to SqlBuilder.
* #84 - Add GroupBy to SqlBuilder.
* #85 - Add ability to alias Sum, Count, Min, Max and Average results.
* #86 - Add examples to the XML comments so they are added to the compiled help.
* #87 - Add the ability to include a scalar result as a single batch query.
* #88 - **Breaking** In SqlBuilder, change OrderByAscending and OrderByDescending to accept multiple column names.
* #89 - Add the ability to capture the session id in a logging context.
* #90 - Re-Writing parameters should not happen if the query is a stored procedure..
* #91 - Add a MoreResultsAvailable property to PagedResults.

Also, see the blog post for additional information [MicroLite 2.0 Enhancements](http://microliteorm.wordpress.com/2012/09/19/microlite-2-0-enhancements/)

***

### 1.2.2
Released 29th July 2012

**Changes**
* #68 - Add an overload for ISession.Single which accepts an SqlQuery.
* #69 - Add read only IsolationLevel property to ITransaction.

***

### 1.2.1
Released 14th July 2012

**Changes**
* #36 - Update logging messages
* #37 - Refactor Configure class
* #40 - Review xml comments
* #46 - Two properties mapped to same Column
* #47 - Session.BeginTransaction should throw ObjectDisposedException
* #48 - This SqlTransaction has completed; it is no longer usable. thrown by Transaction.Dispose
* #49 - Transaction should throw ObjectDisposedException in Commit and Rollback if already disposed
* #50 - ITransaction should include an Active, Committed and RolledBack property
* #51 - BeginTransaction should re-use same transaction if Active
* #53 - Query with parameter of wrong type
* #54 - If an exception is thrown by IDbReader.Read() it should be wrapped and thrown inside a MicroLiteException
* #55 - Transaction should not try and rollback if faulted
* #56 - Calling Commit more than once should throw an InvalidOperationException
* #57 - Calling RollBack more than once should throw an InvalidOperationException
* #58 - Calling RollBack if Committed successfully should throw an InvalidOperationException
* #59 - IDbReader is not closed on error

***

### 1.2.0
Released 1st July 2012

**Changes**
* #13 - Only load IListeners for Identifier Strategies when we actually use them (implemented this in a different way, see [Extensions](Extensions) for further details of how to specify which are used).
* #26 - Add support for 'Insert' only properties
* #28 - Add support for 3rd party extensions
* #31 - Add support for 'Update' only properties
* Fixed issue #35 - Existing Session Factory should be returned if already created
* #38 - Reduce number of times ObjectInfo.For is called

***

### 1.1.0
Released: 27th June 2012

No changes above 1.1.0-alpha.

***

### _1.1.0-alpha_
Released: 26th June 2012

**Changes**
* **Breaking** the attribute mapping has been changed, it's now strictly opt-in. Attributes must be applied to class, all properties and the identifier property.
* Fixed issue #25 - Add a Timeout property to SqlQuery.
* Fixed issue #32 - Paged - PagedResult properties include ResultsPerPage.

This version also enables custom mapping conventions to be built and used by implementing the `IMappingConvention` interface and supplying to `Configure.Extensions`.

***

### 1.0.0
Released: 22nd June 2012

No changes above 1.0.0-rc3.

***

### _1.0.0-rc3_
Released: 20th June 2012

**Changes**
* Fixed issue #23 - Configure.cs setting this.options.ConnectionName line 109
* Small change to enable more simple configuration when using MicroLite.Extensions.Mvc

**THIS IS THE LAST PLANNED BUILD PRIOR TO 1.0.0**

***

### _1.0.0-rc2_
Released: 19th June 2012

**Changes**

Updates to transaction management.

***

### _1.0.0-rc1_
Released: 18th June 2012

**Changes**
* Issue #21 - Committing transaction should close connection.

Configuration changes

***

### _1.0.0-beta_
Released: 17th June 2012

**Changes**
* Issue #12 - Add an IdentifierStrategy for GUID.
* Issue #14 - SqlQuery should implement .Equals().
* Issue #15 - Increase log level for SQL command text to Info.
* Issue #18 - Object cannot be cast from DBNull to other types.
* Issue #19 - Null strings in a column result in empty strings in the property.
* Issue #20 - **Breaking** Move attributes into MicroLite.Mapping

***

### _1.0.0-alpha7_
Released: 12th June 2012

**Changes**
* Fixed issue 11 - Identifier property value should be included on insert for IdentifierStrategy.Assigned.
* **Breaking** Renamed `IdentifierStrategy.DbGenerated` to `IdentifierStrategy.Identity` for future proofing.

***

### _1.0.0-alpha6_
Released: 10th June 2012

**Changes**
* Fixed issue 8 - ObjectBuilder throws exception converting DBNull to nullable ValueType.

***

### _1.0.0-alpha5_
Released: 10th June 2012

**Changes**
* Fixed issue 7 - ObjectBuilder throws exception converting int to nullable int.

***

### _1.0.0-alpha4_
Released: 10th June 2012

**Changes**
* Fixed issue 6 - The argument count check needs to cater for the same argument being used multiple times.

***

### _1.0.0-alpha3_
Released: 10th June 2012

**Changes**
* Fixed issue 2 - ObjectInfo throws exception if identifier property is a reference type.

***

### _1.0.0-alpha2_
Released: 8th June 2012

**Changes**
* Updated nuspec as it was including system namespaces it didn't need to.

***

### _1.0.0-alpha_
Released: 7th June 2012

Initial build for .net 3.5 (Client) and .net 4.0 (Client)