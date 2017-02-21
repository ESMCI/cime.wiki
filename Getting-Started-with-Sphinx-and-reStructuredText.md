The CIME documentation is written using reStructuredText markup language. 
ReStructuredText is a markup language, like HTML, markdown or latex. 

Sphinx is a python tool for publishing reStructuredText documents in other formats such as HTML and PDF.

The CIME documentation is stored in the gh-pages branch of the ESMCI/cime repository. 
The sphinx generated HTML pages are accessible from URL: `http://esmci.github.io/cime/doc/build/html/index.html <http://esmci.github.io/cime/doc/build/html/index.html>`_

Here are the steps for working with the ESMCI/cime documentation:

* make sure sphinx is installed on your local machine. See `Installing sphinx <http://www.sphinx-doc.org/en/stable/install.html>`_ for details.

* clone the gh-pages branch to your local machine

 >  git clone -b gh-pages https://github.com/ESMCI/cime.git

* edit the *.rst pages of interest in the ~/cime/doc/source directory

* generate the html pages using sphinx by running make in the ~/cime/doc directory

  > make html

Note: you may need to update your PATH environment variable to include the 
path to the sphinx-build script. On the mac, the default location for this script is:

  > ~/python-packages/bin/sphinx-build
  
* view your changes in a local browser window using::

  > open ~/cime/doc/build/html/index.html

* push just your .rst file changes back to the github gh-pages branch.


***

Here are some resources for learning markup with reStructuredText and using Sphinx.

* `reStructuredText Primer <http://www.sphinx-doc.org/en/stable/rest.html>`_
* `ReST Syntax <https://wiki.typo3.org/ReST_Syntax>`_
* `Sphinx (including how to get Sphinx) <http://www.sphinx-doc.org/en/stable/>`_

For Mac users with Macports (CGD folks, IS will install it for you if you don't already have it), I recommend: ::
% sudo port install py27-sphinx