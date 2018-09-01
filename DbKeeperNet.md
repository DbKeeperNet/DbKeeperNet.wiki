## Introduction
Do you work on a database project and you need quickly and simply distribute your new or modified database schema? **DbKeeperNet** is a right way for you.

**DbKeeperNet** is a project which goal is to provide a simple, easy to use and free ADO.NET platform for distribution of relational database schema updates/changes (database schema updater, RDBMS schema distribution tool, database migrations). You can use it freely in both commercial and non-commercial applications as you need.

As a part of your database creation process you can also manage your ASP.NET roles and accounts via member ship providers.

See [Feature plans](Requirements) for more information.

## Basic features
  * Fully compatible with MONO 4.5, .NET 2.0+
  * Highly [configurable](Configuration) functionality with support for user [extensions](Extensions)
  * In basic scenarious only a very little of code (for about 4 lines), behaviour of the engine can be configured in App.Config or Web.Config files
  * Update scripts are written in [XML](Sample update xml)
  * Planned with support for multiple database engines, single XML script may contain engine specific SQL commands for all application supported databases
  * .NET written custom steps can be used when SQL is not strong enough (such as data conversion etc.)
  * XML update script structure is strictly defined by [XSD schema](Current schema) which can be used in any XML editor with autocompletion (intellisense)
  * Supported databases: 
    * MSSQL 2000, MSSQL 2005, MSSQL 2008, MSSQL 2012 (including SQL EXPRESS DB)
    * MySQL
    * PostgreSQL
    * SQLite
    * Oracle
    * Firebird
  * Localized logging messages
  * Support for ASP.NET membership account and roles creation
