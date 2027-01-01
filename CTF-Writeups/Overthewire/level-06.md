# Bandit Level 6 → Level 7

## 🎯 Objective

The password for the next level is stored somewhere on the server.

The file has the following properties:

- Owned by user: `bandit7`
- Owned by group: `bandit6`
- File size: 33 bytes

The goal is to locate the file and read its contents to obtain the password for Bandit Level 7.

## 🛠️ Tools Used

- Kali Linux
- SSH
- Linux Terminal

## 🔍 Step 1: Connect to Bandit Level 6

Connect to the OverTheWire Bandit server using SSH.

```bash
ssh bandit6@bandit.labs.overthewire.org -p 2220
```

Enter the password obtained from the previous level.

## 🔍 Step 2: Search for the Password File

Use the `find` command to search the entire filesystem for a file matching the given ownership and size requirements.

```bash
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

### Command Explanation

| Option | Description |
|---|---|
| `find /` | Search from the root directory |
| `-type f` | Find regular files only |
| `-user bandit7` | Match files owned by bandit7 |
| `-group bandit6` | Match files belonging to bandit6 group |
| `-size 33c` | Match files exactly 33 bytes in size |
| `2>/dev/null` | Hide permission-denied error messages |

## 📂 Step 3: Read the File

The search should identify the following file:

```text
/var/lib/dpkg/info/bandit7.password
```

Use the `cat` command to read its contents:

```bash
cat /var/lib/dpkg/info/bandit7.password
```

The output contains the password required to log in to Bandit Level 7.

**Note:** Keep the actual password private. Do not publish it in your GitHub repository.

## 🔑 Step 4: Log in to the Next Level

Use the password obtained in Step 3 to connect to Bandit Level 7.

```bash
ssh bandit7@bandit.labs.overthewire.org -p 2220
```

## 🧠 What I Learned

Through this challenge, I learned:

1. How to search the Linux filesystem using the `find` command.
2. How to filter files based on user ownership and group ownership.
3. How to search for files using their exact size.
4. How to suppress permission-related error messages using `2>/dev/null`.
5. How to read file contents using `cat`.

## 🏁 Conclusion

Successfully completed Bandit Level 6 → Level 7.

This challenge improved my understanding of Linux file permissions, filesystem navigation and command-line searching.

**Next Challenge:** Bandit Level 7 → Level 8

---

**Platform:** [OverTheWire Bandit](https://overthewire.org/wargames/bandit/)

**Author:** Cyber With Bibash
