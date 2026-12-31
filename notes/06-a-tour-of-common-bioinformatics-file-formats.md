# 6. A Tour of Common Bioinformatics File Formats

Why formats matter A file format is the layout of data in a file. The extension on the file name is commonly an indicator of the format used, however the format determines what tools are required to manipulate the data in the file.

### Sequence and read files
Sequence reads are often stored in FASTQ format, and other sequences are stored in FASTA format. Both types of files are often found at the beginning of a sequencing project.

### Alignment and variant files
Alignment of sequencing reads to a reference genome is stored in SAM or BAM format, and variant files (VCF) record differences between the reads and the reference.

### Annotation and interval files
GFF and GTF file formats contain gene structure information such as transcript location. The BED format is used to represent genomic regions of interest.

### Compressed and binary files
The .gz extension on a file means it is compressed with gzip. Alignment files are also stored as binary in a BAM file. A binary file cannot be edited with a text editor.

### Key point
You should understand what is stored in each of the following file formats: FASTA, FASTQ, SAM, BAM, VCF, GFF, GTF, BED.

### Mini task
Make flashcards of format to function along with an example research question that is associated with that particular file format.
