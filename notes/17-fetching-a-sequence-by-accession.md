# 17. Fetching a Sequence by Accession

Accession identifiers An accession is a unique key used to identify each record in a database. Gene names can be ambiguous due to multiple genes being known by the same name. Some accessions contain a version number to identify a particular sequence variant.

### Find the correct record
Prior to sequence retrieval, confirm the database, species, molecule, and sequence description in order to verify accuracy. For example, a human transcript sequence accession must be distinguished from a genomic sequence of the same organism.

### Download formats
Most sequence databases allow users to retrieve data in either FASTA or GenBank formats. FASTA contains sequence data only, while GenBank contains feature and annotation information as well.

### Programmatic retrieval
Python sequence database APIs provide sequences from accessions. It is advisable to consult each database’s policy on access, identify yourself where necessary, limit multiple requests, and note both the accession and date of retrieval in your notes.

### Reproducibility
It is recommended to maintain a small file containing the accession, database, version and date of access to assist with scientific integrity and transparency of sequence analysis.

### Practical code
# Example using Biopython Entrez (requires internet access) from Bio import Entrez, SeqIO Entrez.email = "your_email@example.com" # replace with your email accession = "NM_007294" with Entrez.efetch(db="nucleotide", id=accession, rettype="fasta", retmode="text") as handle: record = SeqIO.read(handle, "fasta") print(record.id) print(record.description) print(record.seq[:60]) Key point Use accessions to obtain the exact sequences to be analyzed and verify that they are of the expected species, molecule and version.

### Mini task
Choose an NCBI accession, check its description and download its sequence in FASTA format. Record the accession and the download date with the file.
