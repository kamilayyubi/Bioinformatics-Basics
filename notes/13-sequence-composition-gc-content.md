# 13. Sequence Composition: GC Content

Definition GC content represents the percentage of Gs and Cs in a DNA sequence. To calculate it, divide the total number of Gs and Cs in a sequence by the length of the sequence, excluding any invalid characters, and multiply by 100.

### Worked example
For example, the sequence ATGCCGTA has 8 nucleotides, of which 4 are G or C. Therefore, its GC content is 4/8 × 100 = 50%.

### Why it can be useful
GC content provides a useful, global metric to describe and compare genomes or particular sequence regions, as well as to identify atypical loci. Additionally, GC content affects physical and chemical processes such as PCR primer hybridization and behavior of templates during DNA sequencing.

### Interpret carefully
GC content is insufficient to determine the identity or biological function of a gene. While doing comparisons, sequence lengths should be comparable and standard practices of treating ambiguous positions, such as Ns, should be employed. Computational approach A basic script can be used to calculate GC content. Decide prior to the calculation on how to represent ambiguous nucleotides.

### Practical code
```python
sequence = "ATGCCGTA".upper()
valid = [base for base in sequence if base in "ACGT"]
if valid:
    gc = valid.count("G") + valid.count("C")
    print(f"GC content: {100 * gc / len(valid):.2f}%")
else:
    print("No valid DNA bases found")
```

### Key point
GC content is more of a statistic describing sequence characteristics, rather than identification of gene locus function. Detail the rules for handling length and ambiguity in your analysis. Mini task Write a script in Python to calculate the GC content of the three short DNA sequences. Perform the same calculation by hand to confirm the result of the Python script.
