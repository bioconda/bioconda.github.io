:orphan:  .. only available via index, not via toctree
:nosearch:

.. title:: Package Recipe 'magcluster'
.. highlight: bash

magcluster
==========

.. conda:recipe:: magcluster
   :replaces_section_title:
   :noindex:

   Fast\, accurate\, Prokka\-free Magnetosome Gene Cluster \(MGC\) identification\, classification\, and visualization.

   :homepage: https://github.com/RunJiaJi/MagCluster
   :documentation: https://github.com/RunJiaJi/MagCluster#readme
   
   :license: GPL3 / GPL-3.0-or-later
   :recipe: /`magcluster <https://github.com/bioconda/bioconda-recipes/tree/master/recipes/magcluster>`_/`meta.yaml <https://github.com/bioconda/bioconda-recipes/tree/master/recipes/magcluster/meta.yaml>`_
   :links: doi: :doi:`10.1128/mra.01031-21`

   MagCluster is a specialized bioinformatics toolkit for identifying\,
   annotating\, and visualizing Magnetosome Gene Clusters \(MGCs\) in prokaryotic genomes.
   Version 1.0 removes external Prokka and BLAST dependencies\, utilizing native
   Pyrodigal and PyHMMER with 92 curated HMM profiles and multi\-locus synteny slicing.



.. conda:package:: magcluster

   |downloads_magcluster| |docker_magcluster|

   :versions:
      
      
      .. raw:: html

         <details><summary><span class="truncated-version-list"><code>1.1.4-0</code>,  <code>1.1.3-0</code>,  <code>1.1.2-0</code>,  <code>1.0.1-0</code>,  <code>1.0.0-1</code>,  <code>1.0.0-0</code>,  <code>0.2.5-0</code>,  <code>0.2.2-0</code>,  <code>0.2.0-0</code>,  </span></summary>
      

      ``1.1.4-0``,  ``1.1.3-0``,  ``1.1.2-0``,  ``1.0.1-0``,  ``1.0.0-1``,  ``1.0.0-0``,  ``0.2.5-0``,  ``0.2.2-0``,  ``0.2.0-0``,  ``0.1.8-0``,  ``0.1.6-0``

      
      .. raw:: html

         </details>
      

   
   :depends on biopython: ``>=1.80``
   :depends on clinker-py: ``>=0.0.30``
   :depends on pygenomeviz: ``>=1.0.0``
   :depends on pyhmmer: ``>=0.10.1``
   :depends on pyrodigal: ``>=3.0.0``
   :depends on python: ``>=3.10``
   :depends on pyyaml: ``>=6.0``
   :depends on rich: ``>=13.0.0``
   :depends on typer: ``>=0.16.0``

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

    pixi global install magcluster

to add into an existing workspace instead, run::

    pixi add magcluster

In the latter case, make sure to first add bioconda and conda-forge to the channels considered by the workspace::

    pixi workspace channel add conda-forge
    pixi workspace channel add bioconda

Conda
"""""

With conda_ installed and the Bioconda channel set up (see :ref:`bioconda_setup`), to install into an existing and activated environment, run::

    conda install magcluster

Alternatively, to install into a new environment, run::

    conda create -n envname magcluster

with ``envname`` being the name of the desired environment.

Container
"""""""""

Alternatively, every Bioconda package is available as a container image for usage with your preferred container runtime.
For e.g. docker, run::

    docker pull quay.io/biocontainers/magcluster:<tag>

(see `magcluster/tags`_ for valid values for ``<tag>``).

Integrated deployment
"""""""""""""""""""""

Finally, note that many scientific workflow management systems directly integrate both conda and container based software deployment.
Thus, workflow steps can be often directly annotated to use the package, leading to automatic deployment by the respective workflow management system, thereby improving reproducibility and transparency.
Check the documentation of your workflow management system to find out about the integration.

.. _conda: https://conda.io
.. _pixi: https://pixi.sh
.. |downloads_magcluster| image:: https://img.shields.io/conda/dn/bioconda/magcluster.svg?style=flat
   :target: https://anaconda.org/bioconda/magcluster
   :alt:   (downloads)
.. |docker_magcluster| image:: https://quay.io/repository/biocontainers/magcluster/status
   :target: https://quay.io/repository/biocontainers/magcluster
.. _`magcluster/tags`: https://quay.io/repository/biocontainers/magcluster?tab=tags


.. raw:: html

   <script>
      var package = "magcluster";
      var versions = ["1.1.4","1.1.3","1.1.2","1.0.1","1.0.0"];
   </script>

.. rubric:: Download stats

.. raw:: html
    
   <div style="width: 100%" id="download_plot_magcluster"></div>
   <div style="width: 100%" id="platform_plot_magcluster"></div>
   <div style="width: 100%" id="cdf_plot_magcluster"></div>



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
         
            // Build cdf plot for magcluster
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
               const point_data_resp = await fetch(`https://raw.githubusercontent.com/bioconda/bioconda-plots/main/plots/magcluster/cdf.json`)
               if (!point_data_resp.ok) {
                   throw new Error(`Fetching failed with HTTP code ${point_data_resp.status}.`);
               }
               const single_point = await point_data_resp.json();
    
               cdf_spec.data.values = cdf_plot_data;
               cdf_spec.data.values.push(single_point.pop());
               vegaEmbed('#cdf_plot_magcluster', cdf_spec);
            } catch (err) {
               console.error("An error occurred while building CDF plot: ", err)
            }
    
            // Build download plot for magcluster
            try {
               const spec_resp = await fetch("https://raw.githubusercontent.com/bioconda/bioconda-plots/main/resources/versions.vl.json")
               if (!spec_resp.ok) {
                   throw new Error(`Fetching failed with HTTP code ${spec_resp.status}.`);
               }
               const spec = await spec_resp.json();
               const version_data_resp = await fetch(`https://raw.githubusercontent.com/bioconda/bioconda-plots/main/plots/magcluster/versions.json`)
               if (!version_data_resp.ok) {
                   throw new Error(`Fetching failed with HTTP code ${version_data_resp.status}.`);
               }
               const plot_data = await version_data_resp.json();
               spec.data.values = plot_data;
               vegaEmbed('#download_plot_magcluster', spec);
            } catch (err) {
               console.error("An error occurred while building downloads plot: ", err)
            }
   
            // Build platform download plot for magcluster
            try {
               const spec_resp = await fetch("https://raw.githubusercontent.com/bioconda/bioconda-plots/main/resources/platforms.vl.json")
               if (!spec_resp.ok) {
                   throw new Error(`Fetching failed with HTTP code ${spec_resp.status}.`);
               }
               const spec = await spec_resp.json();
               const platform_data_resp = await fetch(`https://raw.githubusercontent.com/bioconda/bioconda-plots/main/plots/magcluster/platforms.json`)
               if (!platform_data_resp.ok) {
                   throw new Error(`Fetching failed with HTTP code ${platform_data_resp.status}.`);
               }
               const plot_data = await platform_data_resp.json();
               spec.data.values = plot_data;
               vegaEmbed('#platform_plot_magcluster', spec);
            } catch (err) {
               console.error("An error occurred while building platform downloads plot: ", err)
            }
         
      }
   </script>



Link to this page
-----------------

Render an |install-with-bioconda| badge with the following MarkDown::

   [![install with bioconda](https://img.shields.io/badge/install%20with-bioconda-brightgreen.svg?style=flat)](http://bioconda.github.io/recipes/magcluster/README.html)

.. |install-with-bioconda| image:: https://img.shields.io/badge/install%20with-bioconda-brightgreen.svg?style=flat
   :target: http://bioconda.github.io/recipes/magcluster/README.html