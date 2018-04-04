* Prepare MSA
We are using the gtdb_concatenated.faa file from the gtdb tree creation command.
We are only keeping the NCBI genomes from this Fasta file:  
`grep -E '>RS|>GB' -A1 --no-group-separator bac120_trimmed/gtdb_concatenated.faa > processed/ncbi_genomes_concatenated.faa`
* We get the genome ids from the ncbi_genomes_concatenated.faa and rerun a tree with those genomes but without any trimming:  
`grep ">" ncbi_genomes_concatenated.faa > list_genomes.txt`  
`gtdb -t 20 tree create --genome_batchfile list_genomes.txt --marker_set_ids 1 --guaranteed_batchfile list_genomes.txt --no_tree --min_perc_taxa -1 --min_rep_perc_aa -1 --min_perc_aa -1 --output bac120_notrim/ --consensus -1`
* Once we have the new gtdb msa without any trimming we can start trimming it  
`python GtdbTK/scripts/trim_msa.py --msa bac120_notrim/gtdb_concatenated.faa --marker_list bac120_trimmed/gtdb_markers_info.tsv --taxonomy_file gtdb_taxonomy_20171102.tsv --metadata_file gtdb_metadata_20171102.tsv  --output processed --mask bac120_trimmed/gtdb_mask.txt`
We are only keeping the NCBI genomes from the trimmed MSA file :  
`grep ">" processed/trimmed_sequences.faa > processed/trimmeds_list_genomes.txt`
* We remove the taxonome from the boostrapped tree  
` genometreetk strip gtdb.reviewed.decorated.bootstrap.tree gtdb.reviewed.stripped.bootstrap.tree`
* We trim the tree to only keep NCBI genomes  
`genetreetk prune --tree gtdb.reviewed.stripped.bootstrap.tree -t trimmed_list_genomes.txt --output pruned_tree.tree`
* We fit the new pruned tree to the trimmed MSA file  
`FastTreeMP -nome -mllen -intree pruned_tree.tree -log log_fitting.log < trimmed_sequences.fa > fitted_tree.tree`
* We decorate the pruned tree with phylorank  
`phylorank decorate fitted_tree.tree gtdb_taxonomy_20171108.tsv deco_fitted.tree`
* We calculate the dictionary of RED value used for GtdbTk  
phylorank outliers deco_fitted.tree ../gtdb_taxonomy_20171108.tsv outliers_2min_children  
**{"phylum":0.305405949512,"class":0.459651489695,"order":0.63568945839,"family":0.777457279798,"genus":0.9300000}**  
* Remove spaces from deco_fitted.tree



* Creation of Pplacer package:  
taxit create -l gtdbtk.refpkg -P gtdbtk.refpkg --aln-fasta <msa_file> --tree-stats <fasttree_log_file> --tree-file <tree_file>





