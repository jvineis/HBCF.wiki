# Haplotype Based Conversion Finder "HBCF" 
There are many individual scripts that are used for various aspects of working with the Adineta vaga genome and transcriptome libraries created by [David Mark-Welch](http://www.mbl.edu/jbpc/staff/dmarkwelch/) and [others](http://www.genoscope.cns.fr/adineta/).  This wiki is designed to guide you though the many details of each script in the hopes that one might be able to assess various aspects of the A.vaga genome including the identification of potential gene conversion events, assessment of allele pairs, calculation of SNP density, and intron boundaries.  

### Detecting New Allele Pairs
The purpose of thsese scripts is to identify the number of SNPs that are found among allele pairs and is calculated independently for each scaffold in the Adineta vaga genome.  The purpose of this wiki is to record the steps used to calculated the frequency of consecutive genes that have zero SNPs in the genome.  Stretches of genes within the genome that do not have any SNPs may be evidence of a recent gene conversion event.  We are interested to see how many times we observe a single gene with zero SNPs compared to multiple consecutive genes with zero SNPs.  

### STEP 1 - collect scaffolds that are greater than 10kb
I used a couple of scripts to do this.  The first step was to calculate the length of each scaffold in the A.vaga genome using  [mu-contig_length_report.py](https://github.com/jvineis/my_sequence_utilities/blob/master/mu-contig_length_report.py).  Then use the list to create a numerical list of scaffold numbers that are greater than 10kbp, lets call it **scaffold_id_list.txt**.  After this step you should have a single column list that can be used to extract individual scaffolds from the genome using
[mu-export_contig_by_defline_id.py](https://github.com/jvineis/my_sequence_utilities/blob/master/mu-export_contig_by_defline_id.py) something like this when run on the MBL servers 

    for i in `cat scaffold_id_list.txt`; do mu-export_contig_by_defline_id.py /groups/rotifer/Avgenome/Genoscope/v2/Joes_Adineta_vaga_v2.0.scaffolds.fa 'scaffold_'$i'_'; done

### STEP 2 - generate a contigs.db to collect information about the fine details of genes on the scaffold.  
I use anvio to do this since I will likely want to visualize things downstream. If you would like to do it another way, please let me know and we can work it out together like peaceful creatures.  You will first need to install [ANVIO](http://merenlab.org/software/anvio/).  Here is the [git](https://github.com/merenlab/anvio).  Assuming that you have a working version of anvio on your system, you can create the database that will hold all the awesome information for each of your scaffolds like this.

    anvi-gen-contigs-db -f scaffold.fa -L 25 -o scaffold_contigs.db --skip-mindful-splitting

or run it for your whole collection of scaffolds like this

    for i in 'cat scaffold_id_list.txt`; do anvi-gen-contigs.db -f 'scaffold_'$i'_.fa' -L 25 -o 'scaffold_'$i'_contigs.db' --skip-mindful-splitting; done

### STEP 3 output a table of basic information about each of the scaffolds

    for i in `cat scaffold_id_list.txt`; do anvi-export-table 'scaffold_'$i'_contigs.db' --table splits_basic_info -o 'scaffold_'$i'basic.txt'

### STEP 4  Make a small file containing the genes start and stop for each scaffold.

    [HBCF-genome_filter.py](https://github.com/jvineis/HBCF/blob/master/HBCF-genome-filter.py)

generates a txt file for a scaffold, so you can run it for each of your scaffolds of interest.  I also made the script so that you can select a region of the genome to explore.  I run the script like this to get the full gene list for each scaffold like this.

    for i in `cat scaffold_id_list.txt`; do HBCF-genome_filter.py 'av'$i; done

### STEP 5  Add the gene information to the basic table. 
First you need a list of the genes in your scaffold and you can make one from the output file produced by [HBCF-genome_filter.py](https://github.com/jvineis/HBCF/blob/master/HBCF-genome-filter.py) like this

    cut -f 1 "scaffold_name"_gene_position_list.txt > "scaffold_name"_GENE_list.txt

Then add the information to the basic table with [HBCF-anvio_add_to_basic_info.py](https://github.com/jvineis/HBCF/blob/master/HBCF-anvio_add_to_basic_info_table.py)

    for i in `cat scaffold_id_list.txt`; do python ~/scripts/HBCF-anvio_add_to_basic_info_table.py 'scaffold_'$i'basic.txt' 'av'$i'_gene_position_list.txt' 'scaffold_'$i'_genes_per_split.txt'; done


### STEP 6 

Then you can run the [HBCF-anvio_assign_variant_positions.py](https://github.com/jvineis/HBCF/blob/master/HBCF-anvio_assign_variant_positions.py) like this (if you don't need to change the source of the snp_positions table) check 
[HBCF-anvio_assign_variant_positions.py](https://github.com/jvineis/HBCF/blob/master/HBCF-anvio_assign_variant_positions.py) -h for more on this.

    for i in `cat av1_GENE_list.txt`; do python ~/scripts/HBCF-anvio_assign_variant_positions.py scaffold_1_genes_per_split.txt $i; done
    python ~/scripts/HBCF-anvio_assign_variant_positions.py scaffold_1_genes_per_split.txt intron
    cat *snps_per_split.txt intron_snps_per_split.txt | sort > Scaffold_1_introns_and_snps.txt
    
   


    

    

 