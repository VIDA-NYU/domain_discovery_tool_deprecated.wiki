# Software Environment
The Domain Discovery Tool is built upon a Python/Java/JavaScript stack.

## Python
The core Python technologies in use are:
* certifi - SSL connections to ElasticSearch
* CherryPy - web server
* elasticsearch - connection to ElasticSearch
* Fabric - configuration management
* NLTK - tokenization, language recognition
* scikit-learn - feature extraction, PCA, TSNE, K-Mean

There are a few tools that are required as dependencies for other tools:
* requests - needed by Python elasticsearch package
* scipy - needed by scikit-learn

## Java
The core Java technologies in use are:
* junit - unused?
* httpclient
* boilerpipe
* xerces - deprecated?
* nekohtml
* elasticsearch (as a standalone application)
* ache (as a standalone application)

The Maven tool is used to build the Java application, `seeds_generator`

In turn, `seeds_generator` provides a single tool, `page_downloader`, which is responsible for interacting with Bing and providing a concurrent downloading queue.  The remainder of the functionality in seeds_generator (processing the downloaded pages), is done from the Python stack.

## JavaScript
The core JavaScript technologies in use are:
* JQuery (UI, URLive)
* D3 (Layout, Slider, Lasso)
* Moment
* Queue
* Bootstrap DateTimePicker

These libraries live in `vis/html/js/libs`. DDT JavaScript libraries for crawling and managing data live in `vis/html/js`.

# Coordination

The front-end of DDT is a highly JavaScript-driven interactive single-page web application.  From DDT, the user can trigger new searches to Bing, which are then automatically downloaded and (cached somewhere?) by the Java application (see seeds_generator/download.py for the control structures).  These are then visualized in D3.  Web pages can then be selected and marked as relevant or irrelevant by the user, before finally a model is built for ACHE.

All information is persisted to an ElasticSearch instance, except for a file called queries.txt, which appears to be a brittle way to pass information about the last search query entered by the user to the other applications. 


# Building/configuring DDT

Building and deploying the Domain Discovery Tool can either be done manually to create a local development environment, or automatically by conda or Docker for deployment.

A tool for building the application in development-mode assisted by conda is currently a work-in-progress.

## The Conda build environment

The conda build environment is currently only supported on 64-bit OS X and Linux.

First install conda, either through the Anaconda or miniconda installers provided by Continuum.  You will also need Git and a Java Development Kit.  These are system tools that are generally not provided by conda.

Clone the DDT repository and enter it:

```
https://github.com/ViDA-NYU/domain_discovery_tool
cd domain_discovery_tool
```

Check out the unmerged branch with Aron's changes for development.

```
git checkout ahmadia/dev_mode
```

Then, create the conda environment for ddt:

```
conda env create
```

Now activate it:

```
source activate ddt
```

Now, you can build the `seeds_generator` application:

```
pushd seeds_generator
mvn compile assembly:single
popd
```

Run the NLTK downloader:

```
python -m nltk.downloader -d ${PWD}/nltk_data stopwords brown punkt
```

Now create the CherryPy configuration for the application:

```
sed "s#tools.staticdir.root = .#tools.staticdir.root = ${PWD}/vis/html#g" vis/config.conf-in > vis/config.conf
```

The above line should copy `config.conf-in` to `config.conf` and replace the `tools.staticdir.root=.` relative location with an absolute path.

Link in the word2vec data that conda downloaded for you:

```
ln $(dirname $(which deactivate))/../data/D_cbow_pdw_8B.pkl ${PWD}/ranking
```

You should now have accomplished the following:

* Installed the basic conda environment for all Java/Python/data dependencies as `ddt`
* Downloaded the NLTK stopwords/brown corpora and the punkt tokenizer into `nltk_data`
* Configured CherryPy by writing the `vis/config.conf` file
* Hard-linked the `D_cbow_pdw_8B.pkl` file into `ranking` 

Double-check that the DDT environment is active and that `which elasticsearch` resolves to the `elasticsearch` in the conda DDT environment.

You should now be able to launch `elasticsearch` using `supervisord`.  You can also manually launch it in a second terminal window.

Now, launch the CherryPy application using the `ddt-dev` script in `bin`:

```
./bin/ddt-dev
```

Navigate to http://localhost:8084/ to test the locally-installed application.
