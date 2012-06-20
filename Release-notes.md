### 1.0.0-rc3
Released: 20th June 2012

**Changes**
* Fixed issue #23 - Configure.cs setting this.options.ConnectionName line 109
* Small change to enable more simple configuration when using MicroLite.Extensions.Mvc

**THIS IS THE LAST PLANNED BUILD PRIOR TO 1.0.0**

***

### 1.0.0-rc2
Released: 19th June 2012

**Changes**

Updates to transaction management.

***

### 1.0.0-rc1
Released: 18th June 2012

**Changes**
* Issue #21 - Committing transaction should close connection.

Configuration changes

***

### 1.0.0-beta
Released: 17th June 2012

**Changes**
* Issue #12 - Add an IdentifierStrategy for GUID.
* Issue #14 - SqlQuery should implement .Equals().
* Issue #15 - Increase log level for SQL command text to Info.
* Issue #18 - Object cannot be cast from DBNull to other types.
* Issue #19 - Null strings in a column result in empty strings in the property.
* Issue #20 - **Breaking** Move attributes into MicroLite.Mapping

***

### 1.0.0-alpha7
Released: 12th June 2012

**Changes**
* Fixed issue 11 - Identifier property value should be included on insert for IdentifierStrategy.Assigned.
* **Breaking** Renamed `IdentifierStrategy.DbGenerated` to `IdentifierStrategy.Identity` for future proofing.

***

### 1.0.0-alpha6
Released: 10th June 2012

**Changes**
* Fixed issue 8 - ObjectBuilder throws exception converting DBNull to nullable ValueType.

***

### 1.0.0-alpha5
Released: 10th June 2012

**Changes**
* Fixed issue 7 - ObjectBuilder throws exception converting int to nullable int.

***

### 1.0.0-alpha4
Released: 10th June 2012

**Changes**
* Fixed issue 6 - The argument count check needs to cater for the same argument being used multiple times.

***

### 1.0.0-alpha3
Released: 10th June 2012

**Changes**
* Fixed issue 2 - ObjectInfo throws exception if identifier property is a reference type.

***

### 1.0.0-alpha2
Released: 8th June 2012

**Changes**
* Updated nuspec as it was including system namespaces it didn't need to.

***

### 1.0.0-alpha
Released: 7th June 2012

Initial build for .net 3.5 (Client) and .net 4.0 (Client)