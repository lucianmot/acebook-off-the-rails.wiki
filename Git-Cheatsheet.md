Tidy up git branch refs. Delete refs to branches that don't exist on the remote.
```bash
git fetch --prune
```

Force delete a branch.
```bash
git branch -D branch_name
```

See graph of all commits and branches.
```bash
git fetch
git log --graph --oneline --decorate
```