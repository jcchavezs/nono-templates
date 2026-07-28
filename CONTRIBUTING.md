# Contributing a template

Six steps. Copy and paste them.

At the end of this page is what you get for it, and it is a real role in the nono
project rather than a badge.

---

## What a template is

One tool, at one level of authority, with a name that says what the tool **cannot**
do and a file that proves it.

`git-local-write` means git can commit and cannot push. `git-local-read` means it
cannot even commit. Same tool, two templates, because an agent that reviews code
and an agent that publishes need different policies.

You are not writing a config file. You are writing a claim, and `./check` is what
makes the claim testable.

---

## Step 1: Pick a tool and a tier

Take a tool your agent uses and one level of authority for it. Narrow is better.
A template that does one thing is easy to review and easy to trust.

Good names, because each one states a limit:

- `docker-read` — inspect containers, cannot run or build
- `npm-install` — install from the lockfile, cannot run arbitrary scripts
- `psql-readonly` — SELECT only
- `terraform-plan` — plan, cannot apply
- `aws-describe` — read the account, cannot mutate it

Check the [open issues](../../issues) first; some are already requested.

## Step 2: Scaffold it

```bash
./new-template docker-read
```

That writes `docker-read/` with `policy.json`, `expectations.tsv`, and `README.md`
already filled in: the macOS baseline, a closed environment allowlist, a stdout
ceiling, and the deny corpus for that tool if one exists.

You are starting from a working file, not a blank one.

## Step 3: Run it and let it fail

This is the actual method. Do not read the schema and write JSON.

```bash
nono run --allow-cwd --profile ./docker-read/policy.json -- docker ps
```

It will fail, and nono will tell you exactly why:

```
Sandbox denial: 3 paths blocked.
  /var/run/docker.sock (read)
  ...
Fix flags: --read-file /var/run/docker.sock ...
```

Those denials are your requirements list. Add what the tool genuinely needs to
`policy.json`, run again, repeat until it works.

Three rules while you do this:

- **Grant files, not directories.** `fs_read_file` over `fs_read` wherever you can.
- **Never grant `$HOME`.** nono refuses it anyway, because its own state lives
  there.
- **Add a grant because a run failed, not because you think it might be needed.**

If a denial names something at the session layer, it usually needs to be in **both**
`filesystem` at the top of the profile and the command's `sandbox`. The command
sandbox cannot widen the session, so a grant in only one place does nothing.

## Step 4: Write down what it refuses

Open `expectations.tsv` and list what should be allowed and what should be denied.
Tab separated, one claim per row:

```
command	docker ps	allowed	inspection
command	docker run -it ubuntu bash	denied	this tier does not execute
command	docker exec -it web sh	denied	container exec is remote code execution
```

Every "it cannot do X" in your README needs a row here. A claim with no row is a
claim nobody tested.

## Step 5: Check it

```bash
./check docker-read
```

Two things run. The deny corpus check confirms your tier carries the rules every
tier of that tool must have. The conformance run evaluates every row in your
expectations file against the actual policy.

Both must pass. If a row fails, either the policy is wrong or the claim was.

## Step 6: Open a pull request

Fill in the TODOs in your README, then:

```bash
git checkout -b docker-read
git add docker-read
git commit -m "docker-read: inspect containers, cannot run or build"
git push origin docker-read
```

A maintainer reviews against one question: **does the name match the claim?** Your
expectations file answers it, which is why review is fast.

---

## What you get

**Three merged templates makes you eligible for nomination as a nono Reviewer.**

That is not a badge. It is a defined role in the project's
[GOVERNANCE.md](https://github.com/nolabs-ai/nono/blob/main/GOVERNANCE.md):

> A reviewer has demonstrated sustained, high-quality contributions and is trusted
> to review pull requests in their area of expertise.

Reviewers are listed in `CONTRIBUTORS.md`, are trusted to review pull requests in
their area, and are the pool maintainers are nominated from. The nomination is made
by any maintainer and confirmed by lazy consensus over five business days.

The bar in governance is three merged pull requests of meaningful scope. A merged
template is exactly that: it is reviewed, it is tested, and other people run it.

Along the way:

- **Your first merged template** puts you in `CONTRIBUTORS.md`.
- **Every template** carries your name in its README as the author.
- **Findings count too.** Writing templates against nono is how five defects in
  nono itself were found. If yours turns up a bug, that is a contribution in its
  own right and it is credited as one.

---

## Smaller ways in

If a whole template is too big a first step, all of these are real pull requests:

- **Add an assertion.** Find a claim in an existing template's README with no row
  in its `expectations.tsv` and add one.
- **Resolve a `pending` row.** Some claims are marked untestable. If tooling has
  caught up, convert it to a real assertion.
- **Add a tier to a tool that already has one.** `git-local-read` and
  `git-local-write` exist; `git-fetch` does not.
- **Write a deny corpus.** For a tool with no `deny-corpus/<tool>.json`, the set of
  things every tier must refuse is a genuinely useful contribution on its own.

---

## Reference

The four questions every template README answers, in order:

1. **What does this tool execute that is not itself?** Most tools run other
   programs. The answer becomes `exec_paths` or a chained command edge. "Nothing"
   is the strongest answer.
2. **What is its generic escape hatch?** `gh api`, `kubectl --raw`, `docker exec`.
   One subcommand that reaches the underlying API makes a subcommand allowlist
   decorative.
3. **What config can redirect it?** git config, kubeconfig `exec` plugins. Do not
   grant write access to it, and keep `allow_vars` free of wildcards.
4. **How much may it print?** A tool that prints without bound can exfiltrate
   through a channel your other rules permit.

Full field reference:
[Sandboxed Tool Execution](https://nono.sh/docs/cli/features/tool-sandbox).
