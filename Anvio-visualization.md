###1. Build a contigs database
Anvio needs this to do anything.  It simply characterizes each of the contigs for GC content etc., and splits the contig into smaller more meaningful units to display.  Here is an example of how to split the contigs and create an anvio database

    anvi-gen-contigs-database -f scaffold_1_.fa -L 25 -o CONTIGS.db --skip-mindful-splitting

###2.  Map short reads from the reference to your fasta file.  First you need to create a bowtie index

    bowtie2-build scaffold_1_.fa scaffold_1
    
Then map to the reference that you created above like such.

    bowtie2 -x scaffold_1 -1 /workspace/markwelchlab/Av_NCB_BHL/AvRefT0/minoche/AvT0_001-QUALITY_PASSED_R1.fastq,/workspace/markwelchlab/Av_NCB_BHL/AvRefT0/minoche/AvT0_002-QUALITY_PASSED_R1.fastq,/workspace/markwelchlab/Av_NCB_BHL/AvRefT0/minoche/AvT0_003-QUALITY_PASSED_R1.fastq,/workspace/markwelchlab/Av_NCB_BHL/AvRefT0/minoche/AvT0_004-QUALITY_PASSED_R1.fastq,/workspace/markwelchlab/Av_NCB_BHL/AvRefT0/minoche/AvT0_005-QUALITY_PASSED_R1.fastq,/workspace/markwelchlab/Av_NCB_BHL/AvRefT0/minoche/AvT0_006-QUALITY_PASSED_R1.fastq -2 /workspace/markwelchlab/Av_NCB_BHL/AvRefT0/minoche/AvT0_001-QUALITY_PASSED_R2.fastq,/workspace/markwelchlab/Av_NCB_BHL/AvRefT0/minoche/AvT0_002-QUALITY_PASSED_R2.fastq,/workspace/markwelchlab/Av_NCB_BHL/AvRefT0/minoche/AvT0_003-QUALITY_PASSED_R2.fastq,/workspace/markwelchlab/Av_NCB_BHL/AvRefT0/minoche/AvT0_004-QUALITY_PASSED_R2.fastq,/workspace/markwelchlab/Av_NCB_BHL/AvRefT0/minoche/AvT0_005-QUALITY_PASSED_R2.fastq,/workspace/markwelchlab/Av_NCB_BHL/AvRefT0/minoche/AvT0_006-QUALITY_PASSED_R2.fastq -S scaffold_1_reftranscript.sam &

