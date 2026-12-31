# 19. A Small End-to-End Bioinformatics Workflow

Think in stages A workflow is a sequence of steps. Each stage must clearly define its input, operation, and output. An example of a basic workflow would involve retrieving a sequence of a gene, analysing various features, and then comparing it to sequences of known genes in a database.

### A beginner workflow (1)
1. Create a biological question. 2. Use a database accession to retrieve a sequence. 3. Save the original database record and its metadata. 4. Inspect the sequence in FASTA format. 5. Determine the length and percent GC of the sequence. 6. Generate the reverse complement sequence if necessary. 7. Translate the appropriate sequence. 8. Conduct a BLAST search to locate similar sequences. 9. Interpret the BLAST results. Keep the project organised Use different directories for raw_data, processed_data, scripts and results. Have a README detailing the questions addressed, source of data, software and environment used, steps of analysis and any limitations. Original sequences must never be replaced by processed sequences. Quality checks at each stage Ensure sequences have correct symbols, check that record identifiers are preserved in any sequence manipulation, check that sequence operations have been performed on the correct strand and frame, and perform BLAST comparisons using the correct database.

### Report what the analysis can and cannot show
List the method and the settings used. Give results first and interpret them later. Mention limitations such as low sequence quality or coverage of database used. Also note that functional predictions made on sequence similarity should be treated with caution.

### Where to go next
This introductory workflow teaches you some of the essential skills to carry out more complex work, such as documentation of commands and code, tracking changes and biological inference, with a focus on data analysis. Subsequent courses will build on this to analyze genomes, transcriptomes and proteomes, as well as perform machine learning and structural bioinformatics.

### Key point
An effective workflow is not just a collection of commands. It integrates a biological query with traceable data, reproducible analysis, and conservative conclusions.

### Mini task
Set up a project folder and write a README file explaining a sequence-analysis workflow. In the README file, include: the scientific question, sequence accession number, where you got the sequence, software programs used in the analysis, results, and limitations of the study.
