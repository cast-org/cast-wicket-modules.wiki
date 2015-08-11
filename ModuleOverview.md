This diagram shows the dependencies between the various modules and selected dependencies on third-party libraries.

[[images/cwm-modules.png]]

![http://cast-wicket-modules.googlecode.com/svn/wiki/images/cwm-modules.png](http://cast-wicket-modules.googlecode.com/svn/wiki/images/cwm-modules.png)

The blue boxes are CAST modules that are not included in this project.
  * ISI and its Example Application are part of the [UDL Curriculum Toolkit](http://code.google.com/p/udl-curriculum-toolkit), which makes use of all of these modules in a complete webapp.
  * The drawing tool and cwm wrapper for it are available in [the cwm-drawtool Google Code project](http://code.google.com/p/cwm-drawtool).
  * The audio applet will be uploaded once it is a little more complete and stable.

The orange boxes are the modules that are included in this project:
  * [cwm-xml](CwmXml): use transformed XML content on web pages
  * [cwm-glossary](CwmGlossary): use an XML file as a glossary
  * [cwm-dav](CwmDav): use content stored on a WebDAV server
  * [cwm-mediaplayer](CwmMediaplayer): use the JW Player for video and audio
  * [cwm-data](CwmData): common database classes and components to manage them
  * [cwm-tag](CwmTag): support for tagging, built on top of the cwm-data structures
  * [cwm-base](CwmBase): lightweight dependency with a couple of interfaces to avoid everything having to depend on cwm-data.
  * [cwm-audioapplet](CwmAudioapplet): Java/Javascript audio recorder for web pages
  * [cwm-components](CwmComponents): miscellaneous useful wicket components

The white boxes are third party dependencies (not exhaustively listed, just the most significant ones).
