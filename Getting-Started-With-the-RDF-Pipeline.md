The RDF pipeline is part of a larger research effort to extract all DoD health record data and metadata with full fidelity, leveraging open standards, for any future use.
The RDF pipeline (here, sibling github projects) is part of that larger effort.  It assists software clients in transforming the sourced data into other formats (e.g. json, xml, jsonld or FHIR) in a plugable, loosely coupled way. Any programming
language or system can be used as long as it reads from standard input, writes to standard output and reports errors on standard error @dbooth: pl confirm. We offer examples using several programming models (e.g. Java, or ECMA 5.1 over node) for demonstration purposes.

We assume you have installed the [noflojs](http://noflojs.org/) and the [RDF pipeline](./Installation) code.
See the [Installation](./Installation) wiki page if you haven't. You can test that your installation is working [how?].

We also assume that you know the gist of:

1. javascript (generally)
2. node and npm to install noflojs and any additional modules of interest
3. [The Resource Description Framework (RDF)](https://www.w3.org/RDF/), at least [the highlights](http://dbooth.org/2015/key/key-slides.pdf).
4. [flow based programming](https://en.wikipedia.org/wiki/Flow-based_programming)

This is a lot to know, but you don't have to know it all to get started. Some of it is deeper background.

With all this orientation in mind, 


This "Getting Started" page shows you how to:

1. Run an existing pipeline
