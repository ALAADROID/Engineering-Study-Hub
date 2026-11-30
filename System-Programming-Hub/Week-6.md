
# Week 6 — Git Fundamentals

## 1. Version Control

**Version Control:** A systematic process of tracking and managing changes made to files over time.

It tracks:
- Additions
- Modifications
- Deletions

**VCS (Version Control System):** A system that manages file changes and maintains their history.

## 2. Types of Version Control Systems

### A. Local VCS
- Stores version history on one computer.
- Example: RCS.
- Limitation: Difficult collaboration and sharing.

### B. Centralized VCS (CVCS)
- Uses a central server to store repository history.
- Examples: CVS, SVN, Perforce Helix Core.
- Advantages: Centralized management and access control.
- Limitations: Server dependency and limited offline work.

### C. Distributed VCS (DVCS)
- Every developer has a complete local repository and history.
- Examples: Git and Mercurial.
- Advantages: Offline work, branching, merging, and collaboration.
- Limitations: Storage requirements, learning curve, and integration challenges.

**Git vs GitHub:**
- Git: Distributed Version Control System.
- GitHub: Online platform for hosting Git repositories and collaboration.

## 3. Common Git Commands

| Command | Purpose |
|---|---|
| `git init` | Initialize a repository |
| `git add` | Stage changes |
| `git commit` | Save a snapshot |
| `git log` | Display commit history |
| `git diff` | Compare changes |
| `git switch` | Switch branches |
| `git pull` | Fetch and integrate remote changes |
| `git push` | Upload commits to a remote repository |

## 4. Git Storage Concepts

**Snapshot:** Represents the state of tracked files at a particular point in time.

**Delta:** Difference between two versions of data. Git uses a snapshot-based model but can use delta compression internally.

**Hash Function:** Converts input data into a fixed-length hash value.

- Same input produces the same hash.
- Different input generally produces a different hash.
- Git traditionally uses SHA-1 for object IDs.

### Git Objects

1. **Blob:** Stores file contents.
2. **Tree:** Stores directory information and references to blobs or other trees.
3. **Commit:** Represents a snapshot and contains metadata such as tree, parent, author, committer, timestamps, and message.
4. **Tag:** Gives a meaningful name to a particular point in repository history.

**Commit Hash:** Identifies a commit and is calculated from its commit object content.

## 5. Three Main Git Areas ⭐

1. **Working Directory:** Contains project files and modifications.
2. **Staging Area (Index):** Contains changes selected for the next commit.
3. **Git Directory:** Stores repository data and commit history.

Workflow:

Working Directory → `git add` → Staging Area → `git commit` → Git Directory

## 6. The `.git` Directory

Created by `git init`.

Important entries:

- `HEAD`: Identifies the current branch or commit.
- `config`: Repository-specific configuration.
- `objects/`: Stores Git objects.
- `refs/`: Stores references such as branches and tags.
- `index`: Stores staging area information.
- `hooks/`: Contains Git hook scripts.
- `info/`: Additional repository information.
