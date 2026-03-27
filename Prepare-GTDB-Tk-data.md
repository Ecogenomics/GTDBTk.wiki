# 1 - Prepare FastANI database
* Get all genomes used to generate Archaeal and Bacterial tree:    
> cat data_from_db/gtdb_bac_taxonomy.tsv |awk '{print $1}' > raw_genomes.lst    
> cat data_from_db/gtdb_arc_taxonomy.tsv |awk '{print $1}' >> raw_genomes.lst
* Pull the fna files of those genomes in a folder:    
> gtdb genomes pull --batchfile raw_genomes.lst --genomic --output skani/      
## Prepare genome_paths.tsv
Copy the `create_genome_paths.sh` script from the scripts folder to the fastani folder ( above database/) and run it
## generate skani_db
From R232, we will not provide the genome reps with GTDB-Tk as its becoming to large, we will generate a skani sketch database instead.
using skani v0.3.1
`python Tk-Interpreter/scripts/generate_skani_sketchdb.py -i data_for_gtdb_website/R232_website/create_gtdbtk_package/release232/skani/gtdb_genomes_reps_r232/ -o data_for_gtdb_website/R232_website/create_gtdbtk_package/release232/skani/sketches/ --cpus 90`

# 2- Prepare untrimmed MSA
GTDB-Tk also need to untrimmed version of each MSA:
> gtdb tree create --no_trim --no_tree --genome_batchfile raw_bacterial.lst --guaranteed_batchfile raw_bacterial.lst --output bacterial_msa --marker_set_ids 1 --classic_header  
> gtdb tree create --no_trim --no_tree --genome_batchfile raw_archaeal.lst --guaranteed_batchfile raw_archaeal.lst --output archaeal_msa --marker_set_ids 19 --classic_header
* Copy new msa files to GTDB-Tk package
> cp bacterial_msa/gtdb_concatenated.faa gtdbtk_package/msa/gtdb_r<#>_bac120.faa    
> cp archaeal_msa/gtdb_concatenated.faa gtdbtk_package/msa/gtdb_r<#>_ar53.faa
 
# 3- Copy the masks to the GTDB-Tk package
Get the original masks from the original run from 
`/srv/projects/gtdb/release207/bacteria/pre_curation/bac120/20211110/msa/gtdb_r207_bac120_mask.txt
`
# 3 - Create Metadata document

We are using the original trees ( before being imported in ARB) as the reference trees. ARB rounds up the branch length of the tree from 6 to 4 decimals.  
* Decorated the rooted tree with the taxonomy:  
`phylorank decorate gtdb_r207_bac120.rooted.fullids.tree ../../taxonomy/bac120_taxonomy_r207_reps.tsv gtdb_r207_bac120_decorated_fullids.tree --skip_rd_refine`  
**TODO**: convert the original tree (Arc and bac) from canonical ids to full ids.  
`phylorank outliers gtdb_r207_bac120_decorated_fullids.tree ../../taxonomy/bac120_taxonomy_r207_reps.tsv phylorank_outliers --skip_mpld3`
* Get the 2 dictionaries from outliers command and paste them in the metadata.txt file
* Edit version variable

# 4 - Create pplacer Package:
[[pplacer_package]]

# 5 - Run Hatchet to split the tree
`conda activate hatchet-0.0.2
hatchet hatchet_wf -d bac -t ../phylorank/gtdb_r220_bac120.decorated.fullids.tree --msa bac120_msa_r220.faa --tax ../../taxonomy_files_reps/bac120_taxonomy_r220_reps.tsv -o split/ --red_file ../phylorank/phylorank_outliers_bac120/gtdb_r220_bac120.decorated.fullids.node_rd.tsv --original_log gtdb_r220_bac120_fasttree.log --metadata ../../metadata_files/bac120_metadata_r220.tsv`

Copy the output directory to the GTDB-Tk package _high_level/gtdbtk_package_backbone.refpkg/_, _high_level/high_red_value.tsv_ ,
_species_level/gtdbtk.package.\*.refpkg/_ , _species_level/red_value_\*.tsv_, _species_level/tree_mapping.tsv_



# Prepare gtdb_radii file
> `cat sp_clusters.tsv | awk 'BEGIN {FS="\t"}; {printf ("%s\t%s\t%s\n", $2, $1, $4)}' > gtdb_radii.tsv`


## Misc commands
rename versions 
find . -type l -name 'ar*' -exec rename 's/86/86.1/' {} \;

