## Haplotype Based Conversion Finder for working with Adineta vaga genome and transcriptome.
The repository contains a group of python scripts to detect gene conversion events that may occur between two A. vaga lines, experiments, libraries.
There are also scripts for detecting SNPs that could result from experimental manipulation etc.
Finally, there are a few other scripts that are useful for exploring the A.vaga genome

Here is a rundown of all thats going on with this project:

Summary of each of the HBCF scripts:

### HBCF-conversion-finder.py
Identifies potential gene conversion events in all samples.  Output is a txt file - 'CONVERSIONS.txt'
Run it like this

    python HBCF-conversion-finder.py


### HBCF-align-and-report-pairs.py
Creates alignments of each pair and a separate txt file for each alignment - 'PAIRS_ONE_SNPS.txt' and 'PAIRS_TWO_SNPS.txt'

### HBCF-Jaccard.py
Determines the presence/absence and calculates the jaccard index of expected SNPs for all pairwise comparisons. - 'EXPECTED_SNPS_JACCARD-1.txt' and 'EXPECTED_SNPS_JACCARD-2.txt'
Also creates a presence/absence for all expected alleles in each sample - 'EXPECTED_SNPS_DETECTED.txt'
The script is run like so:

    python HBCF-Jaccard.py 
    /workspace/markwelchlab/Haplotype_Based_Conversion_Finder/TEST_DIR/MAPPING_100_PERCENT/PAIRS_ONE/ 
    /workspace/markwelchlab/Haplotype_Based_Conversion_Finder/TEST_DIR/MAPPING_100_PERCENT/PAIRS_TWO/ 
    /workspace/markwelchlab/Haplotype_Based_Conversion_Finder/TEST_DIR/MAPPING_100_PERCENT/

### HBCF-variant-stats.py
creates a table of tabulated information for each sample. The list includes a count for following variables.
variants not in alignment, variants in alignment, not in alignment SNV, not in alignment Homozygous, not in alignment MVNV, not in alignment Deletion, not in alignment Insertion, unique SNP not in reference
"NON-CONVERSION-Better-SNP-count.txt"

Also creates a file for each sample in the output directory called "SAMPLE_NAME_T0_clean_snps.txt" that contains SNP ids not found in the T0 or in the pairs file that are covered above 20X with a min minor allele count of 5.

The script is run like so:

    python HBCF-variant-stats.py /path/to/pairs_one/variants/ /path/to/pairs_two/variants/ path/to/output

### HBCF-expected-SNP-count.py
takes the input from samtools depth

    samtools depth Av11.bam Av12.bam Av13.bam Av31.bam Av32.bam Av33.bam Av34.bam Av35.bam Av36.bam AvT0.bam AvC1.bam 
    AvC3.bam > ../PAIRS_TWO_COVERAGE.txt (same for PAIRS_ONE)

and returns the coverage count for allelic snps as three files with three columns called 'ALLELIC_SNPS_WITH_HIGH_COV_(10X),(20X),(30X).txt'.  Column 1 is the sample name, column 2 is the number of allelic snps, column 3 is the number of non-allelic snps

### HBCF-non-allelic-SNP.py
We ran this at 90 length and 97% identity as well as 100% of length and 97% identity.

What we are trying to do here is filter out all the SNPs that are just background and return the SNPs that potentially result from the experimental desiccation or the bottleneck and found outside the expected "allelic" SNPs.
The problem is that many of the SNPs are just not called by the CLC variant caller and so we need to be vigilant about the SNPs that we call.  The method right now looks for SNPs that occur in the sample SNP table and returns it as a potential experimentally induced SNP if it is not found in any of the controls "T0", "AvC1", AvC3".  The script also checks to see that the coverage in the control at the position where the SNP was detected in the experimental sample is at least above some value that is defined by the user.

We need two different files to do this:
1. The variant table exported from clc.. The raw table needs a name change because it is long and unwieldy.  Each sample is changed to "sample"_mapping.txt
   
     for i in `cat SAMPLES.txt `; do sed -i 's/ mapping//g' $i'_variant.txt'; done

2.  The BAM files..The raw table needs a name change because it is long and unwieldy.  Each sample is changed to "sample".bam, sorted, indexed, and depth calculated.

## Generating gene conversions from source data:

### 1. Sequencing data

    /groups/rotifer/Avgenome/Genoscope/v2/Adineta_vaga_v2.0.annot.transcripts.forAnvio.fa

### 2. Pairs data

    /groups/rotifer/Avgenome/Genoscope/v2/ConsortiumFiles/only.pairs.alleles

### 3. copy the sequence data and pairs data to a new directory.

### 4. fix the fasta file headers in the following way.

    awk -F '_' '{print $1}' Adineta_vaga_v2.0.annot.transcripts.forAnvio.fa > 
Adineta_vaga_v2.0.annot.transcripts.forAnvio.fix.fa

    mv Adineta_vaga_v2.0.annot.transcripts.forAnvio.fix.fa Adineta_vaga_v2.0.annot.transcripts.forAnvio.fa

### 5. split the fasta file into two separate fasta files representing the two allele pairs

    python split_pairs_to_fa.py Adineta_vaga_v2.0.annot.transcripts.forAnvio.fa only.pairs.alleles

This script creates "allele_pairs1.fa" and "allele_pairs2.fa"

### 6. independently map the transcriptome data to each of these fasta files and run variant detection using CLC.  The params for the mapping and the variant detection are up to you.  I used the standard "map reads to reference" with 90% of length and 97% identity followed by "basic variant detection" with and assumed ploidy of 2.

### 7. Files for each of the variant tables should be exported as "Tab delimited test" from CLC and placed into respective subdirectories "PAIRS_ONE" and "PAIRS_TWO".

### 8. The names of the files must be fixed to repair the dammage done by CLC renaming the gene name.
To do this you will need to create a "SAMPLES.txt" file that looks like this
AvC3
Av13
Av32
Av11
AvC1
AvT0
Av31
Av12
Av33

The file should be placed into the Parent directory that you created in step 3.
Run the following script to fix the names.  You need to be within either the PAIRS_ONE or PAIRS_TWO directory
where your variant tables are located

    bash variant_name_change.shx

### 9. Run the script that identifies variable positions between alleles from the parent directory created in step 3

    python HBCF-align-and-report-pairs.py “Fasta from step 5” “pairs file from step 5”

    e.g. python HBCF-align-and-report-pairs.py Adineta_vaga_v2.0.annot.transcripts.forAnvio.fa only.pairs.alleles

The output of this command is a fasta file and alignment for each of the pairs and the following files needed for HBCF-conversion-finder.py
“PAIRS_ONE_SNPS.txt” allele_ID, position of SNP, reference, allele1, allele2
“PAIRS_TWO_SNPS.txt” allele_ID, position of SNP, reference, allele1, allele2
“MATCHING_PAIRS_SNPS.txt” alleleID_1, position of SNP1, allele1, alleleID_2, position of SNP2, allele1, allele2


### 10. Run the script that identifies potential conversion events from the parent directory created in step 3

    python HBCF-conversion-finder.py

Here is how it works.

    1. Reads in all variant tables generated by CLC for pair one and pair two as dictionaries
    2. Reads in the text files PAIRS_ONE_SNPS.txt and PAIRS_TWO_SNPS.txt, created by HBCF-align-and-report-pairs.py as 
    dictionaries
    3. Reads in the MATCHING_PAIRS_SNPS.txt and creates a “matching_pairs_one” and a “matching_pairs_two” dictionary.
    4. Compare the SNPs found in the pairs file to those detected in the T0, C1, and C3 files.  This operation is carried 
    out for each of the allele pairs using the “PAIRS_ONE_SNPS.txt” dict and the “PAIRS_TWO_SNPS.txt”
    ** ONLY SNPS THAT ARE FOUND IN ALL CONTROLS AND ARE EXPECTED BASED ON THE PAIRS INFORMATION ARE RETURNED.

These SNPs are referred to as cntrl_snps or refs in the code

    5. Now the crux of the whole problem.  If a SNP found within the “cntrl_snps” of allele "A" is not detected in a 
    transcriptome following desiccation, this could be due to a gene conversion event.
    One reason that a SNP is not detected by the variant caller in CLC is that all reads match the reference sequence due 
    to the loss of the alternate allele during the desiccation event.
    In our case, all reads in the transcriptome of (d1, d3 or both) matched only one of the alleles which means that the 
    other allele may be missing due to conversion.  Evidence for a conversion event is
    strengthened if a SNP is detected at the expected position in allele "a" (based on alignment of allele "A" and allele 
    "a").  The SNP will be close to 100% homozygous if a true conversion event has taken place.
    Less than 100% homozygosity could be due to contamination from other samples in the same sequencing run.

Using this method.  We collected all the SNPs that represent a potential conversion event.  The steps in the process are as follows

         1.  Create a list of SNPs (deletions and multiple SNPs not included) that occur in the T0, C1, and C2 for allele pair 
    "A" and allele pair "a".  Return only those SNPs that we expect to see based
    an alignment of the two alleles.  This is the list generated by step 9, " PAIRS_ONE_SNPS.txt" / "PAIRS_TWO_SNPS.txt"
    2.  Identify SNPs that are absent from the SNP tables for each of the desiccation experiments (9 total samples) in each 
    allele.
    3.  If a SNP is lost, determine if the matching allele pair position is homozygous (>98% of reads must be homozygous 
    for the alternative allele).


#####~~~~~~~~~****** AND THE GIANT REMAPPING EFFORT USING LOCAL REALIGNMENT ******~~~~~~~~######
I decided to undertake this effort because of the problems associated with high coverage pileup and local alignment
issues that were possibly resulting in inflated SNP calls and unforseen problems related to gene conversion detection.

Here are the steps that I used to attempt to correct this problem
### 1.  Remapped and ran a local realignment for the control samples with the following params in CLC

Local realignment params:
realign unaligned ends = NO
Multipass realignment = 2
Guidance-variant track = Not set
Max guidance-variant lenght = 100

Mapping params:
masking-mode = No masking
match score = 1
mismatch cost = 2
cost of insertions and deletions = linear gap cost
insertion cost = 3
deletion cost = 3
length fraction = .9
similarity fraction = .95
global alignment = No
auto-detect paired dist = Yes
Non-specific match handling = Map randomly

*** Looks like C1 and C3 mapped to pairs one were mapped at a similarity fraction of .97.  may need to be
repeated at some point.
*** C1, C3, and T0 were not mapped using the MAPPING_WORKFLOW workflow.

### 2. Variants were called using the simple variant caller using the following params

   	      Ploidy = 2
          Ignore positions with coverage above = 500,000
          Restrict calling to target regions = Not set
          Ignore broken pairs = No
          Ignore non-specific matches = No
          Minimum coverage = 10
          Minimum count = 2
          Minimum frequency (%) = 20.0
          Base quality filter = No
          Read direction filter = No
          Relative read direction filter = Yes
          Significance (%) = 1.0
          Read position filter = No
          Remove pyro-error variants = No
          Create track = No
          Create annotated table = Yes

### 3. Variants for SNP calling were made using the Variant_workflow.

