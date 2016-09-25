## Running the Hominid pipeline on sample data

To ascertain whether the software is working properly, 
run the programs on a small sample dataset
where the input files are already in the correct format.

1. Set up a Python 3 virtual environment.  Instructions are 
   [here](https://github.com/blekhmanlab/hominid/wiki/Set-up-a-virtualenv-on-Linux).

2. Clone the git repository:

   ```
   $ git clone https://github.com/blekhmanlab/hominid.git
   ```

3. Activate the virtual environment.

   ```
   $ source activate venv_hominid
   ``` 

4. Change to the `hominid` directory created during the git clone process and install the hominid package:

   ```
   (venv_hominid)$ cd hominid
   (venv_hominid)$ pip install .
   ```
   Once the hominid package is installed the scripts can be executed from any directory by name:

   ```
   (venv_hominid)$ hominid
   (venv_hominid)$ hominid_stability_selection
   (venv_hominid)$ hominid_sort_results
   (venv_hominid)$ hominid_box_bar_plot
   ```

 * The Python programs are in directory `hominid/hominid`.
 * The test scripts are in directory `hominid/example/scripts`.  
 * The input data files are in directory `hominid/example/data`.

5. Run hominid on the sample data:

   Change directory to the `example/scripts` directory and run `test_hominid.sh`.

   ```
   (venv_hominid)$ cd example/scripts
   (venv_hominid)$ ./test_hominid.sh
   ```

 * In `test_hominid.sh`, the option `-n 3` to `mpirun` specifies that 3
   processes will be used. Change this if you want to use a different
   number of processes. Performance will be reduced if more processes are
   specified than available cores. A minimum of two processes must be specified.
 * Output is written to `hominid/example/hominid_example_output.rvcf`.
 * Many lines will be printed to `stderr` so you can watch hominid's progress.
   
6. Run hominid on the sample data, with permuted sample IDs:

   ```
   (venv_hominid)$ ./test_hominid_permute.sh
   ```

 * Output is written to `hominid/example/hominid_example_output_permute.rvcf`.

7. Run stability selection to find associated OTUs/taxa/covariates.

   ```
   (venv_hominid)$ ./test_stability_selection.sh
   ```

 * Output is written to 
   `hominid/example/stability_selection_example_output.rvcf`.

8. Combine the Lasso regression results with the microbiome abundances:

   ```
   (venv_hominid)$ ./test_sort_results.sh
   ```

 * Output is written to `hominid/example/sort_results_example_output`.
