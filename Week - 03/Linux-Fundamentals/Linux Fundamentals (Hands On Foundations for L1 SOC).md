# Linux Fundamentals — Hands-On Foundations for L1 SOC

**Roadmap:** Week 3, **Phase 1:** Foundations

**Operating System:** Kali Linux VM (Oracle VirtualBox)

This repository documents my early hands-on Linux training as I build toward a L1 SOC Analyst role. It focuses on using the terminal, navigating the filesystem, locating and viewing files, working with basic shell operators, and reasoning about user identity, permissions, and ownership.

The purpose is not to present myself as a Linux administrator. It is to show what I learned, what I tested, what happened, and why the result matters in an entry-level security context.

## Learning context

- **Primary guided learning:** selected completed exercises from TryHackMe Linux Fundamentals
- **Supplementary learning:** Hackademy explanations and demonstrations

## What this work demonstrates

| Area | Demonstrated foundation |
|---|---|
| Terminal and navigation | Used `whoami`, `pwd`, `ls`, `cd`, and paths to work around a Linux filesystem |
| Files and directories | Created, viewed, copied, moved, renamed, and removed basic test artifacts |
| Searching and viewing | Used basic `find`, `grep`, `cat`, and `less` appropriately |
| Shell operators | Practised `&`, `&&`, `>`, and `>>` at an introductory level |
| Identity | Compared `whoami` with `id` and observed how identity affects access |
| Permissions | Interpreted file type and owner/group/others permission sets in `ls -l` output |
| Access changes | Used basic symbolic and numeric `chmod` and performed a controlled `chown` test |
| Security reasoning | Connected identity, ownership, and permissions to access outcomes and investigation questions |

## 1. Terminal navigation and the Linux filesystem

I used the following mental model while learning the basic navigation commands:

| Command | Question it answers |
|---|---|
| `pwd` | Where am I? |
| `ls` | What is here? |
| `cd` | How do I move to another directory? |
| `cat` | What is inside this file? |

Linux uses a single filesystem beginning at `/`. At a beginner level, I explored directories including `/home`, `/root`, `/etc`, `/var`, `/var/log`, `/bin`, `/boot`, and `/tmp`.

An important distinction I learned was:

- `/` is the top-level **root directory**.
- `root` is the administrative **user**.
- `/root` is the root user's **home directory**.

### Absolute and relative paths

An absolute path begins at `/` and gives the complete location of an artifact. A relative path is interpreted from the current working directory `pwd`.

For example, if the working directory is `/home/veyronshade`, these two paths can identify the same file:

```text
/home/veyronshade/Documents/report.txt
Documents/report.txt
```

I also practised the special path references `.` (current directory), `..` (parent directory), and `~` (current user's home directory). This helped me understand that `No such file or directory` can mean the supplied path is wrong, not necessarily that the artifact does not exist anywhere.

## 2. Creating, managing, and viewing files

I practised the following introductory file operations:

```bash
touch file.txt
mkdir directory
cp source-file.txt copy-file.txt
mv oldname.txt newname.txt
rm file.txt
```

I learned that a filename extension does not determine the file's real content. For example, `touch demo.xml` creates an empty regular file named `demo.xml`; it does not create valid XML data.

I also compared three ways of working with file contents:

- `cat` prints a file directly to the terminal.
- `less` allows interactive browsing and is more suitable for large files.
- `grep` returns lines that match a search pattern.

Testing `cat` on a large wordlist showed me how quickly it can flood the terminal, while `less` made the same content easier to inspect.

## 3. Locating and searching files

I created a small file `access.log`, moved back to my home directory, and then used `find` to locate the file and `grep` to search its contents.

```bash
find -name access.log
grep "THM" linux-evidence/search-test/access.log
```

![Terminal showing find locating access.log and grep returning the matching line](screenshots/find-and-grep.png)

This little experiment reinforced the difference:

- `find` locates a file or directory.
- `grep` searches inside text content.

It also reinforced that `grep` needs a valid path to the target file. In a basic SOC workflow, the same distinction matters when first locating an artifact and then narrowing its contents to the relevant text. 

## 4. Shell operators

I learned the introductory purpose of four shell operators:

| Operator | Introductory purpose |
|---|---|
| `&` | Run a command in the background |
| `&&` | Run the next command only if the first succeeds |
| `>` | Redirect output and overwrite the destination file |
| `>>` | Redirect output and append to the destination file |

### Redirecting and appending output

I used `>` to create or overwrite `operator.txt`, then used `>>` to add another line without removing the first one.

![Terminal showing output redirection with greater-than and append with double greater-than](screenshots/redirection-operators.png)

The main lesson was that `>` can destroy existing content if used carelessly, while `>>` preserves the existing content and adds new output to the end.

### Background execution

In an earlier exercise, I placed a long-running `find` command in the background with `&` and continued using the terminal. I observed that background execution does not necessarily hide the command's output. I also learnt that `&&` depends on the success of the first command, which makes it different from simply placing two commands next to each other.

[BackGround Execution Implementation](https://x.com/veyronshade/status/2087108678503600445?s=20)


## 5. Users and identity

I compared `whoami` and `id` on my Kali VM:

```bash
whoami
id
```

![Terminal showing the current username followed by UID, GID, and group memberships](screenshots/identity-whoami-id.png)

- `whoami` returned the username for the current shell session.
- `id` added the numeric user ID, primary group ID, and group memberships.

I learned that `whoami` identifies the user currently operating the shell; it does not identify the physical owner of the computer or list every user.

In a guided TryHackMe permissions exercise, I also used `su user2` and checked `whoami` before and after switching users. A file's permission bits stayed the same, but a different permission class applied because the current identity changed. That exercise helped connect identity to real access decisions.


## 6. Reading Linux permissions

A long listing such as the following contains the object type, permissions, owner, associated group, size, modification time, and filename:

```text
-rw-r--r-- 1 veyronshade veyronshade 0 ... permission.txt
```

The first field can be separated as:

```text
- | rw- | r-- | r--
     user group others
```

For a regular file:

- `r` permits reading the file contents.
- `w` permits modifying the file contents.
- `x` permits executing it.

For a directory, the same letters have different effects:

- `r` permits listing entry names.
- `w` permits creating, deleting, or renaming entries, subject to the directory's other permissions.
- `x` permits traversing or accessing through the directory.

This distinction helped me understand why file access and directory access must be reasoned about separately.

## 7. Permission and ownership experiments

### Experiment 1: Numeric and symbolic `chmod`

I deliberately started with a harmless empty test file set to mode `666` so that the group and others initially had write permission. I then removed those two write permissions with `go-w` and added execute permission for the owner with `u+x`.

```bash
chmod 666 permission.txt
chmod go-w permission.txt
chmod u+x permission.txt
```

![Terminal showing chmod 666, chmod go-w, and chmod u+x with changing ls output](screenshots/chmod-permissions.png)

The visible changes were:

```bash
-rw-rw-rw-   = chmod 666
-rw-r--r--   = chmod go-w
-rwxr--r--   = chmod u+x
```

This demonstrated that:

- numeric mode sets the three user/group/others permission groups;
- `go-w` removes write permission from group and others; and
- `u+x` adds execute permission only for the owner.


### Experiment 2: Directory execute permission

I created a disposable directory, removed its execute bit, and attempted to enter it.

```bash
chmod -x test-directory
cd test-directory
```

![Terminal showing execute permission removed from a directory and cd returning permission denied](screenshots/directory-x-permission-part-1.png)

The `cd` command returned `Permission denied`. I then restored execute permission and successfully entered the directory.

```bash
chmod +x test-directory
cd test-directory
```

![Terminal showing execute permission restored and successful access to the directory](screenshots/directory-x-permission-part-2.png)

The result corrected a weak mental shortcut: for a directory, `x` does not mean “execute the folder.” It controls traversal and access through the directory.

### Experiment 3: Ownership changes the applicable permission class

I created a test file, set its mode to `600`, and confirmed that my normal user could read it. I then changed the owner and group to `root:root` in my own lab.

```bash
chmod 600 ownershipt.txt
sudo chown root:root ownershipt.txt
```

![Terminal showing a mode 600 file changing from the normal user to root ownership and then returning permission denied](screenshots/ownership-access-test-part-1.png)

The mode remained `600`, but `cat ownershipt.txt` returned `Permission denied` to my normal user. I restored the original ownership and access returned.

```bash
sudo chown veyronshade:veyronshade ownershipt.txt
```

![Terminal showing ownership restored to the normal user and successful file access](screenshots/ownership-access-test-part-2.png)

This was the key result:

> The permission bits did not change. The user's identity receiving the owner's permissions changed.

The first screenshot also contains an earlier mistyped filename that returned `No such file or directory`. I corrected the path before running the ownership test; the later `Permission denied` result is the relevant access outcome.

For safety, this principle should be tested on a disposable file or directory not by changing ownership of a real home directory. Curiosity got the better of me during an earlier experiment, but I would not repeat this on a real home directory. A disposable test file or directory is the safer approach. 😅

## 8. How this transfers to L1 SOC work

These exercises gave me a foundation for asking better questions when access or Linux file state appears unusual:

- Which user is performing the action?
- Who owns the file or directory?
- Which permission class applies: owner, group, or others?
- Were the permission or ownership values changed?
- What access did the change enable or remove?
- Is the change expected for this artifact and environment?

At my current level, I can use identity, ownership, and basic permission information to reason about an access result. I am not presenting these command exercises as SOC investigation experience.

## 9. Mistakes that improved my understanding

The mistakes and unexpected results were useful parts of the learning process:

- A wrong relative path taught me that `No such file or directory` can be a path problem.
- Redirecting output from a location where my user lacked permission produced `Permission denied` and connected filesystem location to access rights.
- Initially translating only the `x` in a directory permission set made me revisit the full `r-x` triplet rather than describing only one bit.
- A mistyped ownership-test filename produced `No such file or directory`; correcting the filename separated a path error from the genuine permission failure that followed.


## 10. Scope and current limitations

This repository represents beginner Linux foundations. It does **not** claim competence in:

- Linux system administration or hardening
- Access control lists, SUID, SGID, sticky-bit administration, or Linux capabilities
- Privilege escalation
- Advanced user or group administration
- Advanced process, service, or log analysis
- Advanced regular expressions, `find` filters, pipes, or text-processing pipelines
- Recursive ownership administration

It also does not claim completion of the entire TryHackMe Linux Fundamentals Part 1 room. It documents selected exercises and competencies that I genuinely completed and verified.

## 🔗 Additional Resources

- [Linux Fundamentals Part 1](https://tryhackme.com/room/linuxfundamentalspart1)
- [Linux Fundamentals Part 2](https://tryhackme.com/room/linuxfundamentalspart2)
- [Hackademy](https://hacka-demy.thinkific.com/)

---

*Write-up by: Precious Ajibola*