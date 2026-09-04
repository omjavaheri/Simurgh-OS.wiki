# Contributing and CI

🌐 **English** · [فارسی](Contributing-and-CI-fa) · [Français](Contributing-and-CI-fr) · [العربية](Contributing-and-CI-ar)

The authoritative, always-current version of this page is
[`CONTRIBUTING.md`](https://github.com/omjavaheri/Simurgh-OS/blob/main/CONTRIBUTING.md)
in the repository root — if the two ever disagree, that file wins. This
page summarizes the flow and explains what each automation piece is doing
and why.

## The flow, end to end

```mermaid
flowchart LR
    A[Open an Issue] -->|label: bug/enhancement/hotfix| B["Branch auto-created\n(fix/ feature/ hotfix/ + issue #)"]
    B --> C[Push commits to the branch]
    C --> D[Open a PR into main]
    D --> E[CI runs: host build+test,\ncross-build matrix, QEMU boot tests]
    E --> F[Owner review + approval\nrequired via CODEOWNERS]
    F --> G[Merge]
    G --> H[Branch auto-deleted]
    G --> I[Release workflow tags\n+ publishes vX.Y.Z]
```

**No step is skippable by design.** `main` is branch-protected with
"Include administrators" on — nobody, including the repository owner,
pushes to it directly, ever.

## Starting work

Open a GitHub Issue and label it:

| Label | For | Branch prefix |
|---|---|---|
| `enhancement` / `feature` | a new capability or subsystem piece | `feature/` |
| `bug` / `fix` | an ordinary bug fix | `fix/` |
| `hotfix` / `urgent` / `critical` | an urgent fix (e.g. a broken `main`) | `hotfix/` |

The moment a matching label lands (from the repository owner or a
collaborator — this repo is public, so an outside label alone doesn't
trigger it), `branch-from-issue.yml` creates
`<prefix>/<issue-number>-<slugified-title>` off `main` and comments the
branch name back on the issue. Check that branch out; nobody hand-invents
branch names.

You can also create a branch by hand without filing an issue first — just
match the same prefix convention.

## Pull requests and merging

1. Open a PR from your branch into `main`.
2. `ci.yml` runs automatically: host build + test, a per-architecture
   cross-build matrix, and QEMU boot / fault-isolation tests for
   x86_64/aarch64/riscv64.
3. An approving review from the repository owner is required — enforced
   via `.github/CODEOWNERS` (`* @omjavaheri`) plus the branch-protection
   rule requiring it — before the merge button becomes available at all.
4. On merge: the head branch is deleted automatically, and
   `release.yml` waits for CI to report success on the new `main` commit,
   then tags and publishes a new GitHub Release, auto-incrementing the
   `PATCH` version (`v0.1.0` → `v0.1.1` → …) from the latest existing tag.
   A `MINOR`/`MAJOR` bump is a manual `git tag`; the next automatic release
   keeps incrementing `PATCH` from whatever tag is latest.

Write `Closes #<issue-number>` in the PR description so merging it also
closes the issue — a native GitHub behavior, nothing this repo's workflows
need to implement.

## Issue lifecycle

`issue-lifecycle.yml` handles two edges `branch-from-issue.yml` doesn't:

- **Closed issues are locked immediately** — the closest available
  approximation to "closed issues stay as a permanent record" (GitHub has
  no way to make an issue truly unreopenable, even for the owner; locking
  only restricts further comments/reopening).
- **A deleted issue's auto-created branch is deleted too** —
  "automatically delete head branches" only fires on a PR merge, so an
  issue removed before its branch ever reached a PR would otherwise leave
  that branch behind forever. The workflow searches all three
  `feature/<N>-`/`fix/<N>-`/`hotfix/<N>-` prefixes for the deleted issue's
  number and removes whatever it finds.

## Local setup: catch a `main` commit before you even try to push

Server-side branch protection only rejects a `push` — it cannot stop a
*local* commit made directly on your own local `main`, since git is
distributed and no server is involved in `git commit`. Point git at this
repo's tracked hooks once per clone to catch that locally, immediately:

```bash
git config core.hooksPath .githooks
```

`.githooks/pre-commit` then refuses any commit made while on `main`, with a
pointer back to the issue → branch → PR flow above.

## Coding conventions

Full detail lives in this project's local (not checked into git) working
notes, but the load-bearing rules that any PR reviewer will actually
enforce are:

- Every source file carries a header doc comment: Purpose, architecture
  reference, position in the system, safety/invariants.
- Every `unsafe` block needs a `// SAFETY:` comment explaining why it's
  sound.
- `panic = "abort"` workspace-wide — exactly one `#[panic_handler]`, living
  in the final binary crate, not in a `hal-<arch>` library.
- No `#[cfg(target_arch)]` above the HAL — architecture-specific code stays
  inside the `hal-<arch>` crates.
- Commits use prefixes that distinguish scaffold from real logic:
  `scaffold:`, `feat:`, `fix:`, `docs:`, `refactor:`, `test:`.
- Build and tests must be green before every commit (`cargo build` +
  `cargo test`, no new warnings).
