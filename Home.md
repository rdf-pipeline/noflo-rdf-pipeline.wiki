This wiki provides documentation on the RDF Pipeline Framework (JavaScript version).  It is a port of the [https://github.com/rdf-pipeline/framework Perl version], but with significant architectural changes along the way.  It makes use of the [http://noflojs.org/ NoFlo library] for creating, visualizing and running dataflow graphs.

This repository contains software that is built on top of other repositories under the rdf-pipeline.  Specificially, a user should install the software in this order: 

* [noflo-ui](https://github.com/rdf-pipeline/noflo-ui)
* [noflo-nodejs](https://github.com/rdf-pipeline/noflo-nodejs)
* [noflo-rdf-components](https://github.com/rdf-pipeline/noflo-rdf-components)
* [noflo-rdf-pipeline](https://github.com/rdf-pipeline/noflo-rdf-pipeline)

## Develop Branch Instructions ##

Clone the noflo-ui repository and checkout the develop branch. Follow the instructions in the README.md to install the branch globally via npm link.

    $ git clone https://github.com/rdf-pipeline/noflo-ui.git
    $ cd noflo-ui
    $ git checkout develop
    $ npm install
    $ grunt build
    $ npm link

Clone the noflo-nodejs repository and checkout the develop branch. Follow the instructions in the README.md to install the branch globally via npm link.

    $ git clone https://github.com/rdf-pipeline/noflo-nodejs.git
    $ cd noflo-nodejs
    $ git checkout develop
    $ npm install
    $ npm link

Clone the noflo-rdf-components repository and checkout the develop branch. Then add the noflo-nodejs to the project.

    $ git clone https://github.com/rdf-pipeline/noflo-rdf-components.git
    $ cd noflo-rdf-components
    $ git checkout develop
    $ npm install
    $ npm link noflo-nodejs

Run the noflo-ui and noflo-nodejs (from the noflo-rdf-components repository).

    $ noflo-ui --host localhost --port 8080
    $ echo "{}" > output.json
    $ node node_modules/.bin/noflo-nodejs --register false --host localhost --port 3569 --secret mysecret --ide http://localhost:8080/ --graph output.json --save-graph output.json

The UI can now be accessed at [localhost:3569](http://localhost:3569/) and [localhost:3569/node/](http://localhost:3569/node/)