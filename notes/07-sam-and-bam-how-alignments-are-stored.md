# 7. SAM and BAM: How Alignments Are Stored

What alignment means After sequencing, reads are normally mapped to a reference genome to determine where they are located on the genome. The mapping step results in an alignment. Alignments can have a reference position, mapping quality, strand information, flags, and information on mismatches and gaps.

### SAM
SAM is an acronym for Sequence Alignment/Map. This text file consists of various header records, prefixed with @, and subsequent alignment records, with multiple columns separated by tabs. Columns typically include the read name, flags, reference genome position, mapping quality, and other fields including the nucleotide sequence and its quality string, and the CIGAR string.

### BAM
The alignment records in BAM (binary version of SAM) are stored in compressed format. It can’t be interpreted without tools, e.g. samtools, which help analyze, sort, index, and convert BAM files. Mapping quality and CIGAR Mapping quality indicates certainty of locating a read to the genome; it is different from quality of base call stored in FASTQ. Reads align to reference in different ways; the types of alignments are encoded using symbols in the CIGAR string. Interpret these fields with a format reference.

### Common workflow
The typical steps in a sequencing workflow involve mapping reads to a reference, outputting the result in SAM or BAM format, sorting alignments, creating index for quick access, and then performing analysis. Steps vary with software used for alignment.

### Key point
FASTQ files contain sequence read data. SAM/BAM files contain mapping location data for sequence reads on a reference sequence.

### Mini task
In your words describe FASTQ base quality and SAM/BAM mapping quality, then explain why BAM files cannot be opened in plain text.
