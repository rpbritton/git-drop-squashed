# git-drop-squashed

Clean up feature branches after squash merges.

## Problem

After squash-merging a PR, your branch still has the old commits. Next PR shows duplicates because Git doesn't recognize them (different SHA).

```mermaid
gitGraph
    commit
    branch feature
    commit id: "A"
    commit id: "B"
    checkout main
    commit id: "Squash(A+B)" type: HIGHLIGHT
    checkout feature
    commit id: "C"
```

Next PR shows A, B, C instead of just C. This tool auto-drops A and B.

## Install

```bash
chmod +x git-drop-squashed
ln -s "$(pwd)/git-drop-squashed" ~/.local/bin/git-drop-squashed
```

Now call as `git drop-squashed`.

## Usage

```bash
git drop-squashed --squash-ref <commit>                    # clean current branch
git drop-squashed --squash-ref <commit> --branch feature   # clean specific branch
```

Rebases onto the squash commit. For newer commits from main, do `git rebase main` afterward.
