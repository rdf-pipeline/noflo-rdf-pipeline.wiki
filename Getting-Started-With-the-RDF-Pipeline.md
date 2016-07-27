# Quick Introduction

The RDF pipeline is part of a larger research effort to extract all DoD health record data and metadata with full fidelity,
leveraging open standards, for any future use.
The RDF pipeline (here, sibling github projects) is part of that larger effort.  It assists software clients in transforming
the sourced data into other formats (e.g. json, xml, jsonld or FHIR) in a plugable, loosely coupled way. Any programming
language or system can be used as long as it reads from standard input, writes to standard output and reports errors on standard error. [@dbooth: pl check truthiness.]
We offer examples using several programming models (e.g. Java, or ECMA 5.1 over node) for demonstration purposes.

We assume you have installed [noflojs](http://noflojs.org/) and the [RDF pipeline](./Installation) code (the pipeline is layered over noflojs, in turn layered over node).
See the [Installation](./Installation) wiki page to learn how. You can test that your installation is working [how?].


# Prerequisites

We also assume that you know the gist of:

1. javascript, to review the pipeline components and  one of the translation examples)
2. node and npm to install noflojs and any additional modules of interest
3. [gruntjs](http://gruntjs.com/), a javascript task runner. You can live without knowing much grunt, but as you progress with the RDF pipeline, you might want to
   add your own tasks.
3. [The Resource Description Framework (RDF)](https://www.w3.org/RDF/), at least [the highlights](http://dbooth.org/2015/key/key-slides.pdf).
4. [flow based programming (paywall)](https://www.amazon.com/dp/B004PLO66O) and its [support in noflo](http://www.jpaulmorrison.com/fbp/noflo.html).
   (This is more advanced and can await later review.)

This is a lot to know. But you don't have to know a lot to get started. With all this orientation in mind, buckle in and start the engine. 





This "Getting Started" page shows you how to:

1. Run an existing pipeline
