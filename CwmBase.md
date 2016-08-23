# Introduction #

Cwm-base holds definitions that are widely needed by other modules.

# Dependencies #

This module defines some widely-needed dependencies, such as Wicket itself,
Guice dependency injection, logging and unit testing libraries.

# Details #

This module contains:
  * Core dependencies, such as the dependency on Wicket itself.
  * An interface for logging of events (in our case, this is to facilitate research on how people use our web applications).  This allows CWM modules to contain code to notify about events that may be interesting to log.  A default implementation of the event-logging interface is supplied that simply logs  events via the standard Java logging methods, but your application code can define other methods.  See [cwm-data](CwmData) for an alternate implementation that defines an Event class and stores the Events into a database table.
  * An "AppConfiguration" interface and service class.  The default implementation of the interface reads a Properties file that holds application-wide settings.
  * Some automated testing infrastructure.
  