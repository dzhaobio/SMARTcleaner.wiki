In SE mode, users need to specify the poly(dT/dA) regions for the re-sampling process. The poly(dT/dA) regions come from two parts: the consecutive poly(dT/dA) regions and the interrupted poly(dT/dA) regions. Users can generate these two parts using the helper function implemented in SMARTcleaner. For human and mouse, we have generated these regions using the pipeline below and put the results in SMARTcleaner repository. For other species, users can generate those regions using the pipeline below.

**First, identify the polyN regions in the genome**.

**Second, separate the genomic poly(dT/dA) regions into two groups**. If a region is >=12bp, it is classified into the consecutive group, which could initiate the false priming process by themselves. If a region is <12bp, it is classified into the interrupted group, which could initiate the false priming process jointly with adjacent poly(dT/dA) regions.

**Third, stitch the adjacent poly(dT/dA) regions into an interrupted poly(dT/dA) regions**.

**Forth, merge the consecutive and interrupted poly(dT/dA) regions**.

The merged list of poly(dT/dA) regions could be used for the re-sampling process in SE mode.
