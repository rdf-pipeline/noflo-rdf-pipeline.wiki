# Introduction

The RDF Pipeline framework is designed to allow new wrappers to be implemented for new node types. A wrapper is provided by implementing the wrapper interface and registering the wrapper, which sets appropriate node metadata. 

# Wrapper Functions

A wrapper must implement the following functions. In the descriptions that follow, there are three kinds of names:

* **URIs**, which are used to uniquely identify pipeline nodes and maybe some other things.  _**Not implemented**_
* **Filenames**, which identify files.    _**Not implemented**_
* **Native names**, which may be URIs, filenames or some other kind of names, depending on what kind of wrapper is used. Native names are used by the wrapper to uniquely identify node states (or local caches of states). For example, a FileNode works with files, so a FileNode native name is a filename. A GraphNode works with RDF named graphs, so a GraphNode native name is a URI of an RDF named graph. Internally, a native name is always represented as a string.     _**Implemented as JavaScript object references**_

# fExists(...) -- REQUIRED

### Parameters:

* **data** -- Reference to a JS object representing a state -- i.e., the state.data property of a VNI State object.

### Returns:

* Boolean: true (1) iff _data_ exists. 

Tests whether a state or local cache exists. If it is not possible to determine reliably whether an object of this wrapper type exists, then fExists should always return true. This is the case, for example for GraphNode, because the SPARQL standard does not define a reliable way to determine whether a graph exists if it is empty, because empty graphs may be silently and automatically deleted by the SPARQL server.

# fDeserializer(...) --  _**Not implemented**_

# fSerializer(...) --   _**Not implemented**_

# fRunUpdater(...) -- REQUIRED

### Parameters:

* **vni** -- Current VNI whose updater is to be run.  The updater, inputs and state are all picked up from this VNI.

### Returns:

* A normal wrapper should just return the empty hash: {}.  However, special wrappers (notably split) that need to explicitly manipulate VNIs may return a hash that maps vnids to new LMs, indicating which VNI states were potentially updated.  If the new LM for one of those vnids differs from the previous LM for the associated VNI then that indicates that its state changed.  The LM of the current VNI (the vni parameter) is always checked for changes anyway, which is why the fRunUpdater of a normal wrapper does not need to explicitly return a {[vni.vnid]: vni} pair.  Other vnids not included in the returned object are not checked for state changes.   

**TODO:** Decide how to indicate that an updater failed.  Maybe just let the fRunUpdater throw an error.

Runs the node's updater, to potentially update that node's state.  Special wrappers (notably split) may update the states of other VNIs, but normally an updater only potentially updates the state of the current VNI.  See the above description of the return value for information on how the fRunUpdate can indicate whether or not a VNI's state actually did change.

# fUriToNativeName(...) --   _**Not implemented**_  


# Node metadata

In addition to specifying the functions listed above, the following properties must be set on the wrapper

##p:defaultContentType  --   _**Not implemented**_  
