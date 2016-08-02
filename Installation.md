# RDF-Pipeline Installation

## Orientation

The RDF pipeline is layered on node 4.2.2 and noflo. So you need to install each in turn and then finally link up the RDF noflo components.

(We need more here.)


## Steps

This sequence of steps install noflo on your local Linux computer. It has been tested with RHEL 6 and Ubuntu 16.04.

1. Install nodejs 4.2.2 using either [nvm](https://www.npmjs.com/package/nvm) or the platform package manager. Nvm has the benefit that it will let you specify a particular version but its a little more involved to use.

2. Test it:

```bash
$ node --version # report the version
4.2.2

$ node -p -e 'process.cwd()' # run a one-liner
/home/you/src/rdf-pipeline/noflo-rdf-pipeline.wiki
```

3. Install noflo from a zipped file release. By convention, we put it in `~/src/rdf-pipeline/noflo-server`:

```bash
mkdir -p ~/src/rdf-pipeline; cd $_
wget https://github.com/rdf-pipeline/noflo-server/releases/download/v0.0.0/noflo-server.zip; unzip noflo-server  # noflo-server installed in ~/src/rdf-pipeline/noflo-server
```

4. Fetch the `noflo-rdf-components`:

```bash
cd ~/src/rdf-pipeline; git clone git@github.com:rdf-pipeline/noflo-rdf-components;
cd noflo-ref-components; git checkout develop
npm install
npm link # sudo npm link if you've installed node with a package manager
```

5. Hook up the components:
```bash
cd ~/src/rdf-pipeline/noflo-server
npm install
grunt clean build  ## avoid this step if you unzipped from a zipped release ... which you did
npm link # sudo npm link if you've installed node with a package manager
npm link noflo-rdf-components
```

(This all needs testing and additional explaination.)

After you have installed the parts, you can move on to [Getting Started](Getting-Started-With-the-RDF-Pipeline.md) to get started.
