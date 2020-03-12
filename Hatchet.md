Hatchet is a tool used to split the GTDB-Tk redfrence tree into smaller substree to reduce the memory foot print of the tool.

**Hatchet is an internal tool and may break outside of ACE.**

# Prune Reference Tree
This step reduce the number of genomes in the reference tree to one genome per rank of interest.

`hatchet pick --domain bac -r f --tree release89/pplacer/gtdb_r89_bac120.refpkg/bac120_r89_unroot.pplacer.tree --msa release89/pplacer/gtdb_r89_bac120.refpkg/bac120_msa_r89.faa --taxonomy release89/taxonomy/gtdb_taxonomy.tsv --red_file release89/mrca_red/gtdbtk_r89_bac120.tsv --output_dir output`

`hatchet pick` is generating a shell script 'pick_one_genome.sh' calling different third party tools.

Once the pruned tree is generated we need to recreate the red file with the remaining nodes.

`hatchet red --raw_tree ../release89/pplacer/gtdb_r89_bac120.refpkg/bac120_r89_unroot.pplacer.tree --pruned_tree gtdb_pruned.tree --red_file ../release89/mrca_red/gtdbtk_r89_bac120.tsv --output new_red_file.tsv`


# Generate Lower rank reference subtrees




