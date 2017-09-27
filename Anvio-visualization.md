## Make sure that you are using Anvio v2.4.0 or greater. BPC users should load module python/3.6.1.. to ensure that the most recent version of anvio v2.4.0 is activated, but this is subject to change in the near future.

## 1. Build a contigs database
Anvio needs this to do anything.  It simply characterizes each of the contigs for GC content etc., and splits the contig into smaller more meaningful units to display.  Here is an example of how to split the contigs and create an anvio database

    anvi-gen-contigs-database -f scaffold_1_.fa -L 25 -o CONTIGS.db --skip-mindful-splitting

## 2.  Map short reads from the reference to your fasta file.  First you need to create a bowtie index

    bowtie2-build scaffold_1_.fa scaffold_1
    
Then map to the reference that you created above like such for the transcriptome

    bowtie2 -x scaffold_1 -1 /workspace/markwelchlab/Av_NCB_BHL/AvRefT0/minoche/AvT0_001-QUALITY_PASSED_R1.fastq,/workspace/markwelchlab/Av_NCB_BHL/AvRefT0/minoche/AvT0_002-QUALITY_PASSED_R1.fastq,/workspace/markwelchlab/Av_NCB_BHL/AvRefT0/minoche/AvT0_003-QUALITY_PASSED_R1.fastq,/workspace/markwelchlab/Av_NCB_BHL/AvRefT0/minoche/AvT0_004-QUALITY_PASSED_R1.fastq,/workspace/markwelchlab/Av_NCB_BHL/AvRefT0/minoche/AvT0_005-QUALITY_PASSED_R1.fastq,/workspace/markwelchlab/Av_NCB_BHL/AvRefT0/minoche/AvT0_006-QUALITY_PASSED_R1.fastq -2 /workspace/markwelchlab/Av_NCB_BHL/AvRefT0/minoche/AvT0_001-QUALITY_PASSED_R2.fastq,/workspace/markwelchlab/Av_NCB_BHL/AvRefT0/minoche/AvT0_002-QUALITY_PASSED_R2.fastq,/workspace/markwelchlab/Av_NCB_BHL/AvRefT0/minoche/AvT0_003-QUALITY_PASSED_R2.fastq,/workspace/markwelchlab/Av_NCB_BHL/AvRefT0/minoche/AvT0_004-QUALITY_PASSED_R2.fastq,/workspace/markwelchlab/Av_NCB_BHL/AvRefT0/minoche/AvT0_005-QUALITY_PASSED_R2.fastq,/workspace/markwelchlab/Av_NCB_BHL/AvRefT0/minoche/AvT0_006-QUALITY_PASSED_R2.fastq -S scaffold_1_reftranscript.sam &

And like this for the genome

    bowtie2 -x scaffold_1 -1 /groups/rotifer/Avgenome/Illumina/paired_450_fixed_header_R1.fa -2 /groups/rotifer/Avgenome/Illumina/paired_450_fixed_header_R2.fa -S scaffold_1_genomic.sam -f &

And like this for the HER transcriptome data

    bowtie2 -x scaffold_1 -1 /workspace/markwelchlab/HER2015/Rec/Rec/minoche/minocheRec1-QUALITY_PASSED_R1.fastq,/workspace/markwelchlab/HER2015/Rec/Rec/minoche/minocheRec2-QUALITY_PASSED_R1.fastq,/workspace/markwelchlab/HER2015/Rec/Rec/minoche/minocheRec3-QUALITY_PASSED_R1.fastq -2 /workspace/markwelchlab/HER2015/Rec/Rec/minoche/minocheRec1-QUALITY_PASSED_R2.fastq,/workspace/markwelchlab/HER2015/Rec/Rec/minoche/minocheRec2-QUALITY_PASSED_R2.fastq,/workspace/markwelchlab/HER2015/Rec/Rec/minoche/minocheRec3-QUALITY_PASSED_R2.fastq -S scaffold_1_her.sam &


## 3. Sam to bam and index the bam file
First we convert the sam to a bam file keeping only the reads that matched the ref in the bam file
sam to bam for the transcriptome mapping
    
    samtools view -bS -F 4 scaffold_1_reftranscript.sam > scaffold_1_reftranscript.bam

sam to bam for the dna library mapping

    samtools view -bS -F 4 scaffold_1_genomic.sam > scaffold_1_genomic.bam

index each of the resulting bam files

    anvi-init-bam scaffold_1_genomic.bam
    anvi-init-bam scaffold_1_reftranscript.bam

This creates a "sorted.bam" and a "sorted.bam.bai" for each of the bam files.  You can remove the sam and unsorted bam files at this point. 

## Profile each of the bam files against your contigs database

    anvi-profile -c CONTIGS.db -i scaffold_1_reftranscript.bam-sorted.bam -o REF_TRANS-PROFILE -T 30
    anvi-profile -c CONTIGS.db -i scaffold_1_genomic.bam-sorted.bam -o REF_DNA-PROFILE -T 30

## Merge the profiles 

    anvi-merge *PROFILE/PROFILE.db -c CONTIGS.db -o REF-MERGED --skip-hierarchical-clustering --skip-concoct-binning

## Export the best table that you ever made

    anvi-export-splits-and-coverages -c CONTIGS.db -p REF-MERGED/PROFILE.db -o splits_coverage --splits-mode

##  Combine this with the SNPs table created in 

    cut -f 2,3 splits_coverage/REF_MERGED-COVs.txt > coverages.txt
    sed -i 1d coverages.txt

remove the first row from the coverages.txt file

    paste Scaffold_157_introns_and_snps.txt coverages.txt > Anvio_display_layers.txt

##  Add the scaffold and allele pair information.

      python ~/scripts/HBCF-anvio_add_scaffold_genepair.py Anvio_normal_layers.txt -outfile Anvio_complete_layers.txt

##  Open in interactive display mode and visualize. 
something like this

    anvi-interactive -d Anvio_complete_layers.txt -p profile.db --manual



