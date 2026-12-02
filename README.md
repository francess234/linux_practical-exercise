# Linux Filesystem Practical Exercise

**Activity:** Linux FHS Navigation | Files and Directories | Permissions | Filtering  
**Role scenario:** Junior Linux support technician  
**Suggested duration:** 60–90 minutes

## Objectives
- Navigate `/`, `/home`, `/etc`, `/var`, `/tmp`, and `/usr`.
- Create and inspect directories and files.
- Apply and verify permissions with `chmod`.
- Find and filter files with `find`, `grep`, `sort`, `wc`, and pipes.

## Safety
- Work as your regular student account; **do not use root**.
- Modify/create files only inside your home directory.
- Do not modify system files.
- If access is denied, record it and continue without bypassing it.

## Workflow
1. Open Linux terminal and confirm location: `pwd`.
2. Inspect root and FHS directories:
   ```bash
   ls /
   ls -ld /home /etc /var /tmp /usr
   cd ~ && pwd
   ```
3. Create the workspace:
   ```bash
   mkdir -p ~/linux_practical/documents/drafts ~/linux_practical/reports ~/linux_practical/backup
   ls -R ~/linux_practical
   ```
4. Create files and enter student details:
   ```bash
   touch ~/linux_practical/documents/drafts/notes.txt
   touch ~/linux_practical/documents/drafts/todo.txt
   touch ~/linux_practical/reports/summary.txt
   nano ~/linux_practical/documents/student_info.txt
   ```
   Add at least four lines (name, course, date, Linux topic) and save.
5. Inspect files:
   ```bash
   ls ~/linux_practical/documents
   ls -l ~/linux_practical/documents
   ls -a ~
   ls -lhR ~/linux_practical
   wc -c ~/linux_practical/documents/drafts/notes.txt ~/linux_practical/documents/drafts/todo.txt ~/linux_practical/reports/summary.txt
   ```
6. Apply permissions:
   ```bash
   chmod 644 ~/linux_practical/documents/student_info.txt
   chmod 755 ~/linux_practical/reports
   chmod go-w ~/linux_practical/documents/drafts/todo.txt
   ls -l ~/linux_practical/documents/student_info.txt ~/linux_practical/reports ~/linux_practical/documents/drafts/todo.txt
   ```
7. Search/filter:
   ```bash
   find ~/linux_practical -type f
   find ~/linux_practical -type f -name '*.txt'
   find ~/linux_practical -type f -empty
   grep -i 'Linux' ~/linux_practical/documents/student_info.txt
   nano ~/linux_practical/reports/summary.txt
   ```
   Add at least five lines and include the words `completed`, `pending`, and `review`, then save.
   ```bash
   grep -i 'pending' ~/linux_practical/reports/summary.txt
   sort ~/linux_practical/reports/summary.txt
   wc -l ~/linux_practical/reports/summary.txt
   ```
8. Final verification:
   ```bash
   ls -laR ~/linux_practical
   wc -c ~/linux_practical/documents/drafts/notes.txt ~/linux_practical/documents/drafts/todo.txt ~/linux_practical/reports/summary.txt
   ```
   Confirm all files/directories are present and the three designated files are zero bytes (if summary.txt was populated in Task F, its zero-byte check is expected before editing; document this change).

## Required screenshot evidence
Save screenshots in `screenshots/`:
- `01-fhs-navigation.png` — `pwd`, `ls /`, and FHS `ls -ld` inspection.
- `02-workspace-structure.png` — directory structure (`ls -R`).
- `03-files-and-permissions.png` — file listings, empty-file size check, permissions.
- `04-find-and-filter.png` — find/grep/sort/wc results.
- `05-final-verification.png` — final `ls -laR` audit.

## Reflection
Answer the questions in `reflection/answers.md`:
1. General purpose of `/etc` and `/var` : /etc holds system-wide configuration files while /var holds variable data tat changes while sysytem runs
2. Difference between `mkdir` and `touch` : mkdir makes directories while touch makes empty files
3. Difference between `ls -l` and `ls -a` : ls -l shows detailed file information icluding permissions while ls -a shows all files including hidden files
4. Meaning of execute (`x`) permission on a directory : lets a user access the directory and change files inside it
5. Difference between `grep` and `find` : find searches for files and directories by name, type, size etc while grep searches the text inside files for matching lines. 
6. What a pipe (`|`) does : pipe sends the output of a command as input to another command 

## GitHub submission
From Git Bash or Linux terminal, in this project directory:
```bash
git init
git add .
git commit -m "Complete Linux filesystem practical exercise"
```
Create a GitHub repository, then connect and push (replace URL):
```bash
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

## Repository contents
- `screenshots/`: visual proof of tasks (placeholders are not evidence).
- `evidence/`: optional saved command logs and terminal outputs.
- `documentation/`: notes and FHS explanations.
- `reflection/`: written answers.
- `workspace/`: representative practice workspace structure.
- `submission/`: final checklist.

> Never upload credentials, private keys, sensitive data, or unrelated personal files.
