*This project has been created as part of the 42 curriculum by acamelo.*

# Piscine Shell 00 🐚

---

## Description
This project belongs to the Shell scripting and Unix system administration block of the Piscine at **42 Madrid**. The primary objective of **Shell 00** is to master essential command-line tools, file system permissions, Unix file manipulation, SSH authentication keys, version control using Git, and archive compression mechanisms.

Across these exercises (`ex00` to `ex08`), the module establishes fundamental knowledge required for operating efficiently within a POSIX-compliant terminal environment. Key concepts include managing symbolic links, modifying file timestamps and octal permission bits, crafting custom shell utilities (`ls`, `git`), building tarballs, and utilizing wildcard search parameters.

---

## Instructions

### Environment and Requirements
All scripts and files are designed to run natively on Unix/Linux systems (Bash/Zsh shells). The scripts use low-level shell commands and require appropriate execution permissions (`chmod +x`).

### Execution and Verification Process
To verify or test the exercises in this repository, follow these steps:

1. **Navigate into the target exercise folder:**
   ```bash
   cd ex06/

```

2. **Ensure proper execution permissions for script files:**
```bash
chmod +x git_commit.sh

```


3. **Execute the script or inspect the output:**
```bash
./git_commit.sh

```


4. **Archive extraction tests (for `ex02` / `ex03` tarballs):**
```bash
tar -tvf exo2.tar

```



---

## Algorithm Explanation and Justification

Unlike standard C programming modules, **Shell 00** focuses on **system-level operations, shell scripting pipelines, and environmental configurations**. Below is the technical breakdown and structural justification for each exercise:

### 1. Environmental Setup & File System Properties (`ex00` to `ex03`)

* **`ex00` (z):** Requires creating a plain text file containing the letter `Z` followed by a newline. It acts as an environment check file for automated grading systems.
* **`ex01` (.t / testShell00.tar):** Focuses on creating precise file permissions, hard links, symbolic links, and exact file timestamps (`touch -t`), packed into a tarball to preserve file metadata across environments.
* **`ex02` (exo2.tar):** Evaluates deep file system attributes. Requires modifying specific octal file permissions (`chmod`), ownership rules (`chown`), file sizes, modification dates, and symbolic links to match exact specification patterns before archiving into a `.tar` stream.
* **`ex03` (id_rsa_pub):** Focuses on secure network identity by generating an SSH public key (`ssh-keygen`), demonstrating fundamental knowledge of asymmetric cryptography used for secure repository access.

### 2. Custom Shell Utilities & Git Commands (`ex04` to `ex08`)

* **`ex04` (midLS):** Uses the `ls` command configured with specific flags (`-m`, `-t`, `-p`) to output a comma-separated list of directory contents sorted by modification date. It relies on native system file sorting rather than secondary scripting loops, maximizing performance at the OS level.
* **`ex05` (git_commit.sh):** Employs `git log` formatted with custom formatting placeholders (`--format="%H"` or `-n 5`) to retrieve the exact SHA-1 hashes of the last 5 commits in a Git repository.
* **`ex06` (git_ignore.sh):** Combines `git status` or `git check-ignore` with text processing pipelines (`grep`, `sed`, or `cut`) to discover all untracked files ignored by the current `.gitignore` ruleset.
* **`ex07` (b):** Involves patch files or binary diffing using tools like `patch` to modify target source files efficiently across different version trees.
* **`ex08` (clean):** Constructs a Unix `find` command pipeline searching recursively for temporary or backup files ending with `~` or starting/ending with `#`, pairing it with `-delete` or `xargs rm` to automatically clean workspace builds without touching valid source code.

---

## Resources

### Classic References and Documentation

* [Linux Programmer's Manual - TAR(1)](https://linux.die.net/man/1/tar): Detailed documentation on tape archiving, preserving permissions, and file metadata.
* [Linux Programmer's Manual - FIND(1)](https://linux.die.net/man/1/find): Specifications on searching file trees, evaluating wildcards, and executing clean-up actions.
* [Git Documentation - git-log](https://git-scm.com/docs/git-log): Reference for custom log formatting placeholders and commit history traversal.
* [OpenSSH Documentation](https://www.google.com/search?q=https://www.openssh.com/documentation.html): Guidelines on generating and managing SSH key pairs.

### Artificial Intelligence Deployment Statement

In compliance with the academic integrity rules of the 42 network, Artificial Intelligence tools were utilized exclusively for the following tasks during this project:

* **System Test Vector Generation:** AI was used to generate test directory trees with complex file permissions and timestamps to verify that the `exo2.tar` archive extraction accurately retained required metadata.
* **Command Pipeline Optimization:** AI provided syntax checks for edge cases involving `find` and `git` command combinations to ensure cross-platform compatibility across Linux and macOS shells.
* **Documentation Formatting:** AI assisted in structuring this `README.md` file using advanced Markdown specifications and technical software terminology.

```

```