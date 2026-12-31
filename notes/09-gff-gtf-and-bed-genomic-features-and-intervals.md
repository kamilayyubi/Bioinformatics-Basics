# 9. GFF, GTF and BED: Genomic Features and Intervals

Genome coordinates Annotation files list genome coordinates of sequence elements such as genes, exons, transcripts, coding sequence, regulatory regions, etc. Coordinates are only interpretable in the context of the associated genome sequence.

### GFF and GTF
The most widely used sequence element annotation formats are GFF and GTF. Features are described in various columns such as seq name, feature, start, end, score, strand and frame, and attributes. GFF3 format has different attributes representation compared to GTF.

### BED
BED is a minimalist format to represent chromosomal regions. Records contain the chromosome, and start and end of the region. BED coordinates are zero-based, half-open; the start of the region is inclusive and the end is exclusive. This differs from coordinates found in GFF/GTF files which use a 1-based, inclusive convention.

### Why coordinate conventions matter
Incorrect interpretation of the starting position can results in off-by-one errors and shifts in interval overlap. Therefore, prior to integrating various genomic resources (variants, annotations etc.), coordinate conventions and genome assemblies used in those resources must be verified.

### Practical uses
Files in BED or GFF/GTF formats can be used to identify overlap with genes, select flanking region of genes, visualize, and compare region of interest in various genome browsers.

### Key point
GFF/GTF represent annotations of features of genomic regions, whereas BED files represent coordinates of genomic regions. Prior to integrating features in either file format, the reference genome assembly and coordinates conventions used must be checked.

### Mini task
Explain the difference between a one-based inclusive interval and a zero-based half-open interval. Use a short example with a region of length five.
