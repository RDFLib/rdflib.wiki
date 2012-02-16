RDFLib is a [Python](http://python.org/) library for working with [RDF](http://www.w3.org/RDF), a simple yet powerful language for representing information.

The library contains parsers and serializers for [RDF/XML](http://www.w3.org/TR/rdf-syntax-grammar/), [N3](http://www.w3.org/DesignIssues/Notation3), [NTriples](http://www.w3.org/TR/rdf-testcases/#ntriples), [Turtle](http://www.dajobe.org/2004/01/turtle/), [TriX](http://swdev.nokia.com/trix/trix.html) and [RDFa](http://www.w3.org/2006/07/SWD/RDFa/syntax/). The
library presents a Graph interface which can be backed by any one of a
number of store implementations including: memory, MySQL, SQLite, Sleepycat and ZODB.

News
----
* 2012/01/19 - RDFLib 3.2.0 released! Main changes is full Python3 support as well as updated tests and documentation! (See [full changelog](http://rdflib.googlecode.com/hg-history/3.2.0/CHANGELOG)) 
* 2011/03/30 - We moved from SVN to Mercurial. Tags and the trunk was converted with full history, **BUT BRANCHES NOT**. If you need anything that was not converted, the SVN repository is still there at the same location, but please do not commit any new stuff there! 
* 2011/03/21 - RDFLib 3.1 released! ([Changelog](http://rdflib.googlecode.com/svn/tags/3.1.0/CHANGELOG))

RDFLib wiki
-----------
* [Home](/RDFLib/rdflib/wiki) Home page
* [FAQ](/RDFLib/rdflib/wiki/FAQ) Frequently Asked Questions about using RDFLib

RDFLib 3.X quick introductions
------------------------------
* [IntroParsing1](/RDFLib/rdflib/wiki/Introduction-to-parsing-RDF-with-RDFLib) Introduction to parsing RDF into RDFLib Graphs
* [IntroParsing2](/RDFLib/rdflib/wiki/IntroParsing) Introduction to parsing RDF into RDFLib graphs
* [IntroSparql](/RDFLib/rdflib/wiki/IntroSparql) Introduction to using SPARQL to query an RDFLib graph
* [IntroStore](/RDFLib/rdflib/wiki/IntroStore) Simple example of using Sleepycat as a triple store with RDFLib
* [UpgradingToVersion3](/RDFLib/rdflib/wiki/UpgradingToVersion3) Changes to RDFLib made from v2.4.X to v3.0


RDFLib 2.4.X quick introductions 
--------------------------------
* [IntroStore24](/RDFLib/rdflib/wiki/IntroStore24) Introduction to parsing RDF into RDFLib graphs
* [IntroMySQLStore](/RDFLib/rdflib/wiki/IntroMySQLStore) Simple example of using MySQL as a triple store with RDFLib
* [SQL_Backend](/RDFLib/rdflib/wiki/SQL_Backend) Overview of using MySQL or PostgreSQL as a triple store.
* [SetupOnWindows](/RDFLib/rdflib/wiki/SetupOnWindows) Instructions for setting up RDFLib/Python 2.4 on Windows

More specialised topics
-----------------------
* [ExampleFoafSmushing](/RDFLib/rdflib/wiki/ExampleFoafSmushing) filter a graph by normalizing all foaf persons into URIs based on their mbox_sha1sum
* [TransitiveTraversal](/RDFLib/rdflib/wiki/TransitiveTraversal) How to use the `transitive_objects` and `transitive_subjects` graph methods

End Users
---------
General documentation and API docs are on [ReadTheDocs](http://readthedocs.org/docs/rdflib/)
They are up-to-date wrt. to the latest state of the source repositories.

Read about [Learning](/RDFLib/rdflib/wiki/Learning) RDFLib here in this wiki.

See also the [http://rdflib.net/ rdflib homepage] for more information on installing and learning rdflib.

Related Projects
-----------------
Many [RelatedProjects](/RDFLib/rdflib/wiki/RelatedProjects) exist that provide inference engines or additional store support for RDFLib.

RDFLib Development
------------------
See the [Roadmap](/RDFLib/rdflib/wiki/Roadmap) for RDFLib development and the [DeveloperGuide], a guide for RDFLib developers to follow.

Discuss
-------

There is a #redfoot irc channel on irc.freenode.net for anyone who wants to chat about RDFLib or redfoot. See [freenode](http://freenode.net/) for more information.

There is also a Google group that is used as a [mailing list](http://groups.google.com/group/rdflib-dev)

