# PIPLES-REDIRECTION-AND-REGEX-LINUX-LAB
#  Linux Pipes, Redirection & Regex Lab
> **Platform:** Cisco Networking Academy / NDG Linux Essentials  
> **Topic:** Pipes, Redirection, Regular Expressions, Text Processing  
---

## 📋 Table of Contents

1. [Overview](#overview)
2. [Case Scenario](#case-scenario)
3. [Lab Objectives](#lab-objectives)
4. [Prerequisites](#prerequisites)
5. [Understanding the Source File](#understanding-the-source-file)
6. [Building the Solution](#building-the-solution)
   - [Step 1 – Inspect the Source File](#step-1--inspect-the-source-file)
   - [Step 2 – Extract the Service Names](#step-2--extract-the-service-names)
   - [Step 3 – Remove Comments and Blank Lines](#step-3--remove-comments-and-blank-lines)
   - [Step 4 – Sort and Remove Duplicates](#step-4--sort-and-remove-duplicates)
   - [Step 5 – Redirect Output to File](#step-5--redirect-output-to-file)
   - [Step 6 – Count Lines with a Conditional Command](#step-6--count-lines-with-a-conditional-command)
7. [The Final Command](#the-final-command)
8. [Verification & Deliverables](#verification--deliverables)
9. [Expected Output](#expected-output)
10. [Summary of Commands Used](#summary-of-commands-used)
11. [Key Concepts](#key-concepts)

---

## Overview

This lab focuses on Linux text processing power tools — `grep`, `awk`, `sort`, `uniq`, pipes (`|`), output redirection (`>`), and conditional execution (`&&`). The goal is to extract, clean, sort, and capture a unique list of service names from the `/etc/services` file entirely from the command line, without using any intermediary files.

---

## Case Scenario

A staff member needs a clean, organized list of all service names recognized by the current Linux image. The file `/etc/services` contains the relevant data but is cluttered with:

- Comment lines beginning with `#`
- Blank lines
- Duplicate service entries
- Extra columns (port numbers, protocols, aliases)

The task is to extract **only the service names**, sort them alphabetically, remove duplicates and non-alphabetic lines, and save the result to `~/uniqueservices.txt` — all in a single pipeline with no intermediary files.

---

## Lab Objectives

- [x] Extract all service names from `/etc/services`
- [x] Remove comment lines and blank lines
- [x] Sort names alphabetically and remove duplicates
- [x] Capture final output to `~/uniqueservices.txt`
- [x] Count lines in the file using `&&` conditional execution

---

## Prerequisites

- Access to a Linux system (NDG Linux Essentials sandbox or equivalent)
- Familiarity with the Linux terminal
- `/etc/services` file present on the system

---

## Understanding the Source File

Before building the solution, it helps to understand the structure of `/etc/services`:

```bash
cat /etc/services | head -20
```

A typical `/etc/services` file looks like this:

```
# Network services, Internet style
#
# Note that it is presently the policy of IANA to assign a single well-known
# port number for both TCP and UDP; hence, most entries here have two entries
# even if the protocol doesn't support UDP operations.

tcpmux          1/tcp                           # TCP port service multiplexer
echo            7/tcp
echo            7/udp
...
acr-nema        104/tcp         dicom           # ACR-NEMA Digital Imag. & Comm. 300
```

Each non-comment line has the format:

```
service-name    port/protocol    [aliases]    [# comment]
```

The **service name** is always the **first field** on lines that begin with a letter.
<img width="840" height="500" alt="image" src="https://github.com/user-attachments/assets/a9d93edc-d317-419c-9470-32094dc96ac4" />


## Building the Solution

The solution is built step by step, adding one command at a time to the pipeline.

---

### Step 1 – Inspect the Source File

Get a feel for the file size and content:

```bash
wc -l /etc/services
```

```bash
cat /etc/services | head -30
```
<img width="794" height="586" alt="image" src="https://github.com/user-attachments/assets/740a7532-7709-49b3-95b5-afd67d70ef7b" />

### Step 2 – Extract the Service Names

Use `grep` to filter out comment lines (lines starting with `#`) and blank lines, keeping only lines that **start with a letter**:

```bash
grep "^[a-zA-Z]" /etc/services
```

**Regex breakdown:**

| Pattern | Meaning |
|---------|---------|
| `^` | Anchor — matches the **start** of a line |
| `[a-zA-Z]` | Character class — matches any uppercase or lowercase letter |

This returns only the lines that begin with a service name, discarding all comments and blank lines.

---

### Step 3 – Remove Comments and Blank Lines

Now use `awk` to extract **only the first field** (the service name) from each line, since each entry also contains port numbers, protocols, and optional aliases:

```bash
grep "^[a-zA-Z]" /etc/services | awk '{print $1}'
```

`awk '{print $1}'` prints only the **first whitespace-delimited field** of each line — which is the service name.

---

### Step 4 – Sort and Remove Duplicates

Pipe into `sort -u` to sort alphabetically and remove duplicate entries in one step:

```bash
grep "^[a-zA-Z]" /etc/services | awk '{print $1}' | sort -u
```

**Flag breakdown:**

| Flag | Meaning |
|------|---------|
| `sort` | Sorts lines alphabetically |
| `-u` | **Unique** — removes duplicate lines after sorting |

---

### Step 5 – Redirect Output to File

Redirect the final sorted, unique list into `~/uniqueservices.txt` using `>`:

```bash
grep "^[a-zA-Z]" /etc/services | awk '{print $1}' | sort -u > ~/uniqueservices.txt
```

The `>` operator **redirects** standard output to a file, creating it if it doesn't exist or overwriting it if it does. No intermediary files are used — the entire pipeline processes data in memory.

---

### Step 6 – Count Lines with a Conditional Command

Use `&&` to run `wc -l` **only if** the previous pipeline succeeded:

```bash
grep "^[a-zA-Z]" /etc/services | awk '{print $1}' | sort -u > ~/uniqueservices.txt && wc -l ~/uniqueservices.txt
```

**How `&&` works:**

- `&&` is the **AND** conditional operator
- The command to the right of `&&` only executes if the command(s) to the left **exit with a status of `0`** (success)
- If the pipeline fails for any reason, `wc -l` will not run

Expected output:

```
340 /home/sysadmin/uniqueservices.txt
```
<img width="827" height="523" alt="image" src="https://github.com/user-attachments/assets/9b59b497-9e69-4620-a04b-750f771f1f02" />

## The Final Command

```bash
grep "^[a-zA-Z]" /etc/services | awk '{print $1}' | sort -u > ~/uniqueservices.txt && wc -l ~/uniqueservices.txt
```

### Command Pipeline Breakdown

```
grep "^[a-zA-Z]" /etc/services
        │
        │  Filter: keep only lines starting with a letter
        ▼
awk '{print $1}'
        │
        │  Extract: print only the first field (service name)
        ▼
sort -u
        │
        │  Sort alphabetically + remove duplicates
        ▼
> ~/uniqueservices.txt
        │
        │  Redirect: save output to file
        ▼
&& wc -l ~/uniqueservices.txt
        
        Conditional: count lines only if pipeline succeeded
```

---

## Verification & Deliverables

After running the final command, verify the output with the following:

```bash
# Confirm the file was created
ls -lh ~/uniqueservices.txt

# Check the line count
wc -l ~/uniqueservices.txt

# Check the first 10 lines
head ~/uniqueservices.txt

# Check the last 10 lines
tail ~/uniqueservices.txt
```
<img width="591" height="583" alt="image" src="https://github.com/user-attachments/assets/3d382d96-fadf-4a7b-be3c-9b7847fa93f9" />

## Expected Output

### Line Count

```
340 uniqueservices.txt
```

### First 10 Lines (`head uniqueservices.txt`)

```
acr-nema
afbackup
afmbackup
afpovertcp
afs3-bos
afs3-callback
afs3-errors
afs3-fileserver
afs3-kaserver
afs3-prserver
```

### Last 10 Lines (`tail uniqueservices.txt`)

```
zabbix-trapper
zebra
zebrasrv
zephyr-clt
zephyr-hm
zephyr-srv
zip
zope
zope-ftp
zserv
```

---

## Summary of Commands Used

| Command | Purpose |
|---------|---------|
| `cat` | Display file contents |
| `head` | Display the first N lines of a file (default: 10) |
| `tail` | Display the last N lines of a file (default: 10) |
| `wc -l` | Count the number of lines in a file |
| `grep "^[a-zA-Z]"` | Filter lines that start with a letter |
| `awk '{print $1}'` | Extract the first whitespace-delimited field |
| `sort -u` | Sort alphabetically and remove duplicates |
| `>` | Redirect standard output to a file |
| `\|` | Pipe — sends output of one command as input to the next |
| `&&` | Conditional — run next command only if previous succeeded |

---

## Key Concepts

### The Pipe (`|`)

The pipe operator sends the **standard output** of one command directly as the **standard input** of the next — creating a processing chain entirely in memory with no temporary files:

```bash
command1 | command2 | command3
```

### Output Redirection (`>`)

The `>` operator redirects standard output to a file:

```bash
command > file.txt    # Creates or overwrites file.txt
command >> file.txt   # Appends to file.txt
```

### Conditional Execution (`&&`)

```bash
command1 && command2
```

`command2` only runs if `command1` exits with status `0` (success). This is how the lab ensures `wc -l` only runs when the pipeline completed without errors.

### Regular Expressions (Regex) with `grep`

| Pattern | Matches |
|---------|---------|
| `^[a-zA-Z]` | Lines starting with any letter |
| `^#` | Lines starting with `#` (comments) |
| `^$` | Blank lines |
| `[0-9]` | Any digit |
| `.*` | Any sequence of characters |

### `awk` Field Extraction

`awk` splits each line into fields based on whitespace. Fields are referenced as `$1`, `$2`, `$3`, etc.:

```
service-name    port/protocol    alias
    $1               $2           $3
```

`awk '{print $1}'` extracts only the service name, discarding the rest.

### `sort -u` vs `sort | uniq`

Both achieve the same result — sorted unique lines:

```bash
sort -u file.txt          # Combined: sort and deduplicate
sort file.txt | uniq      # Equivalent two-step approach
```

`sort -u` is preferred for brevity in a pipeline.

---
