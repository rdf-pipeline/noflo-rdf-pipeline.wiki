This page collects some notes about NoFlo, such as how to do certain things.

## Determining the sending node, when an event is received.
github branch dbooth-experiments commit 81f64f4756f76c50e95d57492000b1b5a9357239

Here is an event handler that was registered:
<pre>
function forwardData(event, payload) {
  var ps = payload;
  if (typeof payload === 'object') {
    ps = "[payload object]";
  }
  selfDumpEvent("forwardData", this, event, payload);
  if (event == 'data') {
    console.log("Forwarding "+event+" payload: "+payload);
    console.log("Connect ...");
    this.nodeInstance.outPorts.out.connect();
    console.log("Send ...");
    this.nodeInstance.outPorts.out.send(payload);
    console.log("Disconnect ...");
    this.nodeInstance.outPorts.out.disconnect();
    console.log("Done");
  }
  if (typeof payload === 'object' &&
        typeof payload.from === 'object' &&
        typeof payload.from.process === 'object' &&
        typeof payload.from.process.component === 'object') {
    console.log("From component: ", payload.from.process.component);
  }
}
</pre>

Here is payload.from.process.component that was logged to the console.  It is the node instance object of the sending node (map1 in this case):
<pre>
From component:  { error: [Function],
  inPorts:
   { ports:
      { name: [Object],
        state_file: [Object],
        updater: [Object],
        in: [Object] },
     name:
      { process: [Function: dumpEvent],
        options: [Object],
        sockets: [Object],
        node: 'map1',
        name: 'name',
        nodeInstance: [Circular],
        _events: {} },
     _events: {},
     state_file:
      { process: [Function: dumpEvent],
        options: [Object],
        sockets: [],
        node: 'map1',
        name: 'state_file',
        nodeInstance: [Circular] },
     updater:
      { process: [Function: dumpEvent],
        options: [Object],
        sockets: [Object],
        node: 'map1',
        name: 'updater',
        nodeInstance: [Circular],
        _events: {} },
     in:
      { process: [Function: forwardData],
        options: [Object],
        sockets: [Object],
        node: 'map1',
        name: 'in',
        nodeInstance: [Circular],
        _events: {} } },
  outPorts:
   { ports: { out: [Object], error: [Object] },
     out:
      { cache: {},
        options: [Object],
        sockets: [Object],
        node: 'map1',
        name: 'out',
        nodeInstance: [Circular],
        _events: {} },
     _events: {},
     error:
      { cache: {},
        options: [Object],
        sockets: [],
        node: 'map1',
        name: 'error',
        nodeInstance: [Circular] } },
  description: 'Component for a RDF Pipeline FileNode,            using file updater script from the @in port',
  icon: 'external-link',
  componentName: 'rdf-components/Map',
  nodeId: 'map1',
  _events: { icon: [Function] },
  started: true }
</pre>

