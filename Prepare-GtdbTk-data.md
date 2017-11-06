* Prepare MSA
We are using the gtdb_concatenated.faa file from the gtdb tree creation command.
We are only keeping the NCBI genomes from this Fasta file:  
`grep -E '>RS|>GB' -A1 --no-group-separator bac120_trimmed/gtdb_concatenated.faa > processed/ncbi_genomes_concatenated.faa`
* We get the genome ids from the ncbi_genomes_concatenated.faa and rerun a tree with those genomes but without any trimming:  
`grep ">" ncbi_genomes_concatenated.faa > list_genomes.txt`  
`gtdb -t 20 tree create --genome_batchfile list_genomes.txt --marker_set_ids 1 --guaranteed_batchfile list_genomes.txt --no_tree --min_perc_taxa -1 --min_rep_perc_aa -1 --min_perc_aa -1 --output bac120_notrim/ --consensus -1`
* Once we have the new gtdb msa without any trimming we can start trimming it  
python GtdbTK/scripts/trim_msa.py --msa bac120_notrim/gtdb_concatenated.faa --marker_list bac120_trimmed/gtdb_markers_info.tsv --taxonomy_file gtdb_taxonomy_20171102.tsv --metadata_file gtdb_metadata_20171102.tsv  --output processed --mask bac120_trimmed/gtdb_mask.txt
* We trim the tree to conly keep NCBI genomes  
genetreetk prune --tree ../bac120_uba_revised_20170607/gtdb_phylogeny.wag_gamma.tree -t list_genomes.txt --output pruned_tree.tree


