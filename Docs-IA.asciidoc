= Asciidoctor Docs Information Architecture

This wikipage is connected to this issue: https://github.com/asciidoctor/asciidoctor.org/issues/366[366]

. Make a list of all of the parts of the Asciidoctor toolchain.
. Make a list of the different types/stages of Asciidoctor users.

*What parts of the toolchain are missing?*

*Just a few types of users have been added. We need to flesh out the groups and add (or cut).*

== Asciidoctor Toolchain

* Core
** Syntax
** Parser
** AST

* Viewing Tools
** Docgist
** Firefox Plugin
** Chrome Plugin
** Guard with Live Reload

* Editing Tools
** Brackets
** Atom

* Converters
** HTML
** PDF
** EPUB
** DocBook
** Latex
** Reveal
** DZSlides
** XHTML
** Manpages
** fopub (archived)
** Stylesheets
*** Custom styles per converter

* Diagrams and Equations
** PlantUML
** Ditaa
** Shaape
** BlockDiag, SeqDiag, ActDiag, NwDiag
** GraphViz DOT
** Salt

* Asciidoclet

* Plugins
** Gradle
** Maven
** Gulp
** Grunt
** Leiningen
** Ant
** sbt
** Intellij
** Eclipse (in progress)

* Implementations
** Ruby (Core)
** Java
** JavaScript
** GroovyDSL

* Web Publishing
** Confluence
** Jekyll
** Editions

* Docker Container
** Asciidoctor
** AsciidoctorJ

* Extensions Lab

* Distributions
** RubyGems
** Debian
** Fedora

* Organization infrastructure
** Doctest Suite
** html-pipeline (infrastructure for GitHub)
** RPM package spec
** webjars
** Yard
** Rdoc
** Javadoc

== Asciidoctor Users

.Group 1 (Also applies to new users)
. Common Syntax
. No Install
. Local or Browser Editing
. Browser Viewing
.. HTML Converter

.Group 2 (also applies to new users)
. Common Syntax
. Install
.. Windows
.. Mac OS
.. Linux
... Package
. Local or Browser Editing
. Local or Browser Viewing
. Converter

.Group 3
. Web publishing
.. Group 1 or 2 Install and Usage
. Push to web publishing platform
... Confluence
... Jekyll
... etc...

.Group 4
. Build Docs with <build-tool-name>

.Group 5
. Convert to <name-of-alternative-converter>

.Group 6
. Customize stylesheet for <name-of-alternative-converter>

.Group 7
. Use the AST

.Group 8
. Write a book with Asciidoctor (advanced syntax)

.Group 9
. Add diagrams and equations to content (advanced syntax)

.Group 10
. Developers writing with Asciidoctor (advanced syntax (source code highlight, UI macros))

.Group 11
. Integrate Asciidoctor into your <continuous-integration/delivery-pipeline>