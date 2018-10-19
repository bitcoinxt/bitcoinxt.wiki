Collection advanced use of git when working on Bitcoin XT

## When rebasing chained PRs
If you've built your PR's on top of other PR's, that later were merged, it may be more efficient to do do a _interactive rebase_. This allows you to remove the commits that are already merged into master. Otherwise, you'll may end up doing pointless merge conflict resolutions.

`rebase -i master`

## When cherry-picking

### See history across renames, by default

By default, git history stops at a rename. To see past it, you have to explicitly do `git log --follow <file>`.

To make `--follow` the default behavior, do this:
```
git config --global log.follow true
```

### See history of a deleted file

```
git log --all --full-history -- <path-to-file>
```

[More tips for working with deleted files](https://stackoverflow.com/a/7203551/1745500)

### Find a deleted line

This will find when a line was introduced and/or removed in a file:
```
git log -S <what> <file>
Example:
git log -S "unsigned int nSigOps" src/txmempool.h
```

### Picking from a renamed file
If the remote repo has renamed a file, a simple cherry pick may show the file as `deleted by us`. Abort the cherry pick (`git cherry-pick --abort`) and try with a lower rename threshold:

```
git cherry-pick <commit> -X rename-threshold=25% 
```
### Cherry-pick a single file from a commit
`git show <commit> -- <file> | git apply -`

If there is a conflict, the above will fail. You can then do
`git show <commit> -- <file> | git apply --reject -`

The conflicts will go into a `.rej` file and you will have to apply those manually.

Remember to commit with `--author` to keep attribution.

### Show divergent commits affecting a path set

`git log --no-merges source_branch...dest_branch my/firstpath my/secondpath`

Only post-fork commits are shown and the branches need not be in the same repository. Slightly more [here](https://stackoverflow.com/questions/19821749/git-cherry-pick-or-merge-specific-directory-from-another-branch).


## Maintainers

### Rebasing someone else's PR, but keep committer attribution

If you want to keep committer attribution (note: not author attribution), such as when rebasing a PR that has cherry-pick by someone else, you can temporarily change committer using environment variables:

Example:
```
GIT_COMMITTER_NAME="John Doe" GIT_COMMITTER_EMAIL=john@example.org git commit --amend
```

To see original committer string use: `git log --pretty=full`

