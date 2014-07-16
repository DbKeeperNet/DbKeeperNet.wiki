An example of _App.config_/_Web.Config_ configuration section
```xml

<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <configSections>
    <section name="dbkeeper.net" type="DbKeeperNet.Engine.DbKeeperNetConfigurationSection,DbKeeperNet.Engine"/>
  </configSections>
  <!-- loggingService: fx|fxts|dummy -->
  <dbkeeper.net loggingService="fx">
    <databaseServiceMappings>
      <add connectString="mssql" databaseService="MsSql" />
    </databaseServiceMappings>
    <updateScripts>
      <add provider="asm" location="DbKeeperNet.ComplexDemo.DatabaseSetupPart2.xml,DbKeeperNet.ComplexDemo" />
      <add provider="disk" location="disk_update.xml" />
    </updateScripts>
    <!-- 
      by default all extensions in DbKeeperNet.Engine.dll assembly are loaded
      until <clear /> is defined
    -->
    <extensions>
      <add assembly="MyAssemblyExtension.dll" />
    </extensions>
  </dbkeeper.net>
  <connectionStrings>
    <add name="mssql" connectionString="Data Source=.\SQLEXPRESS;Initial Catalog=dbkeepernet;User ID=dbkeepernet;Password=dbkeepernet" providerName="System.Data.SqlClient"/>
  </connectionStrings>
  <system.diagnostics>
    <!-- uncoment this for .NET TraceSource class (loggingService="fxts") -->
    <!--
    <sources>
      <source name="DbKeeperNet" switchName="DbKeeperNet">
        <listeners>
          <add name="file" />
        </listeners>
      </source>
    </sources>
    <switches>
      <add name="DbKeeperNet" value="Verbose"/>
    </switches>
    <sharedListeners>
      <add name="file" initializeData="dbkeepernetts.log" type="System.Diagnostics.TextWriterTraceListener" />
    </sharedListeners>
    -->
    <trace autoflush="true">
      <!-- uncoment this for .NET Trace class (loggingService="fx") -->
      <!--
      <listeners>
        <add name="file" initializeData="dbkeepernet.log" type="System.Diagnostics.TextWriterTraceListener" />
      </listeners>
      -->
    </trace>
  </system.diagnostics>
</configuration>

```
