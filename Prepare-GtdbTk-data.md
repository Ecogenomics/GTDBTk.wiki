* Prepare MSA
We are using the gtdb_concatenated.faa file from the gtdb tree creation command.
We are only keeping the NCBI genomes from this Fasta file:
 `grep -E '>RS|>GB' -A1 --no-group-separator bac120_uba_revised_20170607/gtdb_concatenated.faa > processed/ncbi_genomes_concatenated.faa`

