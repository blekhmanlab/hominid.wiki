## Set up a Python 3 virtual environment on a Linux computer using the Anaconda distribution ##

These are instructions on how to set up a Python 3 virtual environment to run 
Hominid. This is one way to do it; there may be better ways.

The instructions, below, are for a computer with x86\_64 architecture
running Ubuntu and were tested on Ubuntu 14.04.4 LTS and 16.04.1 LTS. 

The overall procedure is to download and install a minimal but complete 
Python 3 distribution called miniconda3.  Then use miniconda3 to 
create a virtual environment with most of the necessary Python packages
already installed.  The mpi4py package must be built in the virtual
environment using `pip` rather than `conda`. Once the virtual environment
is in place it can be used to run the Hominid programs.

### A. Install a Message Passing Interface (MPI) implementation ###
Make sure a MPI implementation is available before installing mpi4py.
OpenMPI on Ubuntu 14.04 and 16.04 is tested with Hominid.

  ```
  $ sudo apt-get update
  $ sudo apt-get install mpi-default-dev openmpi-bin
  ```
### B. Create a python virtual environment ###

1. Download and install miniconda3. 
(That is a capitol 'O' not zero on the wget command line.)

	```bash
	$ wget http://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh -O miniconda3.sh
	$ chmod u+x miniconda3.sh
	$ ./miniconda3.sh
	```

  * You will be asked to accept the license as part of the installation process.

  * Accept the default installation directory unless you have good reason 
    not to.  The default directory is `~/miniconda3`.

  * The installer will ask if you want to modify your `PATH` in `.bashrc`.
    Choose `yes`. If you choose `no`, remember that you will need to use
    full pathnames in subsequent steps.

2. Close your terminal and open a new one so the update to your PATH variable takes effect. In the new terminial update the conda package manager.

   ```
   $ conda update conda
   ```

3. Create a new virtual environment to run `hominid.py`, 
   `stability_selection.py`, and `sort_results.py`. The 
   new virtual environment will be installed in the `~/miniconda3/envs`
   directory. Here the the virtual environment is named
   `venv_hominid` but it could be called almost anything.

   ```
   $ conda create -n venv_hominid anaconda
   ```

4. Activate the virtual environment and update pip, numpy, pandas and 
   scipy. You can activate the virtual environment with `source activate 
   venv_hominid`. Once the virtual environment is activated `(venv_hominid)`
   will be prepended to the command prompt.

   ```
   $ source activate venv_hominid
   (venv_hominid)$ conda update pip numpy pandas scipy
   ```

5. Install mpi4py and scikits.bootstrap. These packages are not available 
   through `conda`, so use `pip`.

   ```
   (venv_hominid)$ pip install mpi4py scikits.bootstrap
   ```

6. Deactivate the virtual environment. Not strictly necessary unless 
   you want to use a different Python distribution in this terminal session.

   ```
   (venv_hominid)$ source deactivate
   ```

7. Activate the virtual environment before running any of the Lasso 
   software (`hominid.py`, `stability_selection.py`, or `sort_results.py`):

   ```
   $ source activate venv_hominid
   ```

### Optional: install R 3.2+ and rpy2 ###

R and rpy2 are required only to use the plotting script. The easiest way to set up
these requirements is to install R with `conda` and rpy2 with `pip` as follows:

```
(venv_hominid)$ conda install -c r r-essentials
(venv_hominid)$ pip install rpy2
```
