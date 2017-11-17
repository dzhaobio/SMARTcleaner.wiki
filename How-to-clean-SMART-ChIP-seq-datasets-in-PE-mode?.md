In PE mode, SMARTcleaner takes a genome file (FASTA) and an alignment file (BAM) as input, and output cleaned alignment file and noise alignment file.

`Usage: SMARTcleaner cleanPEbam [options] <genome> <pe.bam>`  
`Options:`  
    `-o DIR  output results to DIR [./]`  
    `-g NUM  the gap size (bp) between read2 and polyA/T [0]`  
    `-l NUM  the genomic sequence length for checking polyA/T sites [14]`  
    `-c NUM  the cutoff number of A/T bases for defining polyA/T sites [10]`  

* Make sure the chromosome names are consistent in FASTA file and BAM file.
* Only properly mapped read pairs are kept. If only one read is mapped, it will be dropped.
* If the 2nd read is cut by N bp at the 3’ end, you should set “-g N”.
* The default criteria for poly(T/A) sites is 10 As or Ts in 14 bp sequences. Users can fine-tune these two paramters (-l -c) to accommodate to their own data.

Result:  
It outputs the clean and noise bam files.  
It also outputs the cleaning details (as below) at each poly(T/A) sites.

`ReadType        FragmentEndPos  DeletedReadsNum`  
`polyTR1 chr10:100001414 9`  
`polyTR1 chr10:100011925 2`  
`polyTR1 chr10:100012609 11`  
`polyTR1 chr10:100012610 1`  
`polyTR1 chr10:100012611 1`  
`polyTR1 chr10:100014763 11`  
`polyTR1 chr10:100014764 26`  
`polyTR1 chr10:100014765 8`  
`polyTR1 chr10:100015940 44`  
`polyTR1 chr10:100015941 6`  

