# 4. FASTA: Storing Biological Sequences

What FASTA contains FASTA is a text-based format for storing nucleotide or protein sequences. A line beginning with ‘>’ acts as the ‘header’ and can contain other relevant information about the sequence. Sequences are typically shown on the lines below. Records can be grouped in a single file or placed in separate files.

### Reading a record
The identifier following > is usually unique to the record. Additional information such as the organism and the gene may also be included. Sequences may be broken across multiple lines for ease of reading, and are assumed to be continuous by sequence manipulation programs.

### Illustrative example
An example of a single short record in FASTA format would be 

```
>sample_gene | example DNA sequence
ATGCGTACGTAGCTAG
GCTAACGTTAGC
```

 The line with > contains record identifier. This is followed by lines that when combined represent the DNA sequence.

### Good practice
The FASTA file is a plain text file. Formatting characters often used in word processing programs should be avoided. Every record should start with a header containing proper information, sequence characters should be appropriate for the type of molecule being recorded and extraneous symbols, notes and spaces should be avoided in sequence records.

### Where it is used
FASTA formatted files contain sequences ranging from genes to entire genomes of various types of organisms and may be input and output files of various alignment and search tools such as BLAST.

### Key point
The FASTA file structure is very simple, a header with > preceding the sequence information.

### Mini task
Create a text file ‘practice.fasta’ with two simple DNA sequence records of your choice. Ensure that each record contains a unique identifier in the header starting with the > symbol.
