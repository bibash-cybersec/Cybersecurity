# Bandit Level 7 → Level 8

## 🎯 Objective

Find the password for Bandit Level 8.

The password is stored in the `data.txt` file, next to the word `millionth`.

## 🔎 Approach

The challenge introduces searching for specific text inside a file using the Linux `grep` command.

I used `grep` to search for the word `millionth` in `data.txt` and identify the line containing the password.

## 💻 Commands

Connect to the Bandit Level 7 server using SSH.

```bash
ssh bandit7@bandit.labs.overthewire.org -p 2220
```

Search for the word `millionth` inside the file.

```bash
grep "millionth" data.txt
```

The command displays the matching line containing the word `millionth` and the password for Bandit Level 8.

## 🧠 What I Learned

This level improved my understanding of searching and filtering text files in Linux.

I learned:

- How to use `grep` to search for specific text
- How to find matching words inside a file
- How to retrieve relevant information from a text file
- How to work with Linux command-line search tools
- How to use SSH to access remote Linux systems

## 🛡️ Cybersecurity Relevance

Searching through files and logs is an important task in cybersecurity.

Security professionals frequently use text-searching tools to investigate system logs, identify suspicious activity and locate specific information during security assessments.

The `grep` command is particularly useful when analysing large amounts of text.

## 📚 Key Commands

| **Command** | **Purpose** |
| ----------- | ----------- |
| `ssh` | Connect to a remote Linux system |
| `grep` | Search for specific text |
| `cat` | Display file contents |

## 💡 Takeaway

The `grep` command makes it easier to find specific information inside text files.

Understanding text searching is an essential Linux skill that is useful for log analysis, troubleshooting and cybersecurity investigations.
