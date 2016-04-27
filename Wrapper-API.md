# Introduction
This page documents the JavaScript version.  See also [perl version](https://github.com/rdf-pipeline/framework/wiki/Wrapper-Interface)

The RDF Pipeline Framework is designed to allow new wrappers to be implemented for new node types. A wrapper is provided by implementing the wrapper interface and registering the wrapper with the Framework.   **TODO:** Decide how to register the wrapper with the Framework.

A wrapper must implement the following functions. 

# fExists(...) -- REQUIRED

### Parameters:

* **data** -- Reference to a JS object representing a state -- i.e., the state.data property of a VNI State object.

### Returns:

* Boolean: true (1) iff _data_ exists. 

Tests whether a state or local cache exists. If it is not possible to determine reliably whether an object of this wrapper type exists, then fExists should always return true. This is the case, for example for GraphNode, because the SPARQL standard does not define a reliable way to determine whether a graph exists if it is empty, because empty graphs may be silently and automatically deleted by the SPARQL server.

# fRunUpdater(...) -- REQUIRED

### Parameters:

* **vni** -- Current VNI whose updater is to be run.  The updater, inputs and state are all picked up from this VNI.

### Returns:

* A normal wrapper should just return the empty hash: {}.  However, special wrappers (notably split) that need to explicitly manipulate VNIs may return a hash that maps vnids to new LMs, indicating which VNI states were potentially updated.  If the new LM for one of those vnids differs from the previous LM for the associated VNI then that indicates that its state changed.  The LM of the current VNI (the vni parameter) is always checked for changes anyway, which is why the fRunUpdater of a normal wrapper does not need to explicitly return a {[vni.vnid]: vni} pair.  Other vnids not included in the returned object are not checked for state changes.   

Runs the node's updater, to potentially update given VNI's state.  Special wrappers (notably split) may update the states of other VNIs, but normally an updater potentially updates only the state of the current VNI.  See the above description of the return value for a description of how the fRunUpdate can indicate whether or not a VNI's state actually did change.

To indicate that an updater failed, fRunUpdater should throw an error.  The Framework will catch the error and set it into the node's error state.

# fDestroyState(...) -- REQUIRED

### Parameters:

* **state** -- Reference to a JS State object representing a state -- i.e., the state.data property of a VNI State object.

### Returns:

* Nothing.

Destroys the given State object, cleaning up resources as needed for this wrapper.

The wrapper may need a corresponding function for creating a state, but it is not a part of the wrapper API because the underlying Framework does not need to call it.  This is because the wrapper will already be able to know whether a node's State exists (because the wrapper already implements fExists), so it can create the state if needed when fRunUpdater is called.

