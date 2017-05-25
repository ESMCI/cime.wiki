## Getting Started

The CIME documentation is written using reStructuredText markup language. 
ReStructuredText is a markup language, like HTML, markdown or latex. 

Sphinx is a python tool for publishing reStructuredText documents in other formats such as HTML and PDF.

The CIME documentation is stored in the "gh-pages" branch of the ESMCI/cime repository. 
The sphinx generated HTML pages are accessible from URL [http://esmci.github.io/cime/doc/build/html/index.html](http://esmci.github.io/cime/doc/build/html/index.html)

Here are the steps for working with the ESMCI/cime documentation:

* make sure sphinx is installed on your local machine. See [Installing sphinx] (http://www.sphinx-doc.org/en/stable/install.html) for details. The easiest way to install is 'pip install sphinx'.

* clone the gh-pages branch to your local machine

  > git clone -b gh-pages git@github.com:ESMCI/cime.git gh-pages

* edit the *.rst pages of interest in the gh-pages/doc/source directory

* generate the html pages using sphinx by running "make html" in the gh-pages/doc directory
Note: you may need to update your PATH environment variable to include the 
path to the sphinx-build script. On the mac, the default location for this script is python-packages/bin/sphinx-build.

  > make html
  
* view your changes in a local browser window using::

  > open gh-pages/doc/build/html/index.html

* commit your .rst changes to the gh-pages branch.  Keep .rst commits separate from any others.

* _push just those rst changes_ back to the github gh-pages branch.

  > git push origin gh-pages

* _when you are done writing docs for the day_, make a single commit for all the changes in doc/build and push that to the gh-pages branch.

The resulting URL with the html generated pages is:

(https://esmci.github.io/cime/doc/build/html/index.html)

## Avoiding Conflicts

* Feel free to generate the html locally as often as you want, but do not commit the regenerated html yet

* When you're finished with your changes, from the doc subdirectory:

      git checkout -- doc/build

this resets the generated html to whatever it was on the remote

* Do the following in rapid succession to avoid conflicts:

      git pull
      make html
      git add ...
      git commit -m "Update html"
      git push

## Generating PDF

The conf.py file in the gh-pages can generate a PDF version of the documentation using a sphinx module add-on as follows:

1. Install rst2pdf
 - use your package manager (or)
 - pip install rst2pdf (or)
 - easy_install rst2pdf

2. Add rst2pdf to the list of extensions in conf.py

   extensions = ['rst2pdf.pdfbuilder']

This list will be empty if you accepted the defaults when the project was setup. If not, just append 'rst2pdf.pdfbuilder' to the list.

3. Add a pdf_documents variable to conf.py

   pdf_documents = [(master_doc, u'CIME_Users_Guide', u'CIME Users Guide (PDF)', u'list-of-authors'),]

For all supported options, please check the manual The Rst2pdf Handbook
 There is also a Sphinx related section towards the end of the manual.

4. Generate pdf

   > sphinx-build -b pdf source build/pdf

The generated pdf will be in the build/pdf directory.

For convenience, you can add this command to Makefile/make.bat (Windows)

***

Here are some resources for learning markup with reStructuredText and using Sphinx.

* [reStructuredText Primer] (http://www.sphinx-doc.org/en/stable/rest.html)
* [ReST Syntax] (https://wiki.typo3.org/ReST_Syntax)
* [Sphinx (including how to get Sphinx)] (http://www.sphinx-doc.org/en/stable/)
* [reStructured syntax] (http://thomas-cokelaer.info/tutorials/sphinx/rest_syntax.html#tables)

For Mac users with Macports (CGD folks, IS will install it for you if you don't already have it), I recommend:
> sudo port install py27-sphinx