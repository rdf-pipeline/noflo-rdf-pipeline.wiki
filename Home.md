This wiki provides documentation on the RDF Pipeline Framework (JavaScript version).  It is a port of the [https://github.com/rdf-pipeline/framework Perl version], but with significant architectural changes along the way.  It makes use of the [http://noflojs.org/ NoFlo library] for creating, visualizing and running dataflow graphs.

This repository contains software that is built on top of other repositories under the rdf-pipeline.  Specificially, a user should install the software in this order: 

* [noflo-ui](https://github.com/rdf-pipeline/noflo-ui) -- We use this to serve the NoFlo GUI to the browser
* [noflo-nodejs](https://github.com/rdf-pipeline/noflo-nodejs) -- We use this to run the pipeline
* [noflo-rdf-components](https://github.com/rdf-pipeline/noflo-rdf-components) -- This provide our RDF Pipeline components
* [noflo-rdf-pipeline](https://github.com/rdf-pipeline/noflo-rdf-pipeline) -- This repo
