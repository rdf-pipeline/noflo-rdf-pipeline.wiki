# Quick Introduction

The RDF pipeline is part of a larger research effort to extract all DoD health record data and metadata with full fidelity,
leveraging open standards, for any future use.
The RDF pipeline (here, sibling github projects) is part of that larger effort.  It assists software clients in transforming
the sourced data into other formats (e.g. json, xml, jsonld or FHIR) in a pluggable, loosely coupled way. Any programming
language or system can be used as long as it reads from standard input, writes to standard output and reports errors on standard error. [@dbooth: truthiness?]
We offer examples using several programming models (e.g. Java, or ECMA 5.1 over node) for demonstration purposes.

We assume you have installed [noflojs](http://noflojs.org/) and the [RDF pipeline](./Installation) code (the pipeline is layered over noflojs, in turn layered over node).
See the [Installation](./Installation) wiki page to learn how. You can test that your installation is working [how?].


# Prerequisites

We also assume that you know the gist of:

1. [javascript](https://es5.github.io/), [json](http://www.json.org/) and [jsonld](http://json-ld.org/) to review the pipeline components and one of the translation examples
2. [node](https://nodejs.org/) and [npm](https://www.npmjs.com/) to install noflojs and any additional modules of interest
3. [gruntjs](http://gruntjs.com/), a javascript task runner. You can live without knowing much grunt, but as you progress with the RDF pipeline, you might want to
   add your own tasks.
3. [The Resource Description Framework (RDF)](https://www.w3.org/RDF/), at least [the highlights](http://dbooth.org/2015/key/key-slides.pdf).
4. [flow based programming (paywall)](https://www.amazon.com/dp/B004PLO66O) and its [support in noflo](http://www.jpaulmorrison.com/fbp/noflo.html).
   (This is more advanced and can await later review.)
5. [Noflojs](http://noflojs.org/documentation/) itself, specifically [components](http://noflojs.org/documentation/components/) and [graphs](http://noflojs.org/documentation/json/). Graphs are what you will "run".
    

This is a lot to know. But you don't have to know a lot to get started. With all this orientation in mind, buckle in and let's get into the flow.



# Hello, Noflo-Server

A "flow based program" is based on nodes, instanciated from components, which are linked together into a graph. The graph is "started" or run. Data flows into the input ports of some of the nodes,
(usually) transformed in some way and then flow into the output ports of those nodes. The output of one node can be "piped" into the input of another "downstream". The data is then thought to "flow" through the
nodes of the graph in an "opportunistic" way as input becomes available. When output is ready to be consumed, it is. The individual nodes are not responsible for coordination in the graph.
That makes components easier to design, implement and test. They are not responsible for conveying data between nodes. That's the "flow engine's" job. [TODO: truthiness check needed].
A longer and better description is [here](http://noflojs.org/documentation/) which includes more terminology and more distinctions.
This is enough to start: noflo graphs are composed of components that are "hooked up". Hook them up right and you can compute useful stuff.


## Run an existing "flow"

## Go With Your Own Flow

