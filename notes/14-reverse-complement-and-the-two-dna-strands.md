# 14. Reverse Complement and the Two DNA Strands

Complementary bases DNA exists as a double-stranded molecule where ‘A’ bases on one strand pair with ‘T’ bases on the other, and similarly, ‘C’ bases pair with ‘G’. To determine complementary sequence, replace each base with its partner.

### Why reverse is needed
Because DNA is antiparallel, the 5′ to 3′ sequence of one strand is complementary to the 3′ to 5′ sequence of the opposite strand. Sequence analysis programs and databases represent the 5′ to 3′ sequence, necessitating use of the reverse complement sequence of a strand.

### Example
To determine the reverse complement of the 5′-ATGC-3′ sequence, first create the complement, 3′-TACG-5′, and write it in the 5′ to 3′ direction, 5′-GCAT-3′.

### Where it is used
Reverse complementation is essential for locating sequences on the reverse strand, identifying genes, and designing primers for use in experiments. Thus, correct consideration of strand directionality is vital for genomic features.

### Common mistake
Complementing a sequence is distinct from reverse complementing a sequence. Reverse complementing requires first determining the complement of the sequence and then reversing the order.

### Practical code
sequence = "ATGC" complement_table = str.maketrans("ACGT", "TGCA") reverse_complement = sequence.translate(complement_table)[::-1] print(reverse_complement) # GCAT Key point Each base is changed in finding the complement. Finding the reverse complement also changes the order to 5’ to 3’.

### Mini task
For the sequence 5’-AAGTCC-3’, determine the complement and reverse complement, and show the direction of each.
