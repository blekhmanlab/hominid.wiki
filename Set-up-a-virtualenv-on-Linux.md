## Set up a Python virtual environment on a Linux computer ##

Here are instructions on how to set up a Python virtual environment to run 
the suite of programs that perform Lasso regression between host SNPs and the 
microbiome.  This is one way to do it; there may be better ways.

The instructions, below, are for a computer with x86\_64 architecture
running Ubuntu and were tested on Ubuntu 14.04.4 LTS. 

The overall procedure is to download and install a minimal but complete 
Python 2 distribution called miniconda.  Then use miniconda to 
create a full Anaconda virtual environment.  The mpi4py package must be 
built using pip inside the virtual environment.  Once the virtual 
environment is in place it can be used to run the Lasso programs.


### A. Install a message passing interface (MPI) and R ###

  ```
  $ sudo apt-get update
  $ sudo apt-get install mpi-default-dev openmpi-bin
  $ sudo apt-get install r-base r-base-dev
  ```

### B. Create a python virtual environment (virtualenv) ###

1. Download and install miniconda. 
(That is a capitol 'O' not zero on the wget command line.)

	```bash
	$ wget http://repo.continuum.io/miniconda/Miniconda-latest-Linux-x86_64.sh -O miniconda.sh
	$ chmod u+x miniconda.sh
	$ ./miniconda.sh
	```

  * You will be asked to accept the license as part of the installation process.

  * Accept the default installation directory unless you have good reason 
    not to.  The default directory is `~/miniconda2`.

  * The installer will ask if you want to modify your `PATH` in `.bashrc`.
    You can choose yes or no, but if you choose no, remember that you
    will need to use full pathnames in subsequent steps.

  * Adding `~/miniconda2/bin` directory to the `PATH` is helpful during 
    this setup process, but it will not be necessary to use the miniconda
    distribution in the future.

    ```
    $ export PATH=~/miniconda2/bin:$PATH
    ```

2. Update the conda package manager.

   ```
   $ conda update conda
   ```

   You may need to close and reopen
   the terminal window for the changes to take effect.  If so,
   you'll probably need to rerun:
   
   ```
   $ export PATH=~/miniconda2/bin:$PATH
   ``` 

3. Create a new virtual environment to run `lime.py`, 
   `stability_selection.py`, and `sort_results.py`. The 
   new virtual environment will be installed in the `~/miniconda2/envs`
   directory. I have named the virtual environment 
   `venv_lime` but it could be called almost anything.

   ```
   $ conda create -n venv_lime anaconda
   ```

4. Activate the virtual environment and update pip, numpy, pandas and 
   scipy. You can activate the virtual environment with `source activate 
   venv_lime`. I prefer to specify the full path in case 
   there are other virtual environment managers. Once the virtual 
   environment is activated `(venv_lime)` will be prepended to the command
   prompt.

   ```
   $ source ~/miniconda2/bin/activate venv_lime
   (venv_lime)$ conda update pip numpy pandas scipy
   ```

5. Install mpi4py and scikits.bootstrap. These packages are not available 
   through conda, so use pip.

   ```
   (venv_lime)$ pip install mpi4py scikits.bootstrap
   ```

6. Deactivate the virtual environment. Not strictly necessary unless 
   you want to use a different Python distribution in this terminal session.

   ```
   (venv_lime)$ source deactivate
   ```

7. Activate the virtual environment before running any of the Lasso 
   software (`lime.py`, `stability_selection.py`, or `sort_results.py`):

   ```
   source ~/miniconda2/bin/activate venv_lime

   ```
