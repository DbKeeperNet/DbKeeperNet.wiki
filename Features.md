Currently supported features

  * Very simply usable.
  * Highly configurable.
  * Each upgrade step is executed in separated transaction (if supported by database service). In the case of failure all future steps are prohibited.
  * Planned support for different database engines:
    * MSSQL 2000, MSSQL 2005, MSSQL 2008 and SQL EXPRESS.
    * MySql Connector .NET support
    * PostgreSQL (Npgsql connector)
    * SQLite ADO.NET 2.0 (http://sourceforge.net/projects/sqlite-dotnet2/)
    * Oracle Support (with .NET 2.0  built-in Oracle client)
    * Firebird 2.5
  * Provides guidance in keeping your database up-to-date
  * Allows writing custom extensions for databases, logging, script storage and preconditions.
  * SQL updates are stored in structured XML document as an embeded resource, as a disk file or any other location provided by a custom extension.
  * Single XML update script may contain alternative statements for different database types.
  * Supports custom updating steps written in .NET.
  * Rich set of built-in preconditions used for evaluation whether update should or shouldn't be executed.
  * DbKeeperNet provides deep logging of what is currently happening. Diagnostic output may be redirected thru standard .NET _System.Diagnostics.Trace_ class or _System.Diagnostics.TraceSource_ class or to a custom plugin allowing integration to already existing application diagnostics framework.
  * Localized logging messages
  * Support for log4net logging framework (http://logging.apache.org/log4net/index.html)