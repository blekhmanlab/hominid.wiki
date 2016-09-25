## Set up a Python 3 virtual environment on a Linux computer using the Anaconda distribution ##

These are instructions on how to set up a Python 3 virtual environment to run 
Hominid. This is one way to do it; there may be better ways.

The instructions, below, are for a computer with x86\_64 architecture
running Ubuntu and were tested on Ubuntu 14.04.4 LTS and 16.04.1 LTS. 

The overall procedure is to download and install a minimal but complete 
Python 3 distribution called miniconda3.  Then use miniconda3 to 
create a virtual environment with most of the necessary Python packages
already installed.  The mpi4py package must be built in the virtual
environment using `pip` rather than `conda` inside the virtual environment.
Once the virtual environment is in place it can be used to run the Hominid programs.

### A. Install a message passing interface (MPI) ###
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

2. Update the conda package manager.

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
   $ source ~/miniconda3/bin/activate venv_hominid
   ```
### Optional: install R 3.2+ and rpy2 ###

R and rpy2 are required only to use the plotting script.  A recent version of R (3.2+)
will be necessary to install rpy2.  A good way to install the latest version of R on
Ubuntu (and other Debian-based distributions) is to add the CRAN repository to
/etc/apt/sources.list.  Then the latest release of R can be installed with apt-get.
The following commands will add the CRAN repository and install R and rpy2.

The commands can be executed while a Python 3 virtual environment is active.  It is only
important that the virtual environment be active in the last line.

  ```
  (venv_hominid)$ sudo sh -c 'echo "deb http://cran.rstudio.com/bin/linux/ubuntu trusty/" >> /etc/apt/sources.list'
  (venv_hominid)$ gpg --keyserver keyserver.ubuntu.com --recv-key E084DAB9
  (venv_hominid)$ gpg -a --export E084DAB9 | sudo apt-key add -
  (venv_hominid)$ sudo apt-get install r-base r-base-dev
  (venv_hominid)$ sudo pip install rpy2
  ```

