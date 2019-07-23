## Introduction

During our time working on Acebook at Makers, we've all learned a lot about version control, via git. Here is a runthough of all the git knowledge we've built up. We created this on a very hot Tuesday, sitting in the Arts Bar, listening to some chilled out American classics.
  
  
  
<details><summary> As an Acebook Developer, I want to make sure other developers' merged code changes are included in my feature branch locally, so that I reduce the risk of merge conflicts when I've finished the work on my branch.</summary>

There are two ways to achive this:

* Merge - updates the local feature branch from master, adding a new commit.
* Rebase - updates the local feature branch from master, without adding a new commit.

We'll cover the first one here.

```bash
git fetch --all
git checkout master
git pull
git checkout <feature branch>
git merge master
```
</details>

<details><summary> As an Acebook Developer, I want to tidy up after I've finished with feature branches, so that they don't clutter up my laptop and GitHub.</summary>

Fetch with Prune - Tidy up local git branch refs. Delete refs to branches that don't exist on the remote.
Delete Local Branch - Get rid of any branches locally you don't need any more.

```bash
git fetch --prune
git branch -D branch_name
```
</details>

<details><summary> As an Acebook Developer, I want to see all the work that is going on across the project, so that I am aware of others branches and commits.</summary>

Commit Graph - graph of all commits and branches.

```bash
git fetch
git log --graph --oneline --decorate
```
</details>