# 10. The Command Line: Your Bioinformatics Workbench

What is a shell? Shells allow users to enter commands textually in order to run various applications. These may be linked to construct automate-able workflows. This is common in bioinformatics. Know which terminal you are using On Windows, users have PowerShell and the Command Prompt. Users of the Anaconda distribution also have access to the Anaconda Prompt, which is useful for activating conda environments. Be aware that the commands vary across terminals; ls, head and wc of Unix-like systems will not work on Windows terminals.

### Moving around
pwd is used in Unix-like terminals to print the path of the current directory, and cd to change directory. In PowerShell, Get-Location prints the current directory, Set-Location changes directory and Get-ChildItem prints directory contents. In Anaconda Prompt, cd and dir perform the same function as pwd and ls.

### Paths and project organisation
A path is the set of directories leading to a file. Users should name project directories meaningfully and avoid using generic names. Raw data, processed data, scripts and results should all be stored in separate directories. Never modify raw data. Reproducibility Save the code used to generate the results in some script/file. For better reproducibility of command line workflow, record software version and files used in the analysis as well.

### Practical code
```
# PowerShell examples
Get-Location
Get-ChildItem
Set-Location D:\Bioinformatics

# Anaconda Prompt examples
cd /d D:\Bioinformatics
dir
```

If a command is unknown, check which shell you are using. PowerShell, the Command Prompt and Unix based terminals have various unique commands.

### Key point
The command line can be useful for file based operations. Users should use the shell most appropriate for the operating system they are using.

### Mini task
Open Anaconda Prompt, change directory to D:\Bioinformatics, run ‘conda activate bioinfo’, and then ‘dir’. Record these commands.
