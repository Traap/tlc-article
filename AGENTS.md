# AI Instructions

Read `~/git/worktree/AGENTS.md` and follow it.

The branch is `issue/<number>-<lowercase-slug>`. The directory is
`worktrees/<number>`. The tmux window is `issue#<number>`.

The check is `pdflatex tlc-article.tex` run twice. The default branch
is `master`. The worktree commands are `~/git/worktree/bin` and the
hooks are `~/git/worktree/.config/wt.toml`. This checkout does not keep
a copy of either. It has no dev server, so `worktree-server stop` finds
no `bin/stopservers` and exits 0.

The guide in `doc/tlc-article.pdf` is the committed result. A PDF written
beside `tlc-article.tex` is a local check product.
