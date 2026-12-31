# 11. Inspecting Sequence Files in the Shell

Inspect before analysing Sequence files can easily exceed the capacity of graphic text editors. Therefore, inspecting a small portion of the file is the best practice to verify format correctness.

### Useful PowerShell commands
Get-Content shows the content of a file. It can be paired with Select-Object to limit the number of lines. Get-Content -TotalCount 10 sample.fasta will output the first 10 lines of the file. To prevent screen overflow of large files, avoid executing commands that attempt to output the full contents of a file. Useful Anaconda Prompt commands The more command is used to output a file, line by line. Use of the type command can lead to screen overflow when attempting to view large files. It is recommended to use format specific parsers for files in compressed formats.

### Check the basics
In FASTA files headers are prefixed with the symbol >. Sequences are found in succeeding lines. In FASTQ files each record is composed of 4 lines. Of these, sequences and their corresponding quality scores should be of equal length. Checking the extension of the file can provide some help, though not consistently.

### Compressed files
Files with extension .gz are compressed. Most text viewers are not capable of displaying these files in uncompressed form. For such files, use of an appropriate tool or python module is recommended, as opposed to renaming the file to view its contents.

### Practical code
```
# PowerShell: show the first 10 lines
Get-Content .\sample.fasta -TotalCount 10

# PowerShell: show file name, size and date
Get-Item .\sample.fasta | Select-Object Name, Length, LastWriteTime

# Anaconda Prompt: page through a text file
more sample.fasta
```

### Key point
Choose a format specific tool to inspect a sample of the file to determine if the whole file needs to be read.

### Mini task
Create a small FASTA file and use PowerShell or Anaconda Prompt to display its first few lines. Record the command you used.
