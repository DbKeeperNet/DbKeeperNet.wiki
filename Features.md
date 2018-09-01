  * Very simply usable.
  * Highly configurable.
  * Each upgrade step is executed in separated transaction (if supported by database service). In the case of failure all future steps are prohibited.
  * Support for different database engines:
    * MSSQL 2000, MSSQL 2005, MSSQL 2008 and SQL EXPRESS.
    * MySql Connector .NET support
    * PostgreSQL (Npgsql connector)
    * SQLite
    * Firebird
  * Provides guidance in keeping your database up-to-date
  * Allows writing custom extensions for databases, logging, script storage and preconditions.
  * SQL updates are stored in structured XML document as an embeded resource, as a disk file or any other location provided by a custom extension.
  * Single XML update script may contain alternative statements for different database types.
  * Supports custom updating steps written in .NET.
  * Rich set of built-in preconditions used for evaluation whether update should or shouldn't be executed.