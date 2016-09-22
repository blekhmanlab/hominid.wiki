# Required Python packages
Hominid is a Python 2.7/3.5 MPI program, intended to run on a cluster, but it will run anywhere with a working MPI implementation and mpi4py installed.

These packages are needed:

 - mpi4py (version 2.0 or greater)
 - numpy
 - pandas
 - SciPy
 - scikit-learn
 - scikits.bootstrap

The optional plotting script included in the repository requires R 3.2+ and rpy2.

# Computer requirements
hominid is a multiprocess program that benefits from multiple cores and multiple processors.  It can run on any hardware that supports mpi4py, from laptops to clusters.
