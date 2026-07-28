# git-local-write

**git may read and modify this repository. It cannot publish anything.**

```bash
nono pull nolabs-ai/git-local-write
nono run --profile git-local-write -- git commit -m "fix parser"
```

This is the tier most coding agents should run. The agent can stage, commit,
branch, merge, and stash. It cannot reach a remote, so nothing it does leaves the
machine until a human pushes. The blast radius of a prompt injection is one
working copy and a reflog.

## The four questions

### 1. What does this tool execute that is not itself?

**Nothing.** No `exec_paths`, same as `git-local-read`.

This matters more here than in the read tier, because this tier grants `fs_write`
on `@git:common-dir`, which contains `.git/hooks/`. The agent can write
`.git/hooks/pre-commit`. It cannot make git run it: the Landlock execute layer is a
closed allowlist and the workspace is not in it
(`crates/nono-cli/src/tool-sandbox/platform/linux.rs:3332`).

Write access to a hook directory is not the same as execution. The separation
between the two layers is what makes this tier safe to hand to an agent.

### 2. What is the generic escape hatch?

Same as the read tier: configuration. See `deny-corpus/git.json`. The corpus rules
are carried verbatim here because `invocation_policy` does not inherit.

### 3. What config can redirect it?

Same controls as the read tier, and one addition worth understanding. `fs_write` on
`@git:common-dir` includes `.git/config`, so the agent can write repository-local
config. That is acceptable because `@git:config-files` only ever grants read access
to global and system scopes, and because anything local config names still cannot
be executed.

### 4. How much may it print?

1 MiB stdout, 256 KiB stderr, truncating.

## Known issue: repositories that already have hooks

If the repository has an executable `.git/hooks/pre-commit`, git will attempt to
run it and the kernel will refuse. Whether git then skips the hook or aborts the
commit is **untested**. The `pending` row in `expectations.tsv` tracks this.

If testing shows git aborts, the fix is to point `core.hooksPath` somewhere inert
through the environment rather than to grant execute:

```json
"set_vars": {
  "GIT_CONFIG_COUNT": "1",
  "GIT_CONFIG_KEY_0": "core.hooksPath",
  "GIT_CONFIG_VALUE_0": "/dev/null"
}
```

That is deliberately not in `policy.json` yet. `GIT_CONFIG_*` precedence over
repository-local config is believed correct but has not been verified against a
pinned git version, and this library does not ship unverified controls. Verify,
then add it, then move the `pending` row to `allowed`.

Do not solve this by adding the hooks directory to `exec_paths`. That grants
execute on a directory this tier also grants write to, which is the one
combination `nono-corpus-check` rejects outright.

## What this tier deliberately does not do

- No network, in any form.
- No credentials.
- `git branch -D` and `git branch -d` stay denied. Only `branch -c` is allowed.
  Deleting a branch is cheap to do by hand and expensive to undo from a transcript.
- `git rebase` is not in the allow list. Interactive rebase needs an editor, which
  is pinned empty, and non-interactive rebase rewrites history. Add it in a fork if
  your workflow needs it, and add expectations rows when you do.
- `git remote add` is denied. A tier with no network has no business editing
  remotes, and allowing it here would silently widen the next tier that extends
  your fork.

## Conformance

```bash
./check
./check
```
