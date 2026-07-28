# git-local-read

**git may inspect this repository. It cannot change it, reach the network, or run anything.**

```bash
nono pull nolabs-ai/git-local-read
nono run --profile git-local-read -- git log --oneline -20
```

Use this tier for review agents, changelog generation, blame analysis, and anything
that reads history and reports back. If your agent needs to commit, you want
`git-local-write`. If it needs a remote, you want `git-fetch-ssh` (not yet released).

## The four questions

### 1. What does this tool execute that is not itself?

**Nothing.** This tier grants no `exec_paths`.

That is the whole security claim, and it is enforced by the kernel rather than by
this file. nono stacks a second Landlock layer restricting execute to a closed
allowlist, because `AccessMode::Read` maps to `AccessFs::Execute` and a bare
`fs_read` would otherwise grant exec on every binary in the workspace
(`crates/nono-cli/src/tool-sandbox/platform/linux.rs:3332`). With no `exec_paths`,
a `.git/hooks/pre-commit` the agent wrote is not executable. A `core.pager`
pointing at a workspace script is not executable. Neither is `/bin/sh`.

Local git subcommands are built into the git binary, so nothing here needs an
execute grant. That is why the read tier can make an absolute claim the higher
tiers cannot.

### 2. What is the generic escape hatch?

git's escape hatch is configuration, not a subcommand: `-c`, `--config-env`,
`--exec-path`, and `GIT_CONFIG_COUNT`/`KEY`/`VALUE` all inject config that can name
a program for git to run. `core.pager`, `core.hooksPath`, `core.sshCommand`,
`diff.*.textconv`, and `filter.*.clean` are the payload.

The argv rules in the deny corpus catch the readable forms. They are not the
control. `match` and `invocation_policy` perform no git-specific normalization, so
`--exec-path=/tmp/evil` as a single token does not match a `contains` rule for
`--exec-path`. The control is question 1: whatever config names, the execute layer
will not run it.

### 3. What config can redirect it?

`@git:config-files` expands to global and system scoped config only. Repository
local and worktree scopes are deliberately excluded, so a checkout cannot grant
itself host filesystem access through its own `.git/config`.

The session environment is agent-influenced, so no `GIT_*` variable passes through
`allow_vars`. The ones that matter are pinned inert with `set_vars`: `GIT_PAGER`,
`PAGER`, `GIT_EDITOR`, `EDITOR`, `GIT_TERMINAL_PROMPT`, `GIT_OPTIONAL_LOCKS`.

### 4. How much may it print?

1 MiB of stdout, 256 KiB of stderr, both truncating. `git log -p` across a large
history is exfiltration through a channel every other rule in this file permits.
Output is a capability.

## Known sharp edge

`invocation_policy.argv.prefix` anchors at `argv[1]`, so `git --no-pager log` does
not match a rule for `["log"]`. Agents emit that form constantly. This tier lists
the `--no-pager` variants explicitly. If you fork this template and add a
subcommand, add its `--no-pager` twin or the agent will hit a confusing denial.

## What this tier deliberately does not do

- No write access. `git add`, `git commit`, `git checkout` are all denied.
- No network. There is no `network` block at all, so `fetch`, `pull`, `push`, and
  `ls-remote` fail before any credential question arises.
- No credentials.
- `git config` is denied in every form, including reads. Reading config is safe;
  the subcommand is denied because `prefix: ["config"]` cannot distinguish
  `config --get` from `config --global`. If you need config reads, narrow it with
  `exact` rather than widening the corpus rule.

## Conformance

```bash
./check
./check
```

See `expectations.tsv` for the full assertion set. One row is `pending`: the
single-token `--exec-path=` form is not expressible as an argv assertion, and
`nono why` cannot yet reach the execute layer to prove the kernel denies it.
