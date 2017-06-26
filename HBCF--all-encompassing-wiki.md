# Haplotype Based Conversion Finder "HBCF" 
There are many individual scripts that are used for various aspects of working with the Adineta vaga genome and transcriptome libraries created by [David Mark-Welch](http://www.mbl.edu/jbpc/staff/dmarkwelch/) and [others](http://www.genoscope.cns.fr/adineta/).  This wiki is designed to guide you though the many details of each script in the hopes that one might be able to assess various aspects of the A.vaga genome including the identification of potential gene conversion events, assessment of allele pairs, calculation of SNP density, and intron boundaries.  

## Detecting Allele Pairs
This set of scripts was born from the identification of many genes that did not have an identified allele pair.  We detect new allele paris by taking each gene that doesn't have a known pair and creating a fasta file for the genome sequence of the gene.  Then we BLAST this gene sequence to the entire A.vaga genome. The BLAST report is filtered in a way that new alleles are identified.  The positions of new alleles in the genome (+ 200bp of flanking sequence) and the peptide of the matching gene are used to call identify orfs using genewise.  The cds output from genewise is aligned to the cds of the matching allele to generate a list of variable positions between the two alleles.  This list can be appended to the list of variable positions that I created originally for the known alleles (link to this file).

### Step 1 - extract individual genes
We begin with a script to identify the genes that don't have an identified allele in either the pairs.alleles or pairs.ohnologues files (I need to create a link to where these files are located) and exports a fasta file for the gene.  It works on an individual scaffolds of the Adineta vaga genome (need a link here) and will output all the fasta files for unpaired genes. [HBCF-gene_and_pair_mining.py](https://github.com/jvineis/HBCF/blob/master/HBCF-gene_and_pair_mining.py)
### Step 2 - BLAST the genes to the A.vaga genome
Make a list of the individual fasta files that are produced from step 1. This is a single column text file of the fasta file names - call the file GENES.txt 
Run a standard BLAST command for each of the fasta files in the list - something like this
**for i in `cat GENES.txt`; do blastn -db /groups/rotifer/Avgenome/Genoscope/v2/Adineta_vaga_v2.0.scaffolds.fa -query $i -outfmt 10 -perc_identity 70 -out $i'.blastout'; done**



