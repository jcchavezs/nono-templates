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

## Contribute a template

Six steps, and the tooling does most of the work.

```bash
./new-template docker-read     # 1. scaffold it
```

```bash
nono run --allow-cwd --profile ./docker-read/policy.json -- docker ps
```

It fails, and nono prints exactly which paths it needed. Those denials are your
requirements list. Add them, run again, repeat until it works. Then write down what
it refuses in `expectations.tsv`, run `./check docker-read`, and open a pull
request.

Full walkthrough: **[CONTRIBUTING.md](CONTRIBUTING.md)**.

### What you get

**Three merged templates makes you eligible for nomination as a nono Reviewer**, a
defined role in the project's
[GOVERNANCE.md](https://github.com/nolabs-ai/nono/blob/main/GOVERNANCE.md):
listed in `CONTRIBUTORS.md`, trusted to review pull requests in your area, and the
pool maintainers are nominated from. Your first merged template puts you in
`CONTRIBUTORS.md`, and every template carries your name as its author.

Review is fast because it comes down to one question: does the name match the
claim? Your expectations file answers it.

### Templates we want

| Wanted | The limit its name should state |
|---|---|
| `docker-read` | inspect containers, cannot run or build |
| `npm-install` | install from the lockfile, cannot run arbitrary scripts |
| `psql-readonly` | SELECT only |
| `terraform-plan` | plan, cannot apply |
| `aws-describe` | read the account, cannot mutate it |

Smaller first steps, all real pull requests: add a missing assertion to an existing
template, resolve a `pending` row, or write a deny corpus for a tool that has
none.

## License

Apache-2.0, matching nono.
