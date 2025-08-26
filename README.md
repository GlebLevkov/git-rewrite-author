## git-rewrite-author

A CLI utility to rewrite commit author and committer information using git-filter-repo.

This script will replace any of the specified old names/emails with the correct ones.

## Installation

### Linux / Macos
```bash
git clone https://github.com/GlebLevkov/git-rewrite-author.git
cd git-rewrite-author
sudo sh ./install.sh
```

## Usage
```bash
Usage: git-rewrite-author [OPTIONS]

A CLI utility to rewrite commit author and committer information using git-filter-repo.

This script will replace any of the specified old names/emails with the correct ones.

Required Arguments:
  --correct-name <name>      The correct name to set for the author/committer.
  --correct-email <email>    The correct email to set for the author/committer.

Options (at least one is required):
  --old-emails <emails>      A comma-separated list of old emails to replace.
                             (e.g., "mail1@example.com,mail2@example.org")
  --old-names <names>        A comma-separated list of old names to replace.
                             (e.g., "Old Name,Another Name,Имя Кириллицей")

Other Options:
  -h, --help                 Show this help message and exit.

Example:
  git-rewrite-author \
    --old-emails "kek1@old.com,kek2@old.com" \
    --old-names "Lol Kek,Cheburek,Кириллица Уааа" \
    --correct-name "Gleb Levkov" \
    --correct-email "chebupele@new.com"
```

