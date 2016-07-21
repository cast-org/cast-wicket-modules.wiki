# Introduction #

This module defines an application structure and a database schema that we have found useful for many projects in the area of educational and research web applications.  Defines Application setup and initialization, administration pages, data classes, behaviours, criteria builders, custom Wicket components, data initializers,  data validators and data service classes.

# Dependencies #
  * [cwm-base](CwmBase)
  * [cwm-drawtool](http://code.google.com/p/cwm-drawtool)
  * [cwm-components](CwmComponents)
  * [cwm-db](CwmDB)
  * Logback
  * Databinder
  * Hibernate
  * PostgreSQL
  * Lombok
  * Apache Sanselan
  * EHCache
  * Wicketstuff TinyMCE
  
# Details #

The cwm package includes the Application class used to setup the application.  It initializes a set of pages as well as the persisted objects for cwm applications.  Session and Id management are also found in this package.

The admin package includes many useful pages for setting up and administering the cwm application.  Pages are available to create and list users as well as examine the event logs of user activities.

The data package includes all of the baseline persisted objects including:
  * User - which can have a Role such as student, teacher, researcher, admin
  * Site and class Period to organize groups of Users
  * LoginSession & Event to track usage of the application
  * Prompt and UserContent to allow for user input stored in the database
  * BinaryFileData for uploaded files, audio recordings, etc.

The init package provides a framework for running database initialization steps at app startup.  Included initialization classes include creating an administrator user account; loading a list of default users from a data file; and closing any expired login sessions.

The builders package provides a set of easily-configured query builders for many of the data classes.

The validator package provides data validations used for data integrity, such as enforcing uniqueness, checking types or correctness.  

The service package includes Guice-injected interfaces and default implementations of service classes with useful operations on the data classes. 

The models package provides a variety of models based on the data types.

The component package provides a variety of custom Wicket Components.  This includes panels to show and edit user responses of all types including plain text, formatted text, audio, SVG drawing, or uploaded files.  

The behavior package includes behaviors such as auto saving or event logging.  

The resource package includes classes for locating file or image resources.
