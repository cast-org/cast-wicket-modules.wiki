This diagram shows the dependencies between the various modules and selected dependencies on third-party libraries.

![Block diagram of the CWM modules and their dependencies](images/cwm-modules.png)

The orange boxes are the modules that are included in this project.  From the bottom up:
  * [cwm-base](CwmBase): lightweight dependency containing basic interfaces, Guice dependency injection setup, and some unit testing infrastructure.
  * [cwm-components](CwmComponents): miscellaneous useful wicket components.
  * [cwm-xml](CwmXml): use transformed XML content on web pages.
  * [cwm-glossary](CwmGlossary): use an XML file as a glossary; link glossary words to their definitions.
  * [cwm-dav](CwmDav): use content stored on a WebDAV server
  * [cwm-figuration](CwmFiguration): connect Figuration framework to Wicket
  * [cwm-db](CwmDb): connect Hibernate to Wicket, with detachable models, open-session-in-view, etc.
  * [cwm-search](CwmSearch): connect Hibernate Search to Wicket, allowing full-text search over database objects.
  * [cwm-data](CwmData): common database classes for and components to manage them
  * [cwm-tag](CwmTag): support for tagging, built on top of the cwm-data structures

The blue box has its own Github project:
  * [cwm-drawtool](https://github.com/cast-org/cwm-drawtool): Javascript drawing tool integrated into Wicket

The white boxes are third party dependencies (not exhaustively listed, just the most significant ones).

Not shown are several deprecated modules:
  * [cwm-mediaplayer](CwmMediaplayer): use the JW Player for video and audio _(removed in wicket-7 branch)_
  * [cwm-audioapplet](CwmAudioapplet): Java/Javascript audio recorder for web pages _(removed in wicket-7 branch)_
  * [cwm-wami](CwmWami): connects the WAMI Javascript/Flash audio recorder to wicket _(removed in wicket-7 branch)_
