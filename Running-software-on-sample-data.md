## Running the Hominid pipeline on sample data

To ascertain whether the software is working properly, 
run the programs on a small sample dataset
where the input files are already in the correct format.

1. Download the python programs, test scripts, and sample data from
   [here](https://github.com/blekhmanlab/hominid/archive/master.zip).  Or click 
   the "Download ZIP" button at the 
   [hominid website](https://github.com/blekhmanlab/hominid).  

2. Unpack the zip file:

   ```
   unzip hominid-master.zip
   ```

 * The Python programs are in directory `hominid-master/hominid`.
 * The test scripts are in directory `hominid-master/example/scripts`.  
 * The input data files are in directory `hominid-master/example/data`.

3. Set up the Python virtual environment.  Instructions are 
   [here](https://github.com/blekhmanlab/hominid/wiki/Set-up-a-virtualenv-on-Linux).

4. Start the virtual environment:

   ```
   source ~/miniconda2/bin/activate venv_hominid
   ```

5. Run Hominid on the sample data:

   Change directory to the `example/scripts` directory and run `test_hominid.sh`.

   ```
   cd hominid-master/example/scripts
   ./test_hominid.sh
   ```

 * In `test_hominid.sh`, the option `-n 3` to the function `mpirun` 
   specifies 3 processors/threads to run on.  Change this if you want to run
   on a different number of processors.   You need to specify
   at least 2 processors.
 * Output is written to `hominid-master/example/hominid_example_output.rvcf`.
 * Many lines will be printed to `stderr` so you can watch hominid's progress.
   
6. Run Hominid on the sample data, with permuted sample IDs:

   ```
   ./test_hominid_permute.sh
   ```

 * Output is written to `hominid-master/example/hominid_example_output_permute.rvcf`.

7. Run stability selection to find associated OTUs/taxa/covariates.

   ```
   ./test_stability_selection.sh
   ```

 * Output is written to 
   `hominid-master/example/stability_selection_example_output.rvcf`.

8. Combine the Lasso regression results with the microbiome abundances:

   ```
   ./test_sort_results.sh
   ```

 * Output is written to `hominid-master/example/sort_results_example_output`.
