<div align="center">

# 📁 File Backup System

### Explore file version history with an N-ary tree in C

![C](https://img.shields.io/badge/C-2563EB?style=for-the-badge&logo=c&logoColor=white) ![Data structure](https://img.shields.io/badge/Data_Structure-Tree-16A34A?style=for-the-badge) ![Project](https://img.shields.io/badge/Project-DSA-0F766E?style=for-the-badge)

[Overview](#overview) · [Operations](#operations) · [Design](#design) · [Limitations](#limitations)

</div>

## Overview

A menu-driven C project that models file versions as nodes in a tree. Parent and child links represent version history, making it possible to add, update, search, display and remove versions.

## Operations

| Action | What it does |
|---|---|
| Add version | Add a new version beneath a selected parent, up to the current child limit |
| Update version | Change a version's file name |
| Search version | Find a version by its number |
| Display tree | Show the version hierarchy with indentation |
| Delete version | Remove an eligible leaf version |

## Design

Each version node stores a version number, file name, parent pointer and child list. The project uses recursive depth-first search to find nodes and traverse the tree. Dynamic allocation and freeing are handled in C.

<details>
<summary>Current limits</summary>

- A node can have up to five child versions.
- Only leaf nodes can be deleted, and the root version is kept.
- Version history is not saved between program runs.

</details>

<details>
<summary>Project materials</summary>

- [Sample output](sample%20output.txt)
- [Project presentation](presentation.ppt.pptx)
- [Documentation folder](DOCS/)

</details>

## Technology palette

C · N-ary tree · Pointers · Dynamic memory · Recursion · Depth-first search

---

A data structures project for exploring version history and tree traversal.
