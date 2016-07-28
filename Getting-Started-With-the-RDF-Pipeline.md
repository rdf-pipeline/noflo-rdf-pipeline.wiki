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
(usually) transformed in some way and then flow into the output ports of those nodes. The output of one node can be "piped" into the input of another "downstream" over graph edges. The data is then thought to "flow" through the
nodes of the graph in an "opportunistic" way as input becomes available. When output is ready to be consumed, it is. The individual nodes are not responsible for coordination in the graph.
That makes components easier to design, implement and test. They are not responsible for conveying data between nodes. That's the "flow engine's" job. [TODO: truthiness check needed].
A longer and better description is [here](http://noflojs.org/documentation/) which includes more terminology and more distinctions.
This is enough to start: noflo graphs are composed of components that are "hooked up". Hook them up right and you can compute useful stuff.


## Run A Graph

Noflojs has a nifty programming tool to create graphs. Initially, we're going to avoid it and do a few graphs "by hand".

We'll start with a simple "Hello, World" graph using `noflojs`'s flow-based language (a domain specific language for specifying graphs). We will do the same thing in JSON also.


First, let's create the graph.

```bash
cat graph/lpi0.fbp << EOF
# graph/lpi0.fbp
'Hello, LPI!' -> IN Display(Output)
EOF
```

Second, convince yourself it's really there. Later we'll learn about error reporting:
```bash
cat graphs/lpi0.fbp 
# graph/lip0.fbp
'Hello, LPI!' -> IN Display(Output)
```

This graph will print a (constant) string to standard output. Let's run it.

A short caviat. I have installed node using the node version manager [nvm](https://www.npmjs.com/package/nvm). Nvm lets me run multiple versions of node on a single machine so that I can switch between them.
Currently the RDF Pipeline runs over node 4.2.2, the "long term support" version. As do these examples.


Third, let's make sure we can run the noflo server with a nodejs that we expect:

```bash
$ type -p node  # dude, where's my node?
/home/mcarifio/.nvm/versions/node/v4.2.2/bin/node

$ node --version # yup, that's the version
v4.2.2

$ type -p noflo-server # dude, where's my noflo-server?
/home/mcarifio/.nvm/versions/node/v4.2.2/bin/noflo-server
```


Fourth let's run the graph `lpi0.fbp`. Noflo is a service running on the default port 8080 (the port can be set with a switch).
It will announce various things its doing as it spins up. It will load your graph. It will then start it.


```bash
$ noflo-server --graph graphs/lpi0.fbp
Reading graph from /home/mcarifio/src/rdf-pipeline/noflo-server/graphs/lpi0.fbp
NoFlo runtime 0.5 listening at ws://localhost:8080
NoFlo UI is available at http://localhost:8080/
Using /home/mcarifio/src/rdf-pipeline/noflo-server for noflo-ui
Default permissions are protocol:component, protocol:runtime, protocol:graph, protocol:network, component:getsource, component:setsource
Hello, LPI!
```

Yes, we see `Hello, LPI` on standard output of the noflo server process.

What just happened? The noflo server:

1. Spun up.
2. Read the .fbp graph directed in the command line (`Reading graph ...`)
3. Loaded a runtime (`NoFlo runtime ...`) (TODO, components?)
4. Loaded a UI at `localhost:8080`, the default service (`NoFlo UI ...`)
5. Did some other stuff I don't yet understand (TODO: understand it)
6. Ran the `main` graph. One of the nodes in that graph wrote to standard output (`Display(Output)`).

Graphs can also be specified using JSON. A json graph is more verbose than the flow-based programming (`.fbp`), but it's what the noflo-ui builder will produce.
In general, when you are programming graphs, I anticipate you'll use the UI builder directly rather than fiddling with graphs directly. Right now, we're just saying hello to the world.

Let's do `Hello, LPI in JSON`:




## Go With Your Own Flow

