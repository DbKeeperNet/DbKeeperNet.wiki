# Extending functionality

This page describes how to write extensions for DbKeeperNet.

Currently are supported 4 types of extensions:
  * logging services (helping in diagnostics).
  * database services extensions (those are providing database engine specific functions thru a database independent interface).
  * preconditions (those are identifying database upgrade steps which should be executed).
  * script provider services (providing common access to the XML script storage such as disk file, embeded resources etc.)

## Loggins services
Logging service must implement DbKeeperNet.Engine.ILoggingService interface.

## Database services
Database service must implement DbKeeperNet.Engine.IDatabaseService interface.

## Preconditions
Each precondition must implement DbKeeperNet.Engine.IPrecondition interface.

## Script providers
Each precondition must implement DbKeeperNet.Engine.IScriptProviderService interface.