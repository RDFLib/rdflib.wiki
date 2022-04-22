## Attendees
* Nicholas Car
* Edmond Chuk
* Iwan Aucamp
* Natanael Arndt
* Graham Higgins 

## Agenda
1. General Discussion and general questions
2. JSON LD
3. Various Classes to represent datset structures ConjunctiveGraph -> Dataset
4. Tests
5. RDF*, SPARQL*
6. Quality of the Code
7. Timelines for 7.0 release


## Minutes


## Questions raised
- How to deal with a lot of pull requests, how to deal with large pull-requests
- Stabilize the interface.
- What needs to be done for 7.0
- Type hinting
- Serializer Interface
- Blank nodes Skolemization with RDFLibGenid vs. URIRef
- SPARQLResults Class vs. Graphs

## JSON-LD 1.1
- get Test passing integration of pyld
- We should probably favor pyld over the current JSON-LD implementation
- Gregg Kellogg (@gkellogg) offered help
- Performance, Compliance

## Various Classes to represent Graph structures
- ConjunctiveGraph, Dataset and the role of Named Graphs
- ConjunctiveGraph subclass of Graph
- Dataset used to be subclass of Dataset -> now Dataset is subclass of Graph and overwrites a lot of the methods
- The idea is to deprecate ConjunctiveGraph

## Test
- Test coverage
- Remove untouched code
- 

## RDF*, SPARQL*
- Parse Turtle* and convert it to Turtle and pass this to rdflib
- https://github.com/RDFLib/rdflib-rdfstar
- Plan to move RDF* into rdflib
- Suggestion to add a module `experimental`


- From ByteIO to StringIO