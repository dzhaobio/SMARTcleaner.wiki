In SE mode, users need to specify the poly(dT/dA) regions for the re-sampling process. The poly(dT/dA) regions come from two parts: the consecutive poly(dT/dA) regions and the interrupted poly(dT/dA) regions. Users can generate these two parts using the helper function implemented in SMARTcleaner. For human and mouse, we have generated these regions using the pipeline below and put the results in SMARTcleaner repository. For other species, users can generate those regions using the pipeline below.

**First, identify the polyN regions in the genome**. These regions could be obtained using the command below:  
`cd chromosomes`  
`SMARTcleaner identifyGenomicPolyN chrN.fa 5`  
We recommend to run this command separately for each chromosome in order to save time. It may still take a long time for a long chromosome, eg. human and mouse chromosomes. For small genomes eg. yeast genome, users can run it with the whole genome. This command will generate four files: chrN.fa.polyA.bed, chrN.fa.polyC.bed, chrN.fa.polyG.bed, and chrN.fa.polyT.bed. Only chrN.fa.polyA.bed and chrN.fa.polyT.bed are used for cleaning the noise. chrN.fa.polyC.bed and chrN.fa.polyC.bed are used to learn about the frequency of different polyN in a genome. Here is an example for polyT regions in human reference genome hg19:  

     1	chr1
     2	99062
     3	99068
     4	chr1polyT232
     5	7
     6	+

There are six columns in the result files. Columns 1-3 indicate the polyN regions (1-based, both ends inclusive). Column 4 is the label for this region, indicating chromosome, polyN indicator(polyA, polyT, polyG, polyC), and the sequential number. Column 5 is the length of this polyN region. Column 6 is the strand info, which is always "+" for reference genome. After we finish this step, we have four polyN regions files for each chromosome. 

**Second, separate the genomic poly(dT/dA) regions into two groups**. If a region is >=12bp, it is classified into the consecutive group, which could initiate the false priming process by themselves. If a region is <12bp, it is classified into the interrupted group, which could initiate the false priming process jointly with adjacent poly(dT/dA) regions. This step applies to the poly(dT) and poly(dA) regions for each chromosome.
  
`mkdir consecutive interrupted`  
`for bed in chr*A.bed chr*T.bed; do echo $bed; awk ' $5 >= 12 ' $bed > consecutive/$bed; done`  
`for bed in chr*A.bed chr*T.bed; do echo $bed; awk ' $5 < 12 ' $bed > interrupted/$bed; done`  

**Third, stitch the adjacent poly(dT/dA) regions into an interrupted poly(dT/dA) regions**. We first obtain the closest poly(dT/dA) regions for each of them. Note, the poly(dT) and poly(dA) regions are processed separately in separate files. This could be achieved using bedtools2:  

`cd interrupted`  
`mkdir mergeAdjacentPolyAT && cd mergeAdjacentPolyAT`    
`for bed in ../*.polyA.bed ../*.polyT.bed; do echo $bed; name=$(basename $bed); bedtools closest -a $bed -b $bed -s -io -D ref -t first > ${name}.closest.Dref; done`  

In the result files, there are 13 columns. Columns 1-6 is the query region. Columns 7-12 is the closest polyN region to the query. Column 13 is the distance of target region to query region.

     1	chr1
     2	99062
     3	99068
     4	chr1polyT232
     5	7
     6	+
     7	chr1
     8	99073
     9	99082
    10	chr1polyT233
    11	10
    12	+
    13	6

Next, we checked the stitched regions against the reference genome to decide the number of mismatches.  

`mkdir recalMM && cd recalMM`  
`SMARTcleaner stitchShortPolyN genome.fa ../*.closest.Dref`  

There are two output files. In one file (*recalMMpolyN.txt), we output the details of the stitched regions for the purpose of quality control. In this file, three additional columns were added: column 14 for the final sequence of stitched regions, column 15 for totol length of the stitched regions, and column 16 for the number of mismatches.

    14	tttttttcttctttttttttt
    15	21
    16	2

In another file (*interrupted.bed), we output the stitched regions in the same format as the consecutive regions. Here, columns 1-3 is the stitched region. Column 4 indicates the regions stitched together and the number of mismatches to the DNA SMART poly(dT) primer. Column 5 is the length for the final region. Column 6 is always "+", indicating the info is based on reference genome.

     1	chr1
     2	99062
     3	99082
     4	chr1polyT232chr1polyT233MM2
     5	21
     6	+

Not all regions stitched together in the result files (*interrupted.bed) can cause false amplification, especially those with many mismatches. We recommend that users further filter the results. Here is the criteria we used: (1) only allow one mismatch; (2) the length for the final region is >= 14.  

`mkdir filt && cd filt`  
`for bed in ../*interrupted.bed; do name=$(basename $bed); perl -F"\t" -lane ' print if ($F[3] =~ /MM1$/ && $F[4] >= 14 ) ' $bed > $name.filt.bed; done`  

**Forth, merge the consecutive and interrupted poly(dT/dA) regions**. Finally, we merge the consecutive poly(dT/dA) regions and the stitched poly(dT/dA) regions together. These regions could potentially cause the false amplification. The merged list will be used for the re-sampling process in SE mode.
