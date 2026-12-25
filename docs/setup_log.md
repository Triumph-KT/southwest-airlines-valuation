# Setup log

Project: Southwest Airlines Performance and Valuation
Set up on Debian, 25 December 2026.
Repo: https://github.com/Triumph-KT/southwest-airlines-valuation

## Steps, in order

### 1. Install the tools

Check what is already installed (changes nothing):

```bash
for p in git gh python3 python3-venv python3-pip libreoffice-calc; do
  if dpkg -s "$p" 2>/dev/null | grep -q '^Status: install ok installed'; then
    echo "installed: $p"
  else
    echo "MISSING:   $p"
  fi
done
```

Only `gh` was missing:

```bash
sudo apt update
sudo apt install -y gh
```

### 2. Create the project

```bash
mkdir -p ~/projects/southwest-airlines-valuation
cd ~/projects/southwest-airlines-valuation
mkdir -p data/raw/{sec,bts} data/processed sql src notebooks excel powerbi reports docs
touch README.md sql/.gitkeep src/.gitkeep notebooks/.gitkeep excel/.gitkeep powerbi/.gitkeep reports/.gitkeep docs/.gitkeep
printf '%s\n' '.venv/' '__pycache__/' '.env' 'data/raw/' 'data/processed/' '*.duckdb' '.ipynb_checkpoints/' > .gitignore
```

### 3. Set up Python

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install pandas duckdb requests openpyxl matplotlib jupyter
pip freeze > requirements.txt
python -c "import pandas, duckdb, requests, openpyxl, matplotlib; print('all good')"
```

### 4. Put it on GitHub

```bash
git config --global user.name "Triumph"
git config --global user.email "163454518+Triumph-KT@users.noreply.github.com"
git init -b main
git add .
git commit -m "Set up project structure"
gh auth login    # GitHub.com, HTTPS, Yes, web browser
gh repo create southwest-airlines-valuation --public --source=. --push
gh repo view --json visibility
```

This is the clean path. What actually happened is below.

## Mistakes and fixes

| Mistake | Fix |
|---|---|
| `.gitignore` had `data/proceed/` | `sed -i 's\|data/proceed/\|data/processed/\|' .gitignore` |
| Ran `git commit` before `git add .`, so nothing was committed | Ran `git add .`, then committed |
| Typed `git auth` and `git repo` | Used `gh auth` and `gh repo` |
| First commit carried my personal email | Set the noreply email, ran `git commit --amend --reset-author --no-edit` |
| First repo was private and held the old commit | Deleted it on GitHub, ran `git remote remove origin`, created it again as public |

## Decisions and why

| Decision | Why |
|---|---|
| Work in the terminal, not VS Code | My preference. The project does not depend on VS Code |
| Python virtual environment (`.venv`) | Keeps this project's libraries separate from the system |
| DuckDB for SQL | No server to run, handles large CSV files well |
| Keep data files out of Git | They are large and can be downloaded again |
| HTTPS, not SSH | `gh` handles sign-in, no keys to set up |
| Public repo | I want the work to be visible |
| Hide my email | Commit emails in a public repo can be read by anyone |

## Lessons learned

- `git` works on code and history. `gh` works on GitHub.
- Order matters: `git add`, then `git commit`, then `git push`.
- Run `git status` before committing.
- Read config files back with `cat` to catch typos.
- Set the noreply email before the first commit.
- Git tracks files, not folders. `.gitkeep` keeps an empty folder.

## Still open

- Power BI Desktop does not run on Linux. I need Windows or a virtual machine for the dashboard.
- Check the final Excel model in desktop Excel.
