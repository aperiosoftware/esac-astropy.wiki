# ESAC Astropy Course Information

## Requirements and installation

To follow all of the tutorials in this workshop, you will need the following software installed:

* Python 3.5 or later
* Jupyter Notebook
* Numpy
* Matplotlib
* SciPy
* Astropy 3.1 or later
* reproject
* photutils
* regions
* astropy-healpix
* astroquery
* APLpy
* PyVO

If you have never used Python before, we recommend downloading the [Miniconda distribution](https://docs.conda.io/en/latest/miniconda.html) and installing it then following the steps for **If you use conda** below.

## If you use conda

If your regular conda environment uses Python 2.7, the first step is to create a new environment for this workshop:

    conda create -n py37 python=3.7

and switch to it:

    conda activate py37

(if this doesn't work, try ``source activate py37``). If you normally use Python 3.5 or above, you can ignore this (although you can still make an environment as above if you want to keep the workshop packages separate).

Make sure that your Python version is >=3.5:

    $ python --version
    Python 3.7.4

Then install the above dependencies with:

    conda install -c astropy notebook matplotlib astropy=3.2 reproject=0.5 photutils=0.7 regions=0.4 astroquery=0.3.10 aplpy=2.0 pyvo=1.0