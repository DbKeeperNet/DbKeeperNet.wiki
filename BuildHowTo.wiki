#summary Describes how to build the DbKeeperNet.
#labels Featured

= Introduction =

This page describes how to build DbKeeperNet projects since release 1.2.

= Prerequisities =
 * MSBuild v3.5
 * Microsoft.NET 2.0 SDK (with xsd.exe tool)
 * NUnit 2.5 (for unit test execution)
 * Command line git
 * FxCop 1.36 for static code analysis
 * NDoc3 for .chm creation

= Changing build properties = 
Build process uses default properties specified in _Properties.xml_ file. All these properties may be overwritten by custom settings defined in _UserProperties.xml_ file.

You can get one if you will copy _UserProperties.xml.sample_ which is stored in SVN to your _UserProperties.xml_ file with correct values.

Properties which are not defined in UserProperties.xml will have default values defined in _Properties.xml_.

= Apply changes in updates schema =

To apply changes in the Update-1.0.xsd file and regenerate related classes perform following steps (changes are applied automatically if you build project using MSBuild):

 * setup path to the XSD.EXE utility using `<XsdTool />` property (see Changing build properties)
 * run _build.bat RebuildXsd_ batch file

= Building the project =
To build DbKeeperNet using the current sources simply run following command:

 * run _build.bat build_ command

= Preparing DbKeeperNet packages =

 * Install all prerequisities
 * Setup build properties as needed
 * Prepare a new build tag copy in SVN
 * Run _packages.bat_ batch file
 * ZIP packages will be prepared in the configured location

= Running unit tests =
 * NUnit console runner must be installed
 * Run _build.bat tests_ to run all unit tests (requires available MySQL database server with preinstalled MySQL Connector .NET)
 * Run _build.bat test_ to run database independent tests
 * Run _build.bat TestMsSql_ to run MsSQL server specific unit tests
 * Run _build.bat TestMySql_ to run MySQL server specific unit tests
 * Run _build.bat TestPgSql_ to run PostgreSQL server specific unit tests
 * Run _build.bat TestSQLite_ to run SQLite server specific unit tests
 * Run _build.bat TestOracle_ to run Oracle server specific unit tests