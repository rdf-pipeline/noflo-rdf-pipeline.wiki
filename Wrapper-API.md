# Introduction

The RDF Pipeline framework is designed to allow new wrappers to be implemented for new node types. A wrapper is provided by implementing the wrapper interface and registering the wrapper, which sets appropriate node metadata. 

# Wrapper Functions

A wrapper must implement the following functions. In the descriptions that follow, there are three kinds of names:

* **URIs**, which are used to uniquely identify pipeline nodes and maybe some other things.  _**Not implemented**_
* **Filenames**, which identify files.    _**Not implemented**_
* **Native names**, which may be URIs, filenames or some other kind of names, depending on what kind of wrapper is used. Native names are used by the wrapper to uniquely identify node states (or local caches of states). For example, a FileNode works with files, so a FileNode native name is a filename. A GraphNode works with RDF named graphs, so a GraphNode native name is a URI of an RDF named graph. Internally, a native name is always represented as a string.     _**Implemented as JavaScript object references**_

# fExists(...) -- REQUIRED

### Parameters:

* **name** -- String: Native name of a state or local cache.    _**Reference to a JS object**_
* **hostRoot** -- String: Native name root of hosting environment of name.     _**Not implemented**_

### Returns:

* Boolean: true (1) iff name exists in _hostRoot_. 

Tests whether a state or local cache exists. If it is not possible to determine reliably whether an object of this wrapper type exist, then fExists should always return true. This is the case, for example for GraphNode, because the SPARQL standard does not define a reliable way to determine whether a graph exists if it is empty, because empty graphs may be silently and automatically deleted by the SPARQL server.

# fDeserializer(...) --  _**Not implemented**_


# fSerializer(...) --   _**Not implemented**_

# fRunUpdater(...) -- REQUIRED

### Parameters:

* **vni** -- Current VNI whose updater is to be run.  The updater, inputs and state are all picked up from this VNI.

### Returns:

* Hash that maps vnids to new LMs, indicating which VNI states were potentially updated.  If the new LM for one of those vnids differs from the previous LM for the associated VNI then that indicates that its state changed.  The LM of the current VNI (the vni parameter) is always checked for changes, so there is no need to explicitly return a {vnid, vni} pair for it.  Other vnids not included in the returned object are not checked for state changes.  This means that normal wrappers can simply return {} from fRunUpdater.  Only special wrappers (like split) need to return non-empty hashes.  **TODO:** Decide how to indicate that an updater failed.

# fUriToNativeName(...) --   _**Not implemented**_  


# Node metadata

In addition to specifying the functions listed above, the following properties must be set on the node type that the wrapper implements.

##p:defaultContentType

The HTTP Content-Type to be used when serializing a node's _out_, if the p:contentType property is not set on that node. 