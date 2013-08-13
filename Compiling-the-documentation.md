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

Installing Breathe
------------------

In all cases, do ``pip install Breathe``, or ``easy_install Breathe``. On windows, it might first be necessary to install the pip package via conda.

Installing Sphinx plugin for citation
-------------------------------------

``sphinxcontrib.bibtext`` makes it possible to use a bibtex file, ``documentation/source/bibliography.bib``, to hold reference to papers. It can be installed with ``pip install sphinxcontrib-bibtex``

**NOTE:** On Mac, with python2.7 installed from brew, I've had to add an empty ``__init__.py`` file in ``site-packages/sphinxcontrib`` for its ``bibtex`` subpackage to be found.







