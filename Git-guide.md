## Rewriting commit messages safely

This guide shows how to update commit messages locally and push them to GitHub safely. Commands assume macOS with zsh in this repository.

### 1) Inspect history

```bash
git log --oneline --decorate --graph -20
```

### 2) Create a safety backup branch

Always create a rollback point before rewriting history.

```bash
git branch backup/pre-rewrite
```

To restore later:

```bash
git reset --hard backup/pre-rewrite
```

### 3) Change the last commit message

```bash
git commit --amend
# edit the message in your editor, save, exit

# if already pushed, update remote history safely
git push --force-with-lease
```

### 4) Change messages for several recent commits (interactive rebase)

Choose how many commits back to edit (example: last 5):

```bash
git rebase -i HEAD~5
```

In the opened todo list:
- Change `pick` to `reword` for each commit whose message you want to edit.
- Save and exit. Git will pause at each commit for you to edit the message.

At each pause:

```bash
git commit --amend   # edit the message, save/exit
git rebase --continue
```

When finished, push safely:

```bash
git push --force-with-lease
```

#### Automate marking many commits for reword

To mark all of the last N commits for `reword` automatically:

```bash
N=20
GIT_SEQUENCE_EDITOR="sed -i.bak -e 's/^pick /reword /'" git rebase -i HEAD~$N
```

Git will then prompt you to edit each message sequentially.

### 5) Rewrite many messages across history

If you need to mass-update messages (e.g., fix a phrase everywhere), prefer `git filter-repo` over `filter-branch`.

Install (one time):

```bash
brew install git-filter-repo  # or: pipx install git-filter-repo
```

Example: replace a substring in all messages:

```bash
git filter-repo --force --message-callback '
def rewrite(msg):
    return msg.replace(b"Old text", b"New text")
return rewrite(message)
'

# Then push history safely
git push --force-with-lease
```

### 6) Safe push and collaboration tips

- Use `--force-with-lease` instead of `--force` to avoid overwriting others’ new commits.
- Coordinate with collaborators. Rewriting public history will require them to rebase/reset their local branches.
- If commits are widely shared, consider a new correcting commit instead of rewriting history.

### 7) Recovery and rollback

If anything goes wrong, you can reset back to the backup branch:

```bash
git reset --hard backup/pre-rewrite
git push --force-with-lease
```

If you forgot to make a backup, you can often find the old tip via reflog:

```bash
git reflog
# find the old commit id (e.g., abc1234)
git reset --hard abc1234
git push --force-with-lease
```

### 8) Quick checklist

- Create backup branch
- Run interactive rebase and amend messages
- Verify `git log --oneline`
- Push with `--force-with-lease`

That’s it—you’ve safely rewritten commit messages and updated GitHub.


