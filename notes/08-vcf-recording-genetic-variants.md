# 8. VCF: Recording Genetic Variants

What a variant is A genetic variant is any difference of a given sample sequence from a chosen reference. Examples of genetic variants include single base changes, deletions, insertions, or more complicated sequence changes. Variants are recorded in VCF files.

### The structure
Metadata in VCF is preceded by ##. Column names start with #CHROM. The variant details are stored in other rows of the table. Typical variant descriptors are CHROM, POS, ID, REF, ALT, QUAL and INFO. Samples and genotypes Genotype fields may exist in the VCF to represent variant alleles for each sample. Structure of values in these fields is defined by ‘FORMAT’ field. Depending on ploidy, genotype calls may be phased or unphased.

### Reference context matters
Variant location must be reported with respect to a reference sequence. Two studies using different reference sequences would record the same variant at different locations.

### Quality and interpretation
Not every sequence difference documented in a VCF represents disease risk. Call quality, allele frequency, phenotypic correlation, expected functional change and other lines of evidence should be evaluated in order to confirm pathogenic potential.

### Key point
A VCF is used to record data pertaining to variations in the genome when compared to a reference sequence.

### Mini task
Draw a typical VCF column format and label CHROM, POS, REF and ALT. Why is the reference sequence version of vital importance?
