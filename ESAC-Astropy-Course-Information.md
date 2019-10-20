# ESAC Astropy Course Information

## Requirements and installation

To follow all of the tutorials in this workshop, you will need the following software installed:

* Python 3.5 or later
* Jupyter Notebook
* Numpy
* Matplotlib
* SciPy
* Astropy 3.2 or later
* reproject
* photutils
* regions
* astropy-healpix
* astroquery
* APLpy
* PyVO

If you have never used Python before, we recommend downloading the [Miniconda distribution](https://docs.conda.io/en/latest/miniconda.html) and installing it then following the steps for **If you use conda** below.

## If you use conda

If you use conda, the easiest way to get set up quickly is to create a new environment with all the required dependencies by running:

    conda create -n astropy-workshop -f environment.yml

Anytime you want to switch to this environment, you can then do:

    conda activate astropy-course

(if this doesn't work, try ``source activate py37``). If you want to start using any of the packages in your regular environment after the workshop, see the **After the workshop** section.

## If you use pip

If you normally use pip to manage your dependencies, provided that you are using Python 3.5 or later you can install all the required dependencies by running:

    pip install -r requirements.txt