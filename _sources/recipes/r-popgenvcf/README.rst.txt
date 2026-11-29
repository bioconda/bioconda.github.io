:orphan:  .. only available via index, not via toctree
:nosearch:

.. title:: Package Recipe 'r-popgenvcf'
.. highlight: bash

r-popgenvcf
===========

.. conda:recipe:: r-popgenvcf
   :replaces_section_title:
   :noindex:

   Population genomics toolkit for VCF data

   :homepage: https://github.com/duceppemo/popgenVCF
   :documentation: https://duceppemo.github.io/popgenVCF/
   
   :license: MIT
   :recipe: /`r-popgenvcf <https://github.com/bioconda/bioconda-recipes/tree/master/recipes/r-popgenvcf>`_/`meta.yaml <https://github.com/bioconda/bioconda-recipes/tree/master/recipes/r-popgenvcf/meta.yaml>`_
   :links: doi: :doi:`10.5281/zenodo.21747067`

   A modular R package and command\-line toolkit for reproducible
   population\-genomic analysis of diploid\, biallelic SNP data stored in
   VCF files\: quality control\, PCA\, IBS\/MDS\, diversity\, FST\, kinship\,
   genetic sex check\, runs of homozygosity\, sliding\-window genome scans\,
   DAPC\, AMOVA\, population structure\, spatial genetics\, and
   manuscript\-oriented publication reports.



.. conda:package:: r-popgenvcf

   |downloads_r-popgenvcf| |docker_r-popgenvcf|

   :versions:
      
      

      ``1.0.16-0``

      

   
   :depends on __glibc: ``>=2.17,<3.0.a0``
   :depends on bcftools: 
   :depends on bioconductor-gdsfmt: ``>=1.46.0,<1.47.0a0``
   :depends on bioconductor-snprelate: ``>=1.44.0,<1.45.0a0``
   :depends on htslib: 
   :depends on libgcc: ``>=14``
   :depends on libgfortran: 
   :depends on libgfortran5: ``>=14.4.0``
   :depends on libstdcxx: ``>=14``
   :depends on pandoc: 
   :depends on r-ade4: 
   :depends on r-adegenet: 
   :depends on r-ape: 
   :depends on r-base: ``>=4.5,<4.6.0a0``
   :depends on r-data.table: 
   :depends on r-digest: 
   :depends on r-ggplot2: ``>=3.5.0``
   :depends on r-ggrepel: 
   :depends on r-igraph: 
   :depends on r-jsonlite: 
   :depends on r-openssl: 
   :depends on r-poppr: 
   :depends on r-processx: 
   :depends on r-rmarkdown: 
   :depends on r-scales: 
   :depends on r-vegan: 
   :depends on r-yaml: 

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

    pixi global install r-popgenvcf

to add into an existing workspace instead, run::

    pixi add r-popgenvcf

In the latter case, make sure to first add bioconda and conda-forge to the channels considered by the workspace::

    pixi workspace channel add conda-forge
    pixi workspace channel add bioconda

Conda
"""""

With conda_ installed and the Bioconda channel set up (see :ref:`bioconda_setup`), to install into an existing and activated environment, run::

    conda install r-popgenvcf

Alternatively, to install into a new environment, run::

    conda create -n envname r-popgenvcf

with ``envname`` being the name of the desired environment.

Container
"""""""""

Alternatively, every Bioconda package is available as a container image for usage with your preferred container runtime.
For e.g. docker, run::

    docker pull quay.io/biocontainers/r-popgenvcf:<tag>

(see `r-popgenvcf/tags`_ for valid values for ``<tag>``).

Integrated deployment
"""""""""""""""""""""

Finally, note that many scientific workflow management systems directly integrate both conda and container based software deployment.
Thus, workflow steps can be often directly annotated to use the package, leading to automatic deployment by the respective workflow management system, thereby improving reproducibility and transparency.
Check the documentation of your workflow management system to find out about the integration.

.. _conda: https://conda.io
.. _pixi: https://pixi.sh
.. |downloads_r-popgenvcf| image:: https://img.shields.io/conda/dn/bioconda/r-popgenvcf.svg?style=flat
   :target: https://anaconda.org/bioconda/r-popgenvcf
   :alt:   (downloads)
.. |docker_r-popgenvcf| image:: https://quay.io/repository/biocontainers/r-popgenvcf/status
   :target: https://quay.io/repository/biocontainers/r-popgenvcf
.. _`r-popgenvcf/tags`: https://quay.io/repository/biocontainers/r-popgenvcf?tab=tags


.. raw:: html

   <script>
      var package = "r-popgenvcf";
      var versions = ["1.0.16"];
   </script>

.. rubric:: Download stats

.. raw:: html
    
   <div style="width: 100%" id="download_plot_r-popgenvcf"></div>
   <div style="width: 100%" id="platform_plot_r-popgenvcf"></div>
   <div style="width: 100%" id="cdf_plot_r-popgenvcf"></div>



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
         
            // Build cdf plot for r-popgenvcf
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
               const point_data_resp = await fetch(`https://raw.githubusercontent.com/bioconda/bioconda-plots/main/plots/r-popgenvcf/cdf.json`)
               if (!point_data_resp.ok) {
                   throw new Error(`Fetching failed with HTTP code ${point_data_resp.status}.`);
               }
               const single_point = await point_data_resp.json();
    
               cdf_spec.data.values = cdf_plot_data;
               cdf_spec.data.values.push(single_point.pop());
               vegaEmbed('#cdf_plot_r-popgenvcf', cdf_spec);
            } catch (err) {
               console.error("An error occurred while building CDF plot: ", err)
            }
    
            // Build download plot for r-popgenvcf
            try {
               const spec_resp = await fetch("https://raw.githubusercontent.com/bioconda/bioconda-plots/main/resources/versions.vl.json")
               if (!spec_resp.ok) {
                   throw new Error(`Fetching failed with HTTP code ${spec_resp.status}.`);
               }
               const spec = await spec_resp.json();
               const version_data_resp = await fetch(`https://raw.githubusercontent.com/bioconda/bioconda-plots/main/plots/r-popgenvcf/versions.json`)
               if (!version_data_resp.ok) {
                   throw new Error(`Fetching failed with HTTP code ${version_data_resp.status}.`);
               }
               const plot_data = await version_data_resp.json();
               spec.data.values = plot_data;
               vegaEmbed('#download_plot_r-popgenvcf', spec);
            } catch (err) {
               console.error("An error occurred while building downloads plot: ", err)
            }
   
            // Build platform download plot for r-popgenvcf
            try {
               const spec_resp = await fetch("https://raw.githubusercontent.com/bioconda/bioconda-plots/main/resources/platforms.vl.json")
               if (!spec_resp.ok) {
                   throw new Error(`Fetching failed with HTTP code ${spec_resp.status}.`);
               }
               const spec = await spec_resp.json();
               const platform_data_resp = await fetch(`https://raw.githubusercontent.com/bioconda/bioconda-plots/main/plots/r-popgenvcf/platforms.json`)
               if (!platform_data_resp.ok) {
                   throw new Error(`Fetching failed with HTTP code ${platform_data_resp.status}.`);
               }
               const plot_data = await platform_data_resp.json();
               spec.data.values = plot_data;
               vegaEmbed('#platform_plot_r-popgenvcf', spec);
            } catch (err) {
               console.error("An error occurred while building platform downloads plot: ", err)
            }
         
      }
   </script>



Link to this page
-----------------

Render an |install-with-bioconda| badge with the following MarkDown::

   [![install with bioconda](https://img.shields.io/badge/install%20with-bioconda-brightgreen.svg?style=flat)](http://bioconda.github.io/recipes/r-popgenvcf/README.html)

.. |install-with-bioconda| image:: https://img.shields.io/badge/install%20with-bioconda-brightgreen.svg?style=flat
   :target: http://bioconda.github.io/recipes/r-popgenvcf/README.html