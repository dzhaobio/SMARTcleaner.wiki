To estimate the region size for the resampling process, SMARTcleaner examines reads near the poly(T/A) sites and generate a genome-wide read distribution profile for poly(T/A) sites. It can decide the region size automatically, but users can also decide the size for later use based on the read distribution profiles.

`Usage: SMARTcleaner estimateFragLength [options] <bed> <bam>`  
`Options:`  
    `-o DIR  output results to DIR [./]`  
    `-f NUM  flanking region size (bp) around poly(T/A) for estimating fragment length [2000]`  

* The bed file contains the consecutive and interrupted poly(T/A) genomic sites generated according to the wiki document: [How to generate the poly(T/A) regions for the resampling process in SE mode?](https://github.com/dzhaobio/SMARTcleaner/wiki/How-to-generate-the-poly(dT-dA)-regions-for-the-resampling-process-in-SE-mode%3F)
* Make sure the chromosome names are consistent in bed and bam files.
* The flanking region size (- f) around poly(T/A) is 2000 bp by default. The first half (1000 bp upstream of poly(T) sites and downstream of poly(A) sites) is used as candidate regions containing the artifact fragments based on the assumption that fragment sizes in ChIP-seq libraries  are usually shorter than 1000 bp. The second half (2000 ~ 1000 bp upstream of poly(T) sites and downstream of poly(A) sites) is used as baseline for comparison with the candidate regions. Users can change this size according the fragment size of the library if necessary.

Result:
It always outputs a R script file. If the “Rscript” command is successfully invoked, it may output a pdf file containing read distribution on +/- strand at poly(T/A) sites, barplots for total fragment number, total region number, and average fragment number per region. If not, users can generate the pdf file from the R script file.
