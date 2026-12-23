# AI Instructions

Use the `worktree-workflow` skill for the shared issue and Worktrunk
workflow. Read `~/git/worktree/AGENTS.md` for its scope and machine setup.

## This repository

- Check: run `pdflatex tlc-article.tex` twice.
- Default branch: `master`
- Worktree scripts: `~/git/worktree/bin`
- Worktrunk project config: `~/git/worktree/.config/wt.toml`
- There is no dev server; `worktree-server stop` exits 0 when there is no
  `bin/stopservers` script.

The guide in `doc/tlc-article.pdf` is the committed result. A PDF written
beside `tlc-article.tex` is a local check product.
