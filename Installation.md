# Installation

## Orientation

The RDF Pipeline Framework is layered on node.js 4.2.2 and noflo. So you need to install each in turn and then finally link up the RDF Pipeline Framework components.

## Platforms
The RDF Pipeline Framework has only been tested on Linux (Centos 7.1, Ubuntu 14.04 and Ubuntu 16.04).

## Steps

This sequence of steps install noflo on your local Linux computer. It has been tested with Centos 7.1 and Ubuntu 16.04.

0. Optionally, install Centos 7.1 or Ubuntu 16.04 as virtual machine. Make your network device "bridged" so you can ssh into the virtual machine.

1. Install nodejs 4.2.2 using either [nvm](http://nvm.sh) or the platform package manager. Nvm has the benefit that it will let you specify a particular version but it's a little more involved to use.

2. Configure nvm for use as directed in the previous step and at the website.

3. Install nodejs v4.2.2:
```bash
nvm install v4.2.2
```

4. Test it:

```bash
$ node --version # report the version
4.2.2

$ node -p -e 'process.cwd()' # run a one-liner
/home/you/src/rdf-pipeline/noflo-rdf-pipeline.wiki
```

5. Check that you have `java` and `javac` installed. If not, install it using your package manager:

```bash
java -version
javac -version

sudo yum install java java-devel  # apt-get on Ubuntu
```

6. Install noflo from a zipped file release. By convention, we put it in `~/src/rdf-pipeline/noflo-server`:

```bash
mkdir -p ~/src/rdf-pipeline; cd $_
wget https://github.com/rdf-pipeline/noflo-server/releases/download/v0.0.0/noflo-server.zip; unzip noflo-server  # noflo-server installed in ~/src/rdf-pipeline/noflo-server
```

7. Fetch the `noflo-rdf-components`:

```bash
cd ~/src/rdf-pipeline
git clone git@github.com:rdf-pipeline/noflo-rdf-components;
cd noflo-ref-components
git checkout develop
npm install
npm link # sudo npm link if you've installed node with a package manager
```

8. Hook up the components:
```bash
cd ~/src/rdf-pipeline/noflo-server
npm install
grunt clean build  ## avoid this step if you unzipped from a zipped release ... which you did
npm link # sudo npm link if you've installed node with a package manager
npm link noflo-rdf-components
```

(This all needs testing and additional explaination.)

After you have installed the parts, you can move on to [Getting Started](Getting-Started-With-the-RDF-Pipeline) to get started.
