# Quick Introduction

The RDF pipeline is part of a larger research effort to extract all DoD health record data and metadata with full fidelity,
using open standards, for any future use.
The RDF pipeline (this github project and it's sibling projects) is part of that larger effort.  It assists software clients in transforming
sourced data into other formats (e.g. json, xml, jsonld or FHIR) in a pluggable, loosely coupled way. Any programming
language or system can be used as long as it reads from standard input, writes to standard output and reports on standard error.
We offer examples using several programming models (e.g. Java, or ECMA 5.1 over node) for demonstration purposes.

We assume you have installed [noflojs](http://noflojs.org/) and the [RDF pipeline](./Installation) code (the pipeline is layered over noflojs, in turn layered over node).
See the [Installation](./Installation) wiki page to learn how.

# Reader Motivation

We assume you want to learn about the rdf-pipeline to eventually write applications that make use of the framework. There's a lot to this, but we start with small steps.
We hope to round out this page with others over time that get you closer to writing your own applications based on the flow-based programming style. Our approach is a sequence of
"walk-through" starting with the simplest and progressing to something of interest and usefulness without becoming overwhelming. [TODO: still too shallow]


# Prerequisites

We assume that you are familiar with:

1. [javascript](https://es5.github.io/), [json](http://www.json.org/), [jsonld](http://json-ld.org/) and (eventually) [json-schema](http://json-schema.org/documentation.html) to review the pipeline components and some of the data translation examples.
2. [node](https://nodejs.org/) and [npm](https://www.npmjs.com/) to install noflojs and any additional modules of interest for your own application development. You don't need to be a node guru, however, to get started.
3. [gruntjs](http://gruntjs.com/), a javascript task runner. You can live without knowing much grunt, but as you progress with the RDF pipeline, you might want to
   add your own tasks. (Currently the installation doesn't specifically use grunt, but that's a temporary measure and will eventually change.)
3. [The Resource Description Framework (RDF)](https://www.w3.org/RDF/), at least [the highlights](http://dbooth.org/2015/key/key-slides.pdf). RDF is both a specific specification and also a term for a family of technologies, including for example, jsonld which can be considered "RDF over json."
   
4. [flow based programming (paywall)](https://www.amazon.com/dp/B004PLO66O) and its [support in noflo](http://www.jpaulmorrison.com/fbp/noflo.html).
   (This is more advanced and can await later review.)
5. [Noflojs](http://noflojs.org/documentation/) itself, specifically [components](http://noflojs.org/documentation/components/) and [graphs](http://noflojs.org/documentation/json/). Graphs are what you will run/execute/evaluate.
6. [VirtualBox](http://www.virtualbox.org/) Optionally, if you want to install noflo on a virtual machine, we will (very tersely!) summarize how spin up a virtual machine that you can ssh into.


This is a lot to know. But you don't have to know a lot to get started. We try to summarize the important points of our supporting technologies when we use them, so you don't have to guess the "touchpoints."
With all this orientation in mind, buckle in and let's get into the flow.
    
# Flow-based Programming in a Paragraph
    
A "flow based program" is based on nodes, instanciated from components, which are linked together into a directed acyclic graph [TODO: needs truthiness check]. The graph is "started" or run. Data flows into the input ports of some of the nodes,
are (usually) transformed in some way, and then flow into the output ports of those nodes. The output of one node can be "piped" into the input of another "downstream" over graph edges.
The edges convey the data whenever its available. The data is then thought to "flow" through the
nodes of the graph in an "opportunistic" way as input becomes available. When output is ready to be consumed, it is. The individual nodes are not responsible for coordination in the graph.
That makes components easier to design, implement and test. They are not responsible for conveying data between nodes. That's the "flow engine's" job. [TODO: needs truthiness check].
A longer and better description is [here](http://noflojs.org/documentation/) which includes more terminology and distinctions.
This summary is enough to start: noflo graphs are composed of components that are "hooked up". Hook 'em up right and you can compute useful stuff.


# Smoketest

In this section, we'll start the noflo service to make sure our installation works.

The simplest graph to run has no nodes and no edges, and therefore doesn't do anything. We use it to test that the noflo server and user interface will spin up.
Once you're sure it does, your own graphs will be easier to debug.

A few brief caviats:

1. I personally have installed node using the node version manager [nvm](https://www.npmjs.com/package/nvm). Nvm lets me run multiple versions of node on a single machine so that I can switch between them.
Currently the RDF Pipeline runs over node 4.2.2, the "long term support" version, as do these examples. Because I use nvm, the paths reported below might be different from yours, especially if you've installed node
using a package manager like `apt`, `snap`, `yum` or `dnf`.
2. The next set of commands make sure you are running the version of node and the noflo server you expect. You may have to issue slightly different commands for your shell. Mine are bash specific.
3. You may want to race ahead immediately. I suggest you don't. Noflo is powerful, but has several moving parts. Be methodical.
4. Noflo generally doesn't log to standard error, leaving that to individual components. It's easy, therefore, for something to be misconfigured and fail silently. Our "small steps, bottom up" approach mitigates some of that potential confusion,
especially if you are used to other servers that do the logging.

First, let's make sure we can run the noflo server with a nodejs that we expect:

```bash
$ type -p node  # dude, where's my node? -p reports the path
/home/mcarifio/.nvm/versions/node/v4.2.2/bin/node

$ node --version # yup, that's the version
v4.2.2

$ type -p noflo-server # dude, where's my noflo-server?
/home/mcarifio/.nvm/versions/node/v4.2.2/bin/noflo-server
```

If your shell found the executables you expected and you got versions you expected, let's run an empty graph. Next, run noflo with no input:

```bash
$ noflo-server --graph graphs/none.json  # graph file 'graph/none.json' doesn't exist
NoFlo runtime 0.5 listening at ws://localhost:8080
NoFlo UI is available at http://localhost:8080/
Using /home/mcarifio/src/rdf-pipeline/noflo-server for noflo-ui
Default permissions are protocol:component, protocol:runtime, protocol:graph, protocol:network, component:getsource, component:setsource
```

Third, point your webbrowser at `http://localhost:8080/`. You should see no nodes, no edges and the execution will be finished. It will resemble something like this:

![noflo ui without a graph](images/empty-ui.png)

Fourth, click on the `default/main` graph (upper left). If you see a long list of components, some prefixed with `RDF-COMPONENTS`, then your installation can find important components and you
can probably create and run graphs. Exit the service above with say `control-C`.

So far: noflo runs. Let's run a graph next.



# Hello LPI!

In this section, we'll run a one node, no edge graph that prints a string literal to standard output. The goal is to understand how to run a simple graph.

## Run A Graph

Noflojs has a nifty programming tool to create graphs, which you ran above. There was just no graph to edit. Initially, we're going to avoid the graphic user interface and do this graph "by hand". Unless you're a Vulcan, you won't generally hand-edit graphs, but you should know
what they look like and where they're generally kept.

We'll start with a simple "Hello, LPI!" using `noflojs`'s flow-based language (a domain specific language for specifying graphs). We will do the same thing in JSON also, but create the graph directly using the programming tool.
This example is largely stolen from the noflo documentation, but it serves as a useful way to test your noflo installation with a graph. The so called `.fbp` format is a more concise and easier to visualize in my opinion, but noflo-ui
traffics in .json, so its good to see both.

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

This graph will print a (constant) string to standard output.


Fourth let's run the graph `lpi0.fbp`. As you saw above, noflo is a service running on the default port 8080 (the port can be set with a switch).
It will announce various things its doing as it spins up. It will load your graph. It will then start it. We saw this above, but now we'll pay a little more attention.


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
In general, when you are programming graphs, I anticipate you'll use the UI builder directly rather than editing files directly. Right now, we're just saying hello.

Here's what the graph looks like in the user interface:

![hello, lpi](images/hello-lpi.png)

So far: we can run simple graphs.






# Hello JSON via the User Interface

In this section, we'll create a simple graph using the noflo user interface using the nifty user interface alluded to above. It's similar to what we created by hand in the previous section.

## Run Redux

First, let's create a graph using the user interface. As before it will be a one node graph with no edges. First, we'll create an "empty" JSON graph `graph/hello.json`.
This will be the graph we build up.

```bash
echo '{}' > graphs/hello.json  # workaround?
noflo-server --graph graphs/hello.json
NoFlo runtime 0.5 listening at ws://localhost:8080
NoFlo UI is available at http://localhost:8080/
Using /home/mcarifio/src/rdf-pipeline/noflo-server for noflo-ui
Default permissions are protocol:component, protocol:runtime, protocol:graph, protocol:network, component:getsource, component:setsource
```


Second, opening up `http://localhost:8080/` we select the `CORE/Output` component to create a node in the graph. It's `in` port is specified to be the string literal "Hello, JSON". It looks like this:

![noflo ui without a graph](images/hello-json.png)


Third, having set up the graph, we run it. At the command line we see:


```bash
noflo-server --graph graphs/hello.json
NoFlo runtime 0.5 listening at ws://localhost:8080
NoFlo UI is available at http://localhost:8080/
Using /home/mcarifio/src/rdf-pipeline/noflo-server for noflo-ui
Default permissions are protocol:component, protocol:runtime, protocol:graph, protocol:network, component:getsource, component:setsource
Hello, JSON!
```

Note that we selected a component that writes to standard output. In a later exercise, we'll write to the user interface directly.

Finally we exit with `control-C` and find that noflo has saved a graph for us:

```bash
cat graphs/hello.json
{
  "properties": {},
  "inports": {},
  "outports": {},
  "groups": [],
  "processes": {
    "core/Output_p4k5c": {
      "component": "core/Output",
      "metadata": {
        "label": "Output",
        "x": 334,
        "y": 100
      }
    }
  },
  "connections": [
    {
      "data": "Hello, JSON!",
      "tgt": {
        "process": "core/Output_p4k5c",
        "port": "in"
      }
    }
  ]
}
```

The JSON rendition is somewhat more verbose than the `.fbp` one-liner above, but it describes the same thing. You can also fashion these graphs by hand, but you'll need to read it's associated JSON schema to fashion them. This can be time consuming.

So far: we've done two "hello" graphs. We did one graph manually as a `.fbp` file using noflo's domain specific syntax. Then we we did it again, using the noflo user interface and generating a `.json` file. In each case we had a very simple graph (one node, no edges).
We were able to write to standard output.

# A Pipeline  

## Read, Transform, Write

In this section, we'll create a graph with several nodes and edges that transforms data. This is more like a pipeline. It's prototypical of the kinds of applications you'll write.

The example will read from a file in `.jsonld` format, extract a section of the file, write it to intermediate locations and then summarize the computation. Each node in the pipeline is a javascript component. Some of the components are "core" in that
they come with noflo. Other's come with the Legacy Pipeline Interface. They are "hooked together" into a flow based program.

## Wire It Up

We'll do each node and edge in turn:

1. Add the _rdf-components/Read-Content_ component by clicking on the "Default Main" link in the upper left hand corner of the page and typing the first few letters _Read-_.  Click on the full component name to select it and drag it to wherever you like on the page.
[[images/Add-Read-Content-Component.png]]

2. Configure the _Read Content_ to read file [test/data/cmumps-patient7.jsonld](https://github.com/rdf-pipeline/translators/blob/master/data/fake_cmumps/patient-7/cmumps-patient7.jsonld)  by double clicking on the component.
A configuration view will appear in the upper left hand corner.  Click into the File field and type in this file path: `data/test/cmumps-patient7.jsonld` (TODO: get these relative pathnames right. When the noflo server runs, what's the present working directory?)
[[images/Set-Read-Content-File.png]]

3. Add the _rdf-components/Parse-Json_ component by clicking on the "Default Main" link in the upper left hand corner of the page and typing the first few letters _Parse-_.  Click on the full component name to select it and drag it to wherever you like on the page.
[[images/Add-Parse-Json-Component.png]]

4. Link the _Read-Content_ and _Parse-Json_ component by clicking on the output port of _Read-Content_ and dragging the mouse to the input port of _Parse-Json_
[[images/Link-Read-Content-Parse-Json.png]]

5. Add the _rdf-components/Cmumps2fhir-Demographics_ component by clicking on the "Default Main" link in the upper left hand corner of the page and typing the first few letters _Cmumps2Fhir-_.  Click on the full component name to select it and drag it to wherever you like on the page.
[[images/Add-Cmumps2Fhir-Demographics.png]]

6. Configure the Cmumps2fhir-Demographics component with an output file for the CMUMPS data (/tmp/cmumps.txt and the FHIR data translation (/tmp/fhir.txt so you can examine them later after the graph runs.
[[images/Configure-Cmumps2fhir-Demographics.png]]

7. Draw a link between the _Parse-Json_ component output port, and the data input port on the _Cmumps2fhir-Demographics_ component by clicking on the output port and dragging the mouse over the data port.

8. Add the _rdf-components/VNI-Data-Output_ component by clicking on the "Default Main" link in the upper left hand corner of the page and typing the first few letters _VNI-_.  Click on the full component name to select it and drag it to wherever you like on the page.
[[images/Add-Vni-Data-Output-Component.png]]

9. Draw a link between the _Cmumps2fhir-Demographics_ component output port, and the data input port on the _VNI-Data-Output_ component by clicking on the output port and dragging the mouse over the input port of the _Vni-Data-Ouput_ component.
[[images/Cmumps2Fhir-graph.png]]

10. Execute the graph by clicking on the green arrow at the upper right corner of the page.   When it says "Finished", look at the window where you ran the noflo-server.  It should look something like this: 
[[images/Expected-Demographic-Output.png]]

11. Take a look at the /tmp/fhir.txt and /tmp/cmumps.txt files you configured and verify the content looks appropriate.  A recent line count looked like this: 
wc /tmp/fhir.txt /tmp/cmumps.txt 
      48     190    1675 /tmp/fhir.txt
      60     283    2945 /tmp/cmumps.txt
     108     473    4620 total

12. Terminate the noflo-server by entering a control-C.

So far: we've done a "load and extract" program. It's convenient that the input data is in jsonld format, nonetheless we still need a component that understnd the semantics of the input and can extract the demographics. In general, as an application developer, you know your data's layout and format.
LPI simplifies the plumbing and lets you reuse commonly occurring patterns.

# Conclusion

You've completed the walkthrough. You got the simplest graph to run (no nodes, no edges), a few "hello" graphs to run and finally something simple but representative, a graph that extracts some data.
