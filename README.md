# Bioinformatics Data Skills - Course Notes ( As part of the short-term course "Unix in Bioinformatics")

A documentation of everything covered in the skill building module. This repo contains my notes, key commands, and takeaways from each session. The goal is to practice writing reproducible documentation - which in itself is one of the skills the course is trying to teach.

## What this course is about

This course focuses on the foundational computational skills needed to work with biological data in a research or industry setting. Most of the work is done through the CLI (Command Line Interface) rather than clicking through a GUI. The environment used is WSL (Windows Subsystem for Linux), which lets Windows users run a native Linux terminal.

## Session 1 — Linux Essentials & Research Best Practices

### Core Navigation Commands

These are the basic commands for moving around the Linux file system:

| Command | What it does |
| `pwd` | Shows your current location (Present Working Directory) |
| `ls` | Lists files and folders in the current directory |
| `cd <folder>` | Moves into a folder |
| `cd ..` | Goes back one level |
| `clear` | Clears the terminal screen |
| `history` | Shows previously run commands |

*Tip: Use the Up/Down arrow keys to scroll through past commands. 
Use Tab to autocomplete file or folder names to save time and avoid typos.

### Creating Files and Folders

```bash
mkdir demo_1          # Creates a new folder called demo_1
cd demo_1             # Moves into that folder
touch random.tsv      # Creates an empty file called random.tsv
```

### Writing and Viewing Content

```bash
echo "Hello World" > random.tsv     # Writes text to a file (overwrites existing content)
echo "Hello India" >> random.tsv    # Appends text to a file (adds to the end)
cat random.tsv                      # Displays the contents of a file
```

NOTE: `>` = **overwrite** (replaces everything in the file)
      `>>` = **append** (adds to the end without deleting anything)

### Copying, Moving, and Deleting

```bash
cp file.txt folder/              # Copies file into a folder
mv file.txt folder/              # Moves file into a folder
mv oldname.txt newname.txt       # Renames a file
rm file.txt                      # Deletes a file (files are permanently deleted)
rmdir empty_folder/              # Removes an empty folder
rm -rf folder_with_files/        # Force-removes a folder and everything inside it
```

**Important:** Linux has no recycle bin. Once something is deleted with `rm`, it's gone.

### Getting Help

```bash
man ls    # Opens the manual page for the 'ls' command and press q to exit
```

### What is Bioinformatics?

Bioinformatics is about deriving biological understanding from biological data using computational tools. It essentially bridges biology and data analysis.

The field exploded because DNA sequencing costs dropped dramatically while data volumes doubled annually. There are now three main sequencing generations:

- **1st Gen (Sanger):** Low throughput, used for targeted sequencing
- **2nd Gen (NGS/Illumina):** High throughput, short reads (~150bp)
- **3rd Gen (Nanopore/PacBio):** Long reads (10,000–20,000bp), better for assembly

### Key Challenges in the Field

- **Benchmarking:** New tools appear constantly - it's rarely obvious which is "best" for your data. The approach is: try → compare → interpret.
- **Reproducibility:** A major crisis. To reproduce results, you must share your code AND data, document software versions, and record metadata.
- **Silent errors:** Unlike wet lab failures (which are usually obvious), computational errors can silently produce wrong results.
- **High-dimensional data:** Biological data is complex and multi-layered.

### Best Practices

- **Write readable, modular code** - break scripts into reusable functions
- **Automate repetitive tasks** - don't rely on manual clicks
- **Write unit tests** - don't assume your code works; verify it
- **Keep raw data read-only** - NEVER edit original files directly
- **Write a README** - every project should explain what it does and how to run it

---

## Session 2  Shell Expansions & Stream Redirection

### Brace Expansion `{}`

Used to generate multiple strings or directory structures in one command.

```bash
echo languages-{Python,R,Rust}
# Output: languages-Python languages-R languages-Rust

mkdir -p Project/{Data/{Sequence,Scripts,Analysis}}
# Creates the full folder structure in one command

touch Sample_{A,B,C}_{R1,R2}.fastq
# Creates 6 files: Sample_A_R1.fastq, Sample_A_R2.fastq, Sample_B_R1.fastq, etc.
```

### Wildcard `*`

Matches zero or more characters - useful for selecting groups of files.

```bash
ls *.fastq               # Lists all files ending in .fastq
ls Sequence/Sample_C*    # Lists all files in Sequence/ starting with Sample_C
```

### Square Brackets `[]`

Matches a single character from a defined set or range.

```bash
ls Sample_[AB]_R1.fastq    # Matches Sample_A_R1.fastq and Sample_B_R1.fastq only
ls Sample_[A-C]_R1.fastq   # Matches A, B, and C
```

### Standard Streams

Linux handles data through three streams:

| Stream | Description |

| **stdin** (Standard Input) | Data going into a program |
| **stdout** (Standard Output) | Normal output printed to the screen |
| **stderr** (Standard Error) | Error messages printed to the screen |

### Redirection Operators

```bash
cat file1.txt > combined.txt                             # Redirect stdout to a file
cat file2.txt >> combined.txt                            # Append stdout to a file
cat file.txt missing.txt > output.txt 2> error.log       # Separate stdout and stderr
```

### Biological File Formats

**FASTA** - sequences only, no quality scores:
```
>Sequence_Header
ATGCGTACGTAGCTA...
```

**FASTQ** - raw sequencing data with quality scores (4 lines per read):
```
@Read_Header
ATGCGTACGTAGCTA
+
IIIIIIIIIIIIII
```

### Useful Tools Introduced

```bash
grep -c "^>" file.fasta      # Counts sequences (lines starting with >)
grep -v "^>" file.fasta      # Removes header lines, shows only sequences
cat large_file.txt | grep "pattern" | head    # Chain commands with pipes
```

The **pipe `|`** sends the output of one command as input to the next - no intermediate files needed.

---

## Session 3  Linux Data Manipulation

### Viewing Large Files

Opening large genomic files in a text editor can crash your computer. Use these instead:

```bash
less filename.gtf          # View one page at a time (q to quit)
head -n 20 filename.txt    # View first 20 lines
tail -n 20 filename.txt    # View last 20 lines
```

### Pattern Matching with grep

```bash
grep "TP53" genome.gtf             # Find all lines containing TP53
grep -v "^>" sequences.fasta       # Exclude header lines
grep -c "^>" sequences.fasta       # Count number of sequences
grep --color "pattern" filename    # Highlight matches in the output
```

### Word Count

```bash
wc -l filename.txt    # Count lines
wc -w filename.txt    # Count words
wc -m filename.txt    # Count characters

grep "^>" file.fasta | wc -l    # Count sequences in a FASTA file
```

### Building Pipelines

The pipe `|` connects commands - output from the left goes in as input to the right.

```bash
# Count total bases in a FASTA file (excluding headers)
grep -v "^>" sequences.fasta | wc -m

# Find gene entries, only show first 2 results
grep "GeneID" annotation.gtf | head -n 2

# Extract a gene and save to a new file
grep "TP53" annotation.gtf > tp53_subset.gtf
```

---

## Session 4  Version Control with Git & GitHub

### Why Version Control?

Git is like a time machine for your code. It takes "snapshots" (commits) of your project so you can track changes and go back if something breaks. GitHub hosts those snapshots online so you can also share and collaborate.

### Initial Setup

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### SSH Authentication

Instead of typing your password every time, you set up an SSH key pair. The public key goes on GitHub, and Git uses it to verify your identity automatically.

```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
# Public key is saved at ~/.ssh/id_rsa.pub
# Copy its contents and paste into GitHub → Settings → SSH Keys
```

### Core Git Workflow

```bash
git init                           # Initialise a new repo in the current folder
git status                         # Check what's changed / what's staged
git add filename.txt               # Stage a file for the next commit
git commit -m "Added raw data"     # Save a snapshot with a descriptive message
git log                            # View commit history
```

**Staging** lets you choose exactly what goes into each commit. Like putting things in a box before sealing it.

### Working with GitHub

```bash
git remote add origin https://github.com/username/repo.git    # Link to remote
git push -u origin master                                      # Upload commits
git pull origin master                                         # Download changes
git clone https://github.com/username/repo.git                 # Copy a repo locally
```

### Undoing Mistakes

```bash
git diff                           # See what changed before staging
git restore --staged filename      # Unstage a file (keeps changes)
git restore filename               # Discard changes, revert to last commit
git rm filename                    # Delete a file and stop tracking it
```

### The .gitignore File

Create a file called `.gitignore` and list files/patterns to exclude:

```
*.fastq
*.bam
*.log
__pycache__/
```

This keeps large raw data files and system files out of the repository.

---

## Session 5  Text Processing and File Operations

### Column Extraction with cut

```bash
cut -f 2 filename.txt            # Extract the 2nd column (tab-delimited by default)
cut -f 1,3 filename.txt          # Extract columns 1 and 3
cut -d "," -f 1 filename.csv     # Extract 1st column from a comma-separated file
```

### Sorting

```bash
sort filename.txt                # Alphabetical sort (default)
sort -n filename.txt             # Numeric sort
sort -k 2,2n filename.txt        # Sort by 2nd column numerically
sort -r filename.txt             # Reverse sort
```

### Removing Duplicates

```bash
sort file.txt | uniq             # Show unique lines only (must sort first!)
sort file.txt | uniq -c          # Count occurrences of each unique line
```

### Formatting Output

```bash
column -t filename.txt           # Format into a neat readable table
column -s "," -t filename.csv    # Format a CSV as a table
```

### Joining Files

```bash
join -1 1 -2 1 sorted_genes.txt sorted_lengths.txt
# Joins two files on their first column (both must be sorted first)
```

### Complex Pipeline Example

Counting feature types in a GTF annotation file:

```bash
grep -v "^#" annotations.gtf | cut -f 3 | sort | uniq -c
# Logic: skip comment lines → extract feature column → sort → count each type
```

Extracting chromosome coordinates to make a BED file:

```bash
grep -v "^#" annotations.gtf | cut -f 1,4,5 > coordinates.bed
```

### A note on file formats

In bioinformatics, **tab-delimited** files are the standard (not CSV), because biological data often contains commas inside values (like protein names), which would break CSV parsers. Headers are usually absent to save space — metadata goes in lines starting with special characters like `@` or `#`.

---

## Summary of Commands by Category

| Category | Commands Covered |
|---|---|
| Navigation | `pwd`, `ls`, `cd`, `clear`, `history` |
| File creation | `mkdir`, `touch`, `echo`, `>`, `>>` |
| Viewing | `cat`, `less`, `head`, `tail` |
| Searching | `grep`, `grep -c`, `grep -v`, `grep --color` |
| Counting | `wc -l`, `wc -w`, `wc -m` |
| Manipulation | `cp`, `mv`, `rm`, `rmdir`, `rm -rf` |
| Expansions | `{}`, `*`, `[]` |
| Streams | `>`, `>>`, `2>`, `|` |
| Text processing | `cut`, `sort`, `uniq`, `column`, `join` |
| Git | `init`, `add`, `commit`, `push`, `pull`, `clone`, `status`, `log` |

---

## Reflections

This course showed me that bioinformatics isn't just biology - it's engineering discipline applied to biology. The emphasis on reproducibility, documentation, and automation makes sense when we realise that a single analysis regardless of its impact might need to be run on thousands of samples, by different people, most often done months apart. Getting comfortable with the command line early on makes all of that much easier.

---

*Repository created as part of the STCC documentation requirement for the short term course.*

