# 5. FASTQ: Reads and Quality Scores

What a sequencing read is A sequencing machine produces numerous short DNA or RNA fragments termed reads. FASTQ files store reads together with confidence values for every base call. This confidence is referred to as ‘quality score’. A large sequencing run may consist of millions of such reads.

### The four-line record
A standard FASTQ record has four lines: 1) the read name starting with ‘@’, 2) the sequence of nucleotides in the read, 3) a separator line starting with ‘+’ and 4) the quality score for each base call in the read. The sequence and quality string must have equal length.

### Phred quality
The Phred score estimates the probability of incorrect base calling on a logarithmic scale Q = -10 log10(Perror). Therefore, higher quality scores represent lower probability of incorrect base call. Phred quality score of 20 corresponds to probability of 1 in 100, and 30 to 1 in 1000.

### Quality encoding
In the Phred+33 format, printable characters are used to represent numerical quality scores by adding 33 to the score. Quality strings contain various symbols which cannot be translated by sight. Tools must be used to convert the symbols to numbers.

### Basic checks
An unwrapped FASTQ file contains exactly four lines per record. Thus, the total line count for the file must be a multiple of four. Quality scores should also have the same length as the read. FASTQ files may be compressed as .fastq.gz.

### Key point
FASTQ format incorporates base call confidence scores with the reads. These scores should be assessed prior to downstream analysis.

### Mini task
Identify the four sections of a FASTQ record and the significance of a score of Q30. Don’t guess quality scores without looking up the coding table.
