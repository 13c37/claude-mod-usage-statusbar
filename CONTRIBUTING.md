# contributing

fork of [shiqkuangsan/claude-mod-usage-statusbar](https://github.com/shiqkuangsan/claude-mod-usage-statusbar), a usage band for claude code. what it does: `README.md`; upstream's release steps: `RELEASING.md` (chinese).

## git and prs

- work on a branch, open a pr, squash-merge it once the tests pass locally (there is no ci; title = pr title), then delete the branch.
- lasting decisions go into this file or `docs/` in the same pr that makes them.

## writing style: lowercase only

everything written in this repo is lowercase: commit messages, pr titles and bodies, issue and review comments, readmes and other docs, headings.
- keep the original case only where changing it would break something: code, identifiers, file names and paths, commands, env vars, urls, and anything inside `backticks` or code blocks.
- commits: conventional commits, lowercase subject, e.g. `fix(scope): short imperative summary`.
- upstream's existing text and code comments keep their style, so upstream changes merge cleanly.

## repo-specific rules

- keep the diff to upstream small; pull its releases in from the `upstream` remote.
- test: `claude plugin test .` and `claude plugin validate .`.
- every change users should get needs a higher `version` in `.claude-plugin/plugin.json` (updates are skipped otherwise) and an entry in both changelogs.
- the marketplace name stays `claude-mod-usage-statusbar`: the saved settings and spend are stored under it.
- decision: the 5h and 7d rings show the newest reading of any session, not the session's own. with several accounts on one config folder they can show another account's limits; accepted.
- decision: the `line` layout gives up space in this order: reset times of saved readings, then one row for two, then the limits stacked at the right under each other. a ring never wraps to the left on its own.
