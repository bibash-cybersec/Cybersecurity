# Bandit Level 8 → Level 9

## 🎯 Objective

Find the password for Bandit Level 9.

The password is stored in the `data.txt` file and is the only line of text that occurs exactly once.

## 🔎 Approach

The challenge focuses on Linux text processing and identifying unique lines in a file.

I used the `sort` command to arrange the lines in alphabetical order and the `uniq -u` command to identify the line that appears only once.

Combining these commands using a pipe allowed me to find the password efficiently.

## 💻 Commands

Connect to the Bandit Level 8 server using SSH.

```bash
ssh bandit8@bandit.labs.overthewire.org -p 2220
```

Inspect the contents of the file.

```bash
cat data.txt
```

Sort the lines and identify the unique line.

```bash
sort data.txt | uniq -u
```

The output contains the unique line, which is the password required to access Bandit Level 9.

## 🧠 What I Learned

This level improved my understanding of Linux text-processing commands.

I learned:

- How to sort lines in a text file using `sort`
- How to identify duplicate lines using `uniq`
- How to display lines that occur only once using `uniq -u`
- How to combine Linux commands using pipes
- How to process and analyse text files efficiently

## 🛡️ Cybersecurity Relevance

Text processing is an important skill in cybersecurity, particularly when analysing system logs and investigating suspicious activity.

Security professionals often work with large amounts of text-based data
