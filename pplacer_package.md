# Generate pplacer packages

Pplacer package are created by using the official tree and the official trimmed msa.    

## Ar53
Get the rooted full ids tree generated previously:

`cp ../phylorank/gtdb_r226_ar53.rooted.fullids.tree .`

Strip taxonomy and bootstrap from it:
* `conda activate genometreetk-0.1.8`
* `genometreetk strip gtdb_<release>_bac_no_dummy.tree bac120_<release>_stripped.tree`   
* `genometreetk strip gtdb_<release>_ar_no_dummy.tree ar53_<release>_stripped.tree`


Run FastTree to generate the fitting log file:
`FastTreeMP -wag -nome -mllen -intree ar53_r226_stripped.tree -log fitting_ar53/fitting_stats.log < ar53_msa_r226.faa > fitting_ar53/ar53_r226_fitted.tree`

* Unroot the tree
`hatchet unroot --input_tree gtdb_r207_bac120_decorated_fullids.tree --output_tree gtdb_r207_bac120_decorated_unrooted.tree`  
* Remove spaces from gtdb_r207_bac120_decorated_unrooted.tree ( using `vim`)
* Generate pkg folder:
`conda activate taxtastic-0.9.0`   
`taxit create -l gtdbtk.refpkg -P gtdbtk.refpkg --aln-fasta <msa_file> --tree-stats <fasttree_log_file> --tree-file <decorated_unrooted.tree> `
* Copy the pplacer package in GTDB-Tk data folder

