:orphan:  .. only available via index, not via toctree
:nosearch:

.. title:: Package Recipe 'tecap'
.. highlight: bash

tecap
=====

.. conda:recipe:: tecap
   :replaces_section_title:
   :noindex:

   3\' terminal exon capture diagnostics for long\-read scRNA\-seq

   :homepage: https://github.com/FullLengthFanatic/tecap
   :license: MIT / MIT
   :recipe: /`tecap <https://github.com/bioconda/bioconda-recipes/tree/master/recipes/tecap>`_/`meta.yaml <https://github.com/bioconda/bioconda-recipes/tree/master/recipes/tecap/meta.yaml>`_
   :links: doi: :doi:`10.5281/zenodo.19762736`

   tecap classifies long\-read alignments by where their 3\' end lands relative
   to the terminal exon\, its UTR\, and a polyA site atlas. It decomposes
   capture failures into nine mechanism buckets and measures reference base
   composition downstream of each cleavage site\, separating classical A\-tract
   internal priming \(\>\=60\% A\) from moderate\-A priming \(30\-50\% A\). Empirically
   the two regimes split single\-cell preps from bulk Iso\-Seq\; the biochemical
   driver of the split is currently uncharacterized. Designed for PacBio
   Iso\-Seq \/ Kinnex and Oxford Nanopore cDNA BAMs. Direct\-RNA sequencing is
   unsupported.



.. conda:package:: tecap

   |downloads_tecap| |docker_tecap|

   :versions:
      
      

      ``0.5.0-0``,  ``0.4.0-1``,  ``0.4.0-0``,  ``0.3.2-0``,  ``0.3.1-0``,  ``0.2.0-0``

      

   
   :depends on intervaltree: ``>=3.1``
   :depends on matplotlib-base: ``>=3.5``
   :depends on numpy: ``>=1.22``
   :depends on pysam: ``>=0.22``
   :depends on python: ``>=3.9``

   :additional platforms:
      


Installation
------------

You need a conda-compatible package manager
(currently either `pixi <https://pixi.sh>`__, `conda <https://docs.conda.io/projects/conda>`__, or `micromamba <https://mamba.readthedocs.io>`__)
and the Bioconda channel already activated (see :ref:`bioconda_setup`).
Below, we show how to install with either pixi or conda (for micromamba and mamba, commands are essentially the same as with conda).

Pixi
""""

With pixi_ installed and the Bioconda channel set up (see :ref:`bioconda_setup`),
to install globally, run::

    pixi global install tecap

to add into an existing workspace instead, run::

    pixi add tecap

In the latter case, make sure to first add bioconda and conda-forge to the channels considered by the workspace::

    pixi workspace channel add conda-forge
    pixi workspace channel add bioconda

Conda
"""""

With conda_ installed and the Bioconda channel set up (see :ref:`bioconda_setup`), to install into an existing and activated environment, run::

    conda install tecap

Alternatively, to install into a new environment, run::

    conda create -n envname tecap

with ``envname`` being the name of the desired environment.

Container
"""""""""

Alternatively, every Bioconda package is available as a container image for usage with your preferred container runtime.
For e.g. docker, run::

    docker pull quay.io/biocontainers/tecap:<tag>

(see `tecap/tags`_ for valid values for ``<tag>``).

Integrated deployment
"""""""""""""""""""""

Finally, note that many scientific workflow management systems directly integrate both conda and container based software deployment.
Thus, workflow steps can be often directly annotated to use the package, leading to automatic deployment by the respective workflow management system, thereby improving reproducibility and transparency.
Check the documentation of your workflow management system to find out about the integration.

.. _conda: https://conda.io
.. _pixi: https://pixi.sh
.. |downloads_tecap| image:: https://img.shields.io/conda/dn/bioconda/tecap.svg?style=flat
   :target: https://anaconda.org/bioconda/tecap
   :alt:   (downloads)
.. |docker_tecap| image:: https://quay.io/repository/biocontainers/tecap/status
   :target: https://quay.io/repository/biocontainers/tecap
.. _`tecap/tags`: https://quay.io/repository/biocontainers/tecap?tab=tags


.. raw:: html

   <script>
      var package = "tecap";
      var versions = ["0.5.0","0.4.0","0.4.0","0.3.2","0.3.1"];
   </script>

.. rubric:: Download stats

.. raw:: html
    
   <div style="width: 100%" id="download_plot_tecap"></div>
   <div style="width: 100%" id="platform_plot_tecap"></div>
   <div style="width: 100%" id="cdf_plot_tecap"></div>



   .. Create all the necessary plots for each package by loading all the
      correct specs and data. Important points on the place and implementation
      of this script block:
      1. It is here, and not in a separate HTML file, as it needs to have the
         `package.name` rendered in for each package.
      2. All packages are handled in one `window.onload` function, as multiple
         instances of this throughout a (rendered) HTML just overwrite each
         other.

   <script>
      window.onload = async function() {
         
            // Build cdf plot for tecap
            try {
               const cdf_spec_resp = await fetch("https://raw.githubusercontent.com/bioconda/bioconda-plots/main/resources/cdf.vl.json")
               if (!cdf_spec_resp.ok) {
                   throw new Error(`Fetching failed with HTTP code ${cdf_spec_resp.status}.`);
               }
               const cdf_spec = await cdf_spec_resp.json();
               const cdf_data_resp = await fetch("https://raw.githubusercontent.com/bioconda/bioconda-plots/main/plots/cdf.json")
               if (!cdf_data_resp.ok) {
                   throw new Error(`Fetching failed with HTTP code ${cdf_data_resp.status}.`);
               }
               const cdf_plot_data = await cdf_data_resp.json();
               const point_data_resp = await fetch(`https://raw.githubusercontent.com/bioconda/bioconda-plots/main/plots/tecap/cdf.json`)
               if (!point_data_resp.ok) {
                   throw new Error(`Fetching failed with HTTP code ${point_data_resp.status}.`);
               }
               const single_point = await point_data_resp.json();
    
               cdf_spec.data.values = cdf_plot_data;
               cdf_spec.data.values.push(single_point.pop());
               vegaEmbed('#cdf_plot_tecap', cdf_spec);
            } catch (err) {
               console.error("An error occurred while building CDF plot: ", err)
            }
    
            // Build download plot for tecap
            try {
               const spec_resp = await fetch("https://raw.githubusercontent.com/bioconda/bioconda-plots/main/resources/versions.vl.json")
               if (!spec_resp.ok) {
                   throw new Error(`Fetching failed with HTTP code ${spec_resp.status}.`);
               }
               const spec = await spec_resp.json();
               const version_data_resp = await fetch(`https://raw.githubusercontent.com/bioconda/bioconda-plots/main/plots/tecap/versions.json`)
               if (!version_data_resp.ok) {
                   throw new Error(`Fetching failed with HTTP code ${version_data_resp.status}.`);
               }
               const plot_data = await version_data_resp.json();
               spec.data.values = plot_data;
               vegaEmbed('#download_plot_tecap', spec);
            } catch (err) {
               console.error("An error occurred while building downloads plot: ", err)
            }
   
            // Build platform download plot for tecap
            try {
               const spec_resp = await fetch("https://raw.githubusercontent.com/bioconda/bioconda-plots/main/resources/platforms.vl.json")
               if (!spec_resp.ok) {
                   throw new Error(`Fetching failed with HTTP code ${spec_resp.status}.`);
               }
               const spec = await spec_resp.json();
               const platform_data_resp = await fetch(`https://raw.githubusercontent.com/bioconda/bioconda-plots/main/plots/tecap/platforms.json`)
               if (!platform_data_resp.ok) {
                   throw new Error(`Fetching failed with HTTP code ${platform_data_resp.status}.`);
               }
               const plot_data = await platform_data_resp.json();
               spec.data.values = plot_data;
               vegaEmbed('#platform_plot_tecap', spec);
            } catch (err) {
               console.error("An error occurred while building platform downloads plot: ", err)
            }
         
      }
   </script>



Link to this page
-----------------

Render an |install-with-bioconda| badge with the following MarkDown::

   [![install with bioconda](https://img.shields.io/badge/install%20with-bioconda-brightgreen.svg?style=flat)](http://bioconda.github.io/recipes/tecap/README.html)

.. |install-with-bioconda| image:: https://img.shields.io/badge/install%20with-bioconda-brightgreen.svg?style=flat
   :target: http://bioconda.github.io/recipes/tecap/README.html