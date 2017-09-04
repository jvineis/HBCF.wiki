# Haplotype Based Conversion Finder "HBCF" 
There are many individual scripts that are used for various aspects of working with the Adineta vaga genome and transcriptome libraries created by [David Mark-Welch](http://www.mbl.edu/jbpc/staff/dmarkwelch/) and [[The Adineta consortium](http://www.genoscope.cns.fr/adineta/).  This wiki is designed to guide you though the many details of each script in the hopes that one might be able to assess various aspects of the A.vaga genome including the identification of potential gene conversion events, assessment of allele pairs, calculation of SNP density, and intron boundaries.  

## Detecting New Allele Pairs
This set of scripts was born from the identification of many genes that did not have an identified allele pair.  We detect new allele paris by taking each gene that doesn't have a known pair and creating a fasta file for the genome sequence of the gene.  Then we BLAST this gene sequence to the entire A.vaga genome. The BLAST report is filtered in a way that new alleles are identified.  The positions of new alleles in the genome (+ 200bp of flanking sequence) and the peptide of the matching gene are used to call identify orfs using genewise.  The cds output from genewise is aligned to the cds of the matching allele to generate a list of variable positions between the two alleles.  This list can be appended to the list of variable positions that I created originally for the known alleles (link to this file).

### Step 1 - extract individual genes
We begin with [HBCF-gene_and_pair_mining.py](https://github.com/jvineis/HBCF/blob/master/HBCF-gene_and_pair_mining.py) to identify the genes that don't have an identified allele in either the pairs.alleles or pairs.ohnologues files (I need to create a link to where these files are located) and exports a fasta file for the gene.  It works on an individual scaffolds of the Adineta vaga genome (need a link here) and will output all the fasta files for unpaired genes. 
I usually make a list of integers from 1-100... called SCAFFOLD_NUMBERS.txt
and run the command like this

    for i in `cat SCAFFOLD_NUMBERS.txt`; do HBCF-gene_and_pair_mining.py $i; done

### Step 2 - BLAST the genes to the A.vaga genome
Make a list of the individual fasta files that are produced from step 1. This is a single column text file of the fasta file names - call the file GENES.txt 
Run a standard BLAST command for each of the fasta files in the list - something like this
   
    for i in `cat GENES.txt`; do blastn -db /groups/rotifer/Avgenome/Genoscope/v2/Adineta_vaga_v2.0.scaffolds.fa -query $i -outfmt 10 -perc_identity 70 -out $i'.blastout'; done

then I concatenate all of the BAST files into a single file like this 

    cat *.blastout > BLAST_ALL_SCAFFOLDS_ABOVE_10kb.txt

### Step 3 - Filter the BLAST output into new ALLELES and OHNOLOGUES.
Now that we have our hits to the genome, we need to assign a new gene name to the good hits indicating whether or not there was an existing gene call at the position already and whether the gene is a potential allele or ohnologue.  
[HBCF-filter_blast_for_pair_correcting_test.py](https://github.com/jvineis/HBCF/blob/master/HBCF-filter_blast_for_pair_correcting_test.py) will do this for us.  The output consists of four separate files, two of them are allele files which contains hits that are at least 90% of the length and 93% identity of the unpaired gene ALLELES_NEW_GENES.txt and ALLELS_EXISTING_GENES.txt.  **NEW** genes hit regions where no gene was previously identified and **EXISTING** genes hit regions with a minimum of 1 nt.  **NEW** genes are named with a 002 trailing three numbers. **EXISTING** genes are named with a 501 trailing three numbers.  
The other two files are OHNO files with the same **NEW** and **EXISTING** convention containing hits that are less than 93% identity but greater than 75% identity and 90% of length.  The length and identity thresholds for alleleic and ohnologue assignment are manipulated by the -ohno-idnet, -allelic-ident, and -length flags in [HBCF-filter_blast_for_pair_correcting.py](https://github.com/jvineis/HBCF/blob/master/HBCF-filter_blast_for_pair_correcting_test.py)
Here is an example of how to run this script.

    python ~/scripts/HBCF-filter_blast_for_pair_correcting.py BLAST_table OUTPUT_DIR -ohno_ident 75 -allelic_ident 90 -length 0.75 

Finish this step with a little unix magic and editing.

    

### Step 4 - "OPTIONAL" - Divide the quality BLAST hits into likely Alleles and Ohnologues
Run [HBCF-alleles_or_ohnologues.py](https://github.com/jvineis/HBCF/blob/master/HBCF-alleles_or_ohnologues.py) on each of the four outputs from [HBCF-filter_blast_for_pair_correcting_test.py](https://github.com/jvineis/HBCF/blob/master/HBCF-filter_blast_for_pair_correcting_test.py) specifying **--number_of_hits 2** when evaluating the Ohnologues. 


### Step 5 - Collect the fasta file for each of the new genes in ALLELES_EXISTING_GENES.txt and ALLELES_NEW_GENES.txt
[HBCF-get_fasta_for_new_alleles.py](https://github.com/jvineis/HBCF/blob/master/HBCF-get_fasta_for_new_alleles.py) will create a fasta file for nucleotide sequence found to match the unpaired gene and a fasta file for the peptide sequence of the unpaired gene (its used later in the genewise step).  You need four directories to keep things clean and orderly.

    mkdir ALLELES_EXISTING_NUC ALLELES_EXISTING_PEP ALLELES_NEW_NUC ALLELES_NEW_PEP 

Then run the script like this for the new genes (allowing for 1Kbp of padding sequence if possible)

    python ~/scripts/HBCF-get_fasta_for_new_alleles.py ALLELES_NEW_GENES.txt 1000 -o_dna ALLELES_NEW_NUC -o_pep ALLELES_NEW_PEP/

    python ~/scripts/HBCF-get_fasta_for_new_alleles.py ALLELES_EXISTING_GENES.txt 1000 -o_dna ALLELES_EXISTING_NUC -o_pep ALLELES_EXISTING_PEP/

### I THIK THIS IS AN OLD STEP THAT WE DON"T NEED ANYMORE Step 6- Collect peptide sequences for each of the genes with potentially new alleles in the ALLELE_PAIRS.txt file for use in the genewise cds/peptide identification.  
first make a list of the headers for the sequences that you want to retrieve
    
    cut –f 1 –d “_” PAIRS_FASTA_FILES.txt | sort | uniq | sed ‘s/…$/001/g’ > PETIDES_TO_RETRIEVE.txt

Then use [mu-export_contig_by_defline_id.py](https://github.com/jvineis/my_sequence_utilities/blob/master/mu-export_contig_by_defline_id.py) to get the peptide sequence of each of the unpaired (newly paired) alleles.  I run the command from a directory that I create called PEP.  

    for i in `cat ../PEPTIDES_TO_RETRIEVE.txt`; do python ~/scripts/mu-export-contig-by-defline.py /groups/rotifer/Avgenome/Genoscope/v2/Adineta_vaga_v2.0.annot.pep.fa $i; done

I keep these peptide sequences in a separate directory here 

    /workspace/markwelchlab/Haplotype_Based_Conversion_Finder/GENE_AND_PAIR_MINING/NEW_ALLELES/PEP

### Step 7 - Create a bash script to run genewise 
[HBCF-create_bash_for_genewise.py](https://github.com/jvineis/HBCF/blob/master/HBCF-create_bash_for_genewise.py) 
will create a bash script that you can run to generate a genewise output. I keep the scripts and the output here

    /workspace/markwelchlab/Haplotype_Based_Conversion_Finder/GENE_AND_PAIR_MINING/NEW_ALLELES/GENEWISE

from the directory containing all of the bash scripts, you can run all the scripts in a loop like this

    for i in *.sh; do bash $i; done

### Step 8 - Create a fasta file containing the allele and new allele pair
[HBCF-new_allele_finder_cds_aligner.py](https://github.com/jvineis/HBCF/blob/master/HBCF-new_allele_finder_cds_aligner.py) is the script that creates the fasta file to run the cds pairwise alignment.  I store the alignments on the mbl server here

    /workspace/markwelchlab/Haplotype_Based_Conversion_Finder/GENE_AND_PAIR_MINING/NEW_ALLELES/CDS_ALIGNMENT

and you should choose a location to store the CDS fasta files as well. Otherwise things will get out of control messy.

### Step 9 - Align the files with muscle and report each position where there is a mismatch between the two cds sequences
[HBCF-align_and_report_new_alleles.py](https://github.com/jvineis/HBCF/blob/master/HBCF-align_and_report_new_alleles.py)
Then I concatenate the file named **MATCHING_PAIRS_SNPS.txt** with one that I previously created for all pairs detected by the A.vaga consortium and stored it in my consortium file on the MBL servers.

    /workspace/markwelchlab/Haplotype_Based_Conversion_Finder/JOES_CONSORTIUM_FILES

### Step 10 - Create a new table of genes
This table is a concatenated list of genes that were identified as "ALLELES_NEW_GENES" and "OHNO_NEW_GENES" with the '/groups/rotifer/Avgenome/Genoscope/v2/ConsortiumFiles/genes.all' file to create a new list of genes here '/workspace/markwelchlab/Haplotype_Based_Conversion_Finder/JOES_CONSORTIUM_FILES/genes.all' I needed to do a few unix steps to get there since I haven't bothered with a script for this yet.  Here are the steps for now.

    cut -f 1,2,3,4 /groups/rotifer/Avgenome/Genoscope/v2/ConsortiumFiles/genes.all > genes.all_consortium
    -Adding the ohnologue hits to the genes table is not necessary when looking at allele pairs/snps but may be important 
    when doing some accounting for the allele and ohnologue pairing.   
    cut -f 3,5,6 ../GENE_AND_PAIR_MINING/L75_A90_O70/OHNO_NEW_GENES.txt > info.ohno
    cut -f 4 ../GENE_AND_PAIR_MINING/L75_A90_O70/OHNO_NEW_GENES.txt | sed 's/scaffold_/av/g' > names.ohno
    paste names.ohno info.ohno > new_ohno

    cut -f 4 ../GENE_AND_PAIR_MINING/L75_A90_O70/ALLELES_NEW_GENES.txt | sed 's/scaffold_/av/g' > names.alleles
    cut -f 3,5,6 ../GENE_AND_PAIR_MINING/L75_A90_O70/ALLELES_NEW_GENES.txt > info.allele
    paste names.alleles info.allele > new_allele

    cat genes.all_consortium new_allele new_ohno > genes.all

    rm names* info* new* *consortium

Create new MATCHING_PAIRS_SNPS.txt, PAIRS_ONE_SNPS.txt, and PAIRS_TWO_SNPS.txt tables

    cat/workspace/markwelchlab/Haplotype_Based_Conversion_Finder/TEST_DIR/MATCHING_PAIRS_SNPS.txt/workspace/markwelchlab/Haplotype_Based_Conversion_Finder/GENE_AND_PAIR_MINING/L75_A90_O70/DNA_ALIGN/MATCHING_PAIRS_SNPS.txt > MATCHING_PAIRS_SNPS.txt

cat /workspace/markwelchlab/Haplotype_Based_Conversion_Finder/TEST_DIR/PAIRS_ONE_SNPS.txt /workspace/markwelchlab/Haplotype_Based_Conversion_Finder/GENE_AND_PAIR_MINING/L75_A90_O70/DNA_ALIGN/PAIRS_ONE_SNPS.txt > PAIRS_ONE_SNPS.txt

cat /workspace/markwelchlab/Haplotype_Based_Conversion_Finder/TEST_DIR/PAIRS_TWO_SNPS.txt /workspace/markwelchlab/Haplotype_Based_Conversion_Finder/GENE_AND_PAIR_MINING/L75_A90_O70/DNA_ALIGN/PAIRS_TWO_SNPS.txt > PAIRS_TWO_SNPS.txt

###Step 11 - Make a complete table of each gene, scaffold, start, stop, allele pair, allelic scaffold, start and stop 

    python ~/scripts/HBCF-combine_table_info.py -new_alleles ALLELES_NEW_GENES.txt -exist_alleles ALLELES_EXISTING_GENES.txt

The result of the script is a new table located in JOES_CONSORTIUM directory (or any directory that you desire) - called gene_pairs_with_scaffold_info.txt.  


    