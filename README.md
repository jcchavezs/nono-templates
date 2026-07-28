# nono tool templates

Ready-made [nono](https://nono.sh) command policies for the tools your agent
delegates to.

Your agent calls `git`. What can `git` do?

Each template scopes one tool at one level of authority. The name states what the
tool **cannot** do, and `expectations.tsv` proves it.

```bash
nono run --profile ./git-local-write/policy.json -- git commit -m "fix parser"
```

## Templates

| Template | git may | git may not |
|---|---|---|
| [`git-local-read`](git-local-read/) | read the repository: `log`, `diff`, `status`, `blame` | write anything, reach the network, execute anything |
| [`git-local-write`](git-local-write/) | stage, commit, branch, merge, stash | reach the network, execute anything |

`git-local-write` is the one most coding agents should run. The agent can commit;
it cannot publish. The blast radius of a prompt injection is one working copy and
a reflog.

## Try it

Requires [nono](https://nono.sh) 0.69.0+ and Python 3.6+. Nothing else.

```bash
git clone https://github.com/nolabs-ai/nono-templates
cd nono-templates
./check
```

Then run something:

```bash
cd /path/to/your/repo
nono run --allow-cwd --profile ~/nono-templates/git-local-read/policy.json -- git log --oneline -10
nono run --allow-cwd --profile ~/nono-templates/git-local-read/policy.json -- git commit -m nope   # denied
```

## What makes these different from a config file

Three things, and the third is the one that matters.

**The unit is one tool at one tier, not one tool.** There is no such thing as a git
policy. A policy for an agent that reviews code and one for an agent that publishes
are different security artifacts, separately named and separately auditable.

**Every claim is executable.** `expectations.tsv` is a list of invocations and the
decision each should get. `./check` runs them against `nono why`. A README claim
with no matching row is a claim nobody tested.

**Write access to a directory is not permission to run what is in it.** Both tiers
grant zero execute paths. nono enforces execution with a closed allowlist separate
from the filesystem grants, so a `.git/hooks/pre-commit` the agent wrote is not
executable even in a tier that can write it. That separation is the whole point;
everything else here is bookkeeping around it.

## Verified

| | `git-local-read` | `git-local-write` |
|---|---|---|
| `nono profile validate` | pass | pass |
| Deny corpus | pass | pass |
| Conformance | 22/22 | 24/24 |
| Executed under `nono run` | macOS | macOS |

Tested on macOS with nono 0.69.0. Linux verification is in progress; the policies
are platform-neutral but nothing here has been executed on Landlock yet.

One assertion in each tier is marked `pending`: those are claims the tooling cannot
currently express. They print as untested rather than passing silently.

## Contributing

Answer four questions about your tool, in this order, and you have written a
template:

1. **What does this tool execute that is not itself?** Most tools run other
   programs. The answer becomes `exec_paths` or a chained command edge, or ideally
   nothing at all.
2. **What is its generic escape hatch?** `gh api`, `kubectl --raw`. For anything
   authenticating through a proxy credential, that layer is the real boundary and
   the subcommand allowlist is ergonomics.
3. **What config can redirect it?** git config, kubeconfig `exec` plugins. Do not
   grant write access to it, and close the environment: no wildcards in
   `allow_vars`.
4. **How much may it print?** Set `sandbox.stdio`. A tool that prints without bound
   can exfiltrate through a channel your other rules permit.

Then name the tier by what it cannot do, write the expectations file, and open a
pull request. `./check` must pass.

Good first templates: `docker`, `npm`, `terraform`, `psql`, `aws`.

## License

Apache-2.0, matching nono.
