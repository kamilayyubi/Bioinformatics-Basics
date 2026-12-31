# 15. Translating DNA into Protein

Codons During translation, the ribosome interprets the messenger RNA sequence in three-nucleotide segments known as codons. Each codon corresponds to either an amino acid or a stop signal. The genetic code is redundant, meaning some amino acids are encoded by more than one codon.

### Reading frame
Any nucleotide sequence can be divided into triplets in three different reading frames on one strand. This selection of frame determines the composition of the codons in the sequence, and thus different reading frames encode different proteins. On double stranded DNA, coding regions may occur on either of the two strands.

### Start and stop signals
AUG is the start codon in the standard genetic code and specifies methionine. Stop codons do not specify any amino acid and include UAA, UAG, and UGA.

### DNA versus RNA input
Codon tables generally use RNA sequences. When converting a DNA coding strand, replace all occurrences of T with U. When using the template strand of a gene as input first derive the complementary RNA sequence in the correct orientation.

### Limitations of a simple translation
Although it is possible to translate any sequence using a specified reading frame, that sequence is not necessarily functional in vivo. Identification of coding sequences relies on several other factors including experimental data and other attributes specific to the organism of interest.

### Practical code
from Bio.Seq import Seq coding_dna = Seq("ATGCC TGA A".replace(" ", "")) mrna = coding_dna.transcribe() protein = mrna.translate(to_stop=True) print("mRNA:", mrna) print("Protein:", protein) Key point The orientation and the reading frame determine the result of a translation. Predictions of translation do not guarantee existence of the protein in nature.

### Mini task
Using the standard genetic code, translate the coding DNA sequence ATGCCCTAA. Identify the stop codon and provide an explanation as to why it isn’t in the translated protein.
