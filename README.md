# Linux Basics - Creating Directories and Files

## 📌 Overview

This repository contains my first Linux practice task as part of my **DevOps Training Program**.

In this task, I learned how to:
- Create directories
- Create files using the `file` command
- Store a file path in a shell variable
- Append text to a file using output redirection (`>>`)
- Verify the file contents

---

## 🛠 Commands Used

### 1. Create a Directory

```bash
mkdir -p jiet
```

- `mkdir` → Creates a directory.
- `-p` → Creates the directory if it doesn't already exist and avoids errors if it already exists.

---

### 2. Store File Path in a Variable

```bash
file='jiet/student'
```

A shell variable named `file` stores the path of the file.

---

### 3. Append Data to the File

```bash
echo "1.Ansh" >> $file
echo "2.Komal" >> $file
echo "3.Rahul" >> $file
```

- `echo` prints text.
- `>>` appends the output to the file.
- `$file` accesses the value stored in the variable.

---

## 📄 File Content

```
1.Ansh
2.Komal
3.Rahul
```

---

## 📚 Concepts Learned

- Linux directory creation (`mkdir`)
- Shell variables
- File redirection (`>>`)
- Using `echo` to write to files
- Creating and managing text files

---

## 📸 Output

> Screenshot of the successful execution:

![Linux Task Output](screenshot.png)

*(Rename your uploaded screenshot to `screenshot.png` and place it in the repository root.)*

---

## 🎯 Learning Outcome

This task helped me understand the basics of Linux file management and shell commands, which are fundamental skills for DevOps and Linux system administration.

---

**DevOps Learning Journey 🚀**
