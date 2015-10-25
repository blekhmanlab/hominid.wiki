## Set up a Python virtual environment with mpi4py on Mesabi ##

These are instructions for setting up an Anaconda virtual environment on Mesabi to run lime.  This is one way to do it.  There may be better ways.

The overall procedure is to download and install a minimal but complete Python 2 distribution called 'miniconda'.  Then use miniconda to create a full Anaconda virtual environment.  The mpi4py package must be built using pip inside the virtual environment.  Once the virtual environment is in place it can be used to run lime.  This method is preferable to loading MSI Python modules because the user has more control over the package installation process.

1. Log in to Mesabi and unload any previously loaded python module.  This is probably not strictly necessary.
 ```
    [~] % module unload python/x.y.z
 ```

2. Download and install miniconda (that is a capitol 'o' not zero on the wget command line).  
 ```
    [~] % wget http://repo.continuum.io/miniconda/Miniconda-latest-Linux-x86_64.sh -O miniconda.sh

    [~] % chmod u+x miniconda.sh

    [~] % ./miniconda.sh
 ```
  - You will be asked to accept the license as part of the installation process.

  - Accept the default installation directory unless you have good reason not to.

  - I choose 'no' when the installer asks if it should modify the PATH in my .bashrc.  

 ```
    [~] % export PATH=~/miniconda/bin:$PATH
 ```

  - Adding the miniconda bin directory to the path is helpful during this setup process but it will not be necessary to use the miniconda distribution or the virtual environment in the future.

3. Update the conda package manager.
 ```
    [~] % conda update conda
 ```

4. Create a new virtual environment to run lime and related scripts.  The new virtual environment will be installed in the ~/miniconda/envs directory.  I have named it 'venv210' but it could be called almost anything.
 ```
    [~] % conda create -n venv210 anaconda
 ```

5. Activate the virtual environment and update pip, numpy, pandas and scipy.  You can activate the virtual environment with `source activate venv210`.  I prefer to specify the path to the activate script in case there are other virtual environment managers.  Once the virtual environment is activated '(venv210)' will be prepended to the command prompt.
 ```
    [~] % source miniconda/bin/activate venv210

    (venv210) [~] % conda update pip numpy pandas scipy
 ```
6. Install mpi4py and scikits.bootstrap.  These packages are not available through conda so use pip.
 ```
    (venv210) [~] % module load impi

    (venv210) [~] % pip install mpi4py scikits.bootstrap
 ```
7. Deactivate the virtual environment.  Not strictly necessary unless you want to use a different Python distribution in this terminal session.

 ```
    (venv210) [~] source deactivate
 ```
8. Activate the virtual environment and load the impi module in a PBS job script with the following lines.
 ```
    source miniconda/bin/activate venv210

    module load impi
 ```
   It is not necessary to deactivate the virtual environment in a PBS job script.
