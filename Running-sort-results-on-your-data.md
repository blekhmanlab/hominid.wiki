## Running sort_results.py on your data

### What does sort_results.py do?

Once you have run hominid.py and stability_selection.py, you've
found the SNPs that are significantly correlated with the microbiome
abundances, and the taxa (or other covariates) that
are associated with those SNPs.

To make graphing of those associated taxa's abundances easier
(e.g., to make a boxplot of the transformed abundances
for the three different SNP alleles, e.g., figure 1c from the Hominid paper)
use sort_results.py to pull out the (transformed) abundances
of those taxa.

sort_results.py runs on a single processor.

### sort_results.py command-line arguments

Command-line arguments 1 through 6 are all required and are expected in this 
order.

1. the output file from stability_selection.py
2. the input OTU/taxon table that was used as input to hominid.py and 
   stability_selection.py
3. transformation of the input abundance data.  Use the same value as in 
   hominid.py and stability_selection.py
4. cutoff for *R<sup>2</sup>*:  sort_results.py will print out results for SNPs 
   whose *R<sup>2</sup>* is greater than the cutoff.
5. cutoff for the stability score.  sort_results.py prints out results 
   for the taxa whose stability score are greater than or equal to the cutoff.
6. SNP count: print out results for this many SNPs.
7. optionally print out extra columns from the stability_selection.py
   output.  If you want to retain the SNP annotation columns
   in the output of sort_results.py, include those columns with this
   optional command-line argument.
   For example, if you want to include
   the CHROM, POS, ID, REF, and ALT columns in the output,
   command-line argument 7 would be specified like this:

   ```
   --extra-columns=CHROM,POS,ID,REF,ALT
   ```

To see a sample sort_results.py command, see [test_sort_results.sh](https://github.com/blekhmanlab/hominid/blob/master/example/scripts/test_sort_results.sh)

### Output file format

The output file is in this format:

```
GENE_ID SNP_ID rsq_median
  stability_score OTU/taxon/covariate
        abundance       variant_allele_count    genotype        sample_id	[additional columns specified by "--extra-columns" command-line option]
[data row for sample A]
[data row for sample B]
[data row for sample C]
...
```

The values under the abundance column are the transformed abundances, 
not the abundances in the input OTU/taxon table.
