MicroLite supports mapping any .NET primitive type and some complex types to database types. The following table lists the currently supported type mapping:

_TODO: populate the values for MySql, PostgreSQL and SQLite_

## Date and Time Mapping

.NET (C#) | MS SQL Server | MySql | PostgreSQL | SQLite
------------- | ------------- | ------------- | ------------- | -------------
DateTime | date, datetime, datetime2, smalldatetime |  |  |  |
DateTimeOffset | datetimeoffset |  |  |  |
TimeSpan | time |  |  |  |

## Numeric Mapping

.NET (C#) | MS SQL Server | MySql | PostgreSQL | SQLite
------------- | ------------- | ------------- | ------------- | -------------
bool | bit |  |  |  |
byte | tinyint |  |  |  |
short | smallint |  |  |  |
int | int |  |  |  |
long | bigint |  |  |  |
float | float, real |  |  |  |
double | float |  |  |  |
decimal | decimal, smallmoney, money, numeric |  |  |  |

## Text and XML Mapping

.NET (C#) | MS SQL Server | MySql | PostgreSQL | SQLite
------------- | ------------- | ------------- | ------------- | -------------
char | char(1) |  |  |  |
string | char(n), nchar(n), varchar(n), nvarchar(n), ntext, text |  |  |  |
XDocument | varchar(n), nvarchar(n), text, ntext, xml |  |  |  |

## Other

.NET (C#) | MS SQL Server | MySql | PostgreSQL | SQLite
------------- | ------------- | ------------- | ------------- | -------------
Enum | tinyint, smallint, int, bigint |  |  |  |
Guid | uniqueidentifier |  |  |  |
Uri | char(n), nchar(n), varchar(n), nvarchar(n) |  |  |  |
