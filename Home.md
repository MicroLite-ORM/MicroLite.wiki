Welcome to the MicroLite wiki!

## _What is MicroLite?_
MicroLite is a small lightweight or "micro" object relational mapping framework for Microsoft .NET.

The core principles behind MicroLite are that:

* It should be simple to configure.
* Code using it should be easily testable in isolated unit tests.
* It should not use any external dependencies outside the .net base class libraries.
* It should be extensible, allowing users to choose how it interacts with other frameworks (for example logging).
* You shouldn’t have to inherit from any MicroLite classes or implement any MicroLite interfaces for your data entities.
* It should be simple to map classes to tables without having complicated and hard to maintain XML documents.

## _How does it work?_
MicroLite uses the concept of a database session `ISession`, this is the main API that you will use. It exposes the CRUD (Create, Read, Update and Delete) operations. Since you are querying an SQL database, all queries are written as parametrised SQL so you don't have to learn any custom query language or API. The configuration and SQL builder classes use fluent interfaces to make them easy to use.

_Please note: MicroLite currently supports Microsoft SQL Server, SQLite, MySQL and PostgreSQL_

To find out more, follow the [Getting Started](https://github.com/TrevorPilley/MicroLite/wiki/Getting-Started) guide and check the [Blog](http://microliteorm.wordpress.com) for more in-depth details, release notes and much more.

[![Powered by NDepend](https://github.com/TrevorPilley/MicroLite/raw/master/tools/PoweredByNDependLogo.PNG)](http://ndepend.com/)