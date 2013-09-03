The documentation is written using [doxygen](http://www.stack.nl/~dimitri/doxygen/) for c++, [sphinx](http://sphinx-doc.org/) for python, and [breathe](https://pypi.python.org/pypi/breathe) to tie them together. 
It yields [this](http://ucl.github.io/dcprogs/index.html)

Pre-requisites
==============

Installing doxygen
------------------

* Linux: apt-get, yum, or other package manager
* Mac: ``brew install doxygen``
* Windows: binaries can be found [here](http://sourceforge.net/projects/doxygen/files/snapshots/)

Installing Sphinx
-----------------

* Linux: apt-get, yum, or pip (same as Mac)
* Mac: ``pip install sphinx``
* Windows: Depending on your setup
    - ``conda.bat install sphinx``
    - or, ``pip install sphinx``

**WARNING:** If using a virtual environment, it is recommended to run ``pip install --upgrade sphinx`` (within the virtual environment) so that sphinx is set up with the right path. Then one should make sure that ``SPHINX_EXECUTABLE`` in `build/CMakeCache.txt`` points to the correct sphinx executable.



Installing Breathe
------------------

In all cases, do ``pip install Breathe``, or ``easy_install Breathe``. On windows, it might first be necessary to install the pip package via conda.

Installing Sphinx plugin for citation
-------------------------------------

``sphinxcontrib.bibtext`` makes it possible to use a bibtex file, ``documentation/source/bibliography.bib``, to hold reference to papers. It can be installed with ``pip install sphinxcontrib-bibtex``

**NOTE:** On Mac, with python2.7 installed from brew, I've had to add an empty ``__init__.py`` file in ``site-packages/sphinxcontrib`` for its ``bibtex`` subpackage to be found.


Compiling the Documentation for Python
======================================

The code must be installed and accessible before trying to compile the documentation, at least when the python bindings are compiled.
This means:

1. The library is in the ``PATH`` (windows), ``DYLD_LIBRARY_PATH`` (Mac), or the ``LD_LIBRARY_PATH`` (Linux)
1. The python bindings are in the ``PYTHONPATH`` (e.g. ``python -c "import dcprogs.likelihood"`` does not fail)

The reason for this is that python documentation software will interrogate the package to find out what it contains. Hence the package needs to be available and loadable. Please refer to the [wiki](Installation-and-Setup) for instructions on installing DCProgs.

Once DCProgs is installed and available, do:

```bash
> cd /path/to/buid/
> make documentation
```

The documentation should be available at ``path/to/build/documentation/sphinx/index.html``.


Updating the web-page
---------------------

The dat for the web page resides on the same git repository that the code does in a special branch called ``gh-pages``. And conversely, github knows to  render [here](http://ucl.github.io/dcprogs/index.html) anything that is in the branch ``gh-pages``. 

It is possible to update the data and the web-page with the following commands:

1. Commit any changes to the code that should be kept safe.
1. Go to the build directory
1. Update the docs

    ```bash
    > make documentation 
    ```

1. Checkout the gh_pages using one the two lines below:

    ```
    > git checkout -t origin/gh-pages # If first time, if the branch does not exist 
    > git checkout gh-pages 
    ```

    At this point, the source directory does not contain code anymore. It contains data for the documentation webpage.

1. Copy the new documentation from the build directory to the source directory:

    ```bash
    > rsync -r documentation/sphinx/* ..
    ```

1. Commit the changes to the documentation. If nothing happens, there were likely no changes:

    ```bash
    > git commit -a
    ```
    At this juncture, the data has been updated on the local computer. All that needs to be done is to push it to github, so github knows to render it.

1. Push the changes back to github so the web-site can be updated:

    ```bash
    > git push
    ```
     
1. Checkout the master branch again

   ```bash
   > git checkout master
   ```

Compiling the documentation without Python bindings
===================================================

A fairly bare documentation of the c++ api is available. It can be obtained by running

```bash
> cd /path/to/build/
> make doxydocs
```

The documents are then available at ``build/documentation/html/index.html``.

