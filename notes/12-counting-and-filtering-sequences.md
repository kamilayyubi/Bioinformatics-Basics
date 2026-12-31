# 12. Counting and Filtering Sequences

Counting FASTA records The records in a FASTA file start with the header line >. Recording the number of these header lines gives the total number of records in the FASTA file. This is useful for checking the results of filtering or sequence downloading.

### Counting with Python
Python can be run on Windows and, as demonstrated in the script below, can count the header lines in a standard, uncompressed FASTA file without loading the entire file into memory.

### Filtering
Filtering removes sequences based on some condition, for example, minimum length of sequence or presence of a particular record id. Always write down the filtering condition before applying it, and always preserve the original FASTA file.

### Validate the output
After filtering, compare the record count, assess the sequence formats, and confirm header lines in the output file with respect to the input file. Track the number of sequences that were filtered in and out of the FASTA file. Shell commands can assist in the early stages of data validation, but because of more complex data structures used in some biological formats, a more formal tool such as Biopython should be used to interact with data in formats such as FASTA.

### Practical code
```python
# Count FASTA records with plain Python
count = 0
with open("sample.fasta", "r", encoding="utf-8") as handle:
    for line in handle:
        if line.startswith(">"):
            count += 1
print("FASTA records:", count)

# The same with Biopython
from Bio import SeqIO
records = list(SeqIO.parse("sample.fasta", "fasta"))
print("FASTA records:", len(records))
```

### Key point
Perform basic data checks on the count of records prior to and post filtering. Always preserve the raw input data.

### Mini task
Count the records in a small FASTA file. Filter the FASTA file to retain only records of interest and document the condition used for filtering. Example condition: sequences at least 20 bases long.
