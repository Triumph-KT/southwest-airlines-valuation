# Work routine

## Start

```bash
cd ~/projects/southwest-airlines-valuation
source .venv/bin/activate
git status
git pull
```

The prompt should start with `(.venv)`.

## Work

| Task | Command |
|---|---|
| Edit a file | `nano src/file.py` (save: Ctrl+O, Enter. Exit: Ctrl+X) |
| Run a script | `python src/file.py` |
| Peek at a CSV | `less -S data/raw/bts/file.csv` (quit: q) |
| Add a library | `pip install name`, then `pip freeze > requirements.txt` |

## Save (after each finished piece of work)

```bash
git status
git add .
git commit -m "Say what changed"
git push
```
**Milestone (data, analysis, model, dashboard):** branch and pull request

```bash
git switch main
git pullgit switch -c milestone-name     # once, at the start

git add .                        # repeat as you work
git commit -m "Say what changed"

git push -u origin milestone-name   # when finished
gh pr create --fill
gh pr diff
gh pr merge --squash --delete-branch
```

Before `git add`, check the `git status` list:

- No passwords or keys (keep them in `.env`)
- No large data files

## Finish

```bash
git status        # should say: nothing to commit, up to date
deactivate
```

## If something breaks

| Problem | Fix |
|---|---|
| `ModuleNotFoundError` | `source .venv/bin/activate` |
| `.venv` is broken or missing | `python3 -m venv .venv`, activate it, `pip install -r requirements.txt` |
| `git: 'repo' is not a git command` | Use `gh`, not `git` |
| GitHub asks me to sign in | `gh auth login` |

## Nano keys

| Action | Keys |
|---|---|
| Save | Ctrl+O, then Enter |
| Exit | Ctrl+X |
| Search | Ctrl+W |
| Start selecting | Alt+A, then arrow keys |
| Copy selection | Alt+6 |
| Cut line or selection | Ctrl+K |
| Paste | Ctrl+U |
| Paste from outside nano | Ctrl+Shift+V |
| Undo / redo | Alt+U / Alt+E |
| Go to top / bottom | Alt+\ / Alt+/ |
| Go to line number | Ctrl+_ |
