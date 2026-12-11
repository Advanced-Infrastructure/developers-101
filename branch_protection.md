# Branching and Promotion (backend)

**Promote features forward. Never promote environments backwards.**

Every change starts on its own branch cut from `master`, and you raise one PR: into `dev`.
From there, automation carries the change to `sit` and, if it's selected for the release, to that
release's pre-prod branch (e.g. `2.16.0-pre-prod`). Production is released only from the
pre-prod branch → `master`.

This page is the short version for developers. The source of truth is the
[Feature-Based Branching Strategy: Quick Guide](https://aitl.atlassian.net/wiki/spaces/TECH/pages/2955968521)
and its detail pages on Confluence. For commits, PR titles and descriptions, see the
[Pull Request Guidelines](./pr_guideline.md).

**Scope:** all backend (`be-*`) repositories. Frontend repositories cut their branches from the
latest `dev`, not `master`. Data team repositories keep their `DAT-<story_id>` branch names.

## Branches

| Branch | What it is | Rule |
| --- | --- | --- |
| `master` | Production | Protected. Changes arrive only from the release's pre-prod branch or `hotfix/*` (P1–P3 incidents) |
| `dev` | Development validation | `master` + features in development |
| `sit` | QA and SIT validation | `master` + features in SIT |
| `<x.y.z>-pre-prod` | Release candidate, e.g. `2.16.0-pre-prod` | Cut from `master` for each release. `master` + the features selected for it |
| `story/<TICKET>`, `bug/<TICKET>` | One Jira story or bug | Always cut from the latest `master`. Short-lived |
| `hotfix/<TICKET>` | Emergency production fix | Cut from `master`, incident process only |

`master`, `dev`, `sit` and the pre-prod branches are protected: no direct commits, no force
pushes, changes only through PRs and the automation.

## Naming

- `story/LM-12345` for a story, `bug/AI-2648` for a bug, `hotfix/LM-12345` for an emergency fix.
- Lowercase prefix, the Jira key exactly as in Jira, nothing else. **No environment segment**
  (`story/dev/...`, `bug/sit/...`) and no `feature/` prefix: one branch per ticket, whatever the
  environment.
- Allowed suffixes, only for these cases:
  - `story/LM-12345-api`: a sub-branch when several developers share one ticket. Its PR goes
    into `story/LM-12345`, never into an environment branch.
  - `story/LM-12345-dev-promotion` / `-sit-promotion`: a disposable branch for resolving a
    conflict with `dev` or `sit`, or for reverting a feature from `sit` (see below).

## The flow

```text
master
  │  git switch -c story/LM-12345
  ▼
story/LM-12345 ── build and test locally (LocalStack, local DBs, SQL validation)
  │
  ├──► dev               you raise the PR · repository owner approves · CI passes · Squash and merge
  │                      test on Dev against every acceptance criterion → Jira: Ready for SIT
  │                      add the squash commit to Deployment Instructions → Jira: SIT-Release
  ├──► sit               automation picks up SIT-Release tickets and cherry-picks their
  │                      Deployment Instructions commit(s) (temporary, see below)
  │                      SIT QA + Product QA
  └──► 2.16.0-pre-prod   if selected for the release: the same commit(s) are cherry-picked (temporary)
          ▼
       master ──► Production
```

**You raise one PR: into `dev`.** Automation takes the change to `sit` and the pre-prod
branch, and the release owner merges the pre-prod branch into `master`. Keep your branch until the
ticket is released, in case of rework. The only PRs you raise elsewhere are:

- a `-sit-promotion` branch into `sit`, when automation reports a conflict on `sit` (see [Conflicts](#conflicts));
- a `-sit-promotion` branch into `sit`, when a feature has to come out of `sit` (see [Reverting a feature from `sit`](#reverting-a-feature-from-sit));
- a P1–P3 `hotfix/*` into `master`, then into `dev`, `sit` and the pre-prod branch to back-propagate it (see [Incidents](#incidents)).

```bash
git fetch origin
git switch master
git pull --ff-only origin master
git switch -c story/LM-12345
git push -u origin story/LM-12345
```

## Deployment Instructions (for now)

> ⚠️ **Temporary workaround.** Cherry-picking commits into `sit`, and into pre-prod for
> production, is a temporary workaround. The release automation pipeline is being changed so that
> it picks up the PRs and moves them forward on its own. Once that's live you'll only raise the
> single PR into `dev`, with no commit to add. **All developers will be notified when it goes
> live**, and this page will be updated.

Until then, the automation takes your change to `sit` and pre-prod by **cherry-picking the
commit(s) listed in the Jira ticket's Deployment Instructions**, not by promoting your branch:

1. Merge your PR into `dev` with **Squash and merge**, so the PR lands as a single commit.
2. Test on Dev against every acceptance criterion, then move the ticket to **Ready for SIT**.
   This means Dev is done, but Deployment Instructions are still to be added.
3. Copy the squash commit's URL from the merged PR into the ticket's **Deployment Instructions**.
4. Move the ticket to **SIT-Release**. The automation picks up SIT-Release tickets and
   cherry-picks their commits onto `sit`.

Example, from [LM-12259](https://aitl.atlassian.net/browse/LM-12259):

```yaml
env: [dev, sit, prod]
client: [laep, ukpn]
commit:
  - url: "https://github.com/Advanced-Infrastructure/be-dataset-service/commit/6148d6c993d6060f83640dde1afe8228aca1bb13"
```

- `env`: the environments the change goes to.
- `client`: the clients it applies to.
- `commit`: the squash commit on `dev`. Use the full commit URL, not the PR URL.
- **Rework:** a later PR into `dev` for the same ticket adds its squash commit as another `- url:` entry.

## Never do this

- Cut a branch from `dev`, `sit`, a pre-prod branch, `legacy-dev` or `legacy-sit`. The one
  exception is a `-sit-promotion` branch cut from `sit` to revert a feature (see below).
- Merge `dev`, `sit` or a pre-prod branch into your feature branch.
- Merge `dev` → `sit`, `sit` → `master`, `dev` → `master`, or any environment into another.
- Rebase or force-push a branch once it has been merged into `dev`.

The PR check being rolled out looks at a branch's history, not just its name: a branch carrying
commits from `dev` or `sit` that aren't in `master` will fail it.

## Conflicts

| Your branch conflicts with | Do this |
| --- | --- |
| `master`, or a change already in production | `git merge origin/master` into your branch, test, push |
| A feature in `dev` that isn't in production yet | Resolve on a disposable branch cut from **your ticket branch, not from `dev`**: `git switch -c story/LM-12345-dev-promotion origin/story/LM-12345`, `git merge origin/dev`, resolve, push, raise the PR from it into `dev`. Never merge it back into your original branch |
| `sit`, when automation reports a conflict there | The same, against `sit`: `git switch -c story/LM-12345-sit-promotion origin/story/LM-12345`, `git merge origin/sit`, resolve, push, raise the PR from it into `sit`. Never merge it back into your original branch |
| Unsure | Stop and ask the repository owner or DevOps. Don't force anything |

## Rework

| The change is… | Do this |
| --- | --- |
| Not released yet | Same ticket, same branch. Push the fix, raise a new PR into `dev`, squash-merge it and add its commit to the Deployment Instructions |
| Already released | New bug ticket and a new `bug/<TICKET>` branch from the latest `master`, linked to the original |

## Reverting a feature from `sit`

If a feature fails SIT and has to come out (not just be fixed), revert it through a PR. Never push
to `sit`, and never force-push.

1. In Jira, move the ticket back (e.g. to **Rework Required**) so it isn't selected for the
   release. Automation only picks up tickets in SIT-Release.
2. Find what to revert on `sit`. Don't search for the ticket key in commit messages: cherry-picked
   commits keep their original subject, which may name a different ticket. Use either:

   ```bash
   # the automation merge for the ticket (revert this one with -m 1)
   git log origin/sit --merges --oneline --grep "promote/sit/.*/LM-12345"
   # or the commit itself, by the dev SHA in the Deployment Instructions (automation uses -x)
   git log origin/sit --oneline --grep "cherry picked from commit <dev sha>"
   ```
3. Check that nothing later on `sit` depends on it:
   `git log --oneline <sha>..origin/sit -- <files it changed>`. If another ticket builds on it,
   stop and ask the repository owner.
4. Revert on a disposable branch cut from `sit`. This is the only case where a branch is cut
   from `sit`. If an old `-sit-promotion` branch for the ticket still exists, delete it first
   (they're thrown away after merge):

   ```bash
   git fetch origin
   git switch -c story/LM-12345-sit-promotion origin/sit
   git revert -m 1 <sha>        # drop -m 1 if it isn't a merge commit; newest first if several
   git push -u origin story/LM-12345-sit-promotion
   ```

   Open the PR into `sit`. The repository owner approves it, and QA is told.
5. Remove the commit from the ticket's Deployment Instructions, so automation doesn't pick it up
   again when the ticket next moves to SIT-Release.
6. Leave `dev` as it is, unless the feature is dropped completely. To bring it back to `sit`
   later, add the commit to the Deployment Instructions again.

If the revert conflicts, or you're not sure what depends on it, ask DevOps. Don't force it.

## Incidents

- **P1–P3:** `hotfix/<TICKET>` from `master` → `master` → Production, then back-propagate the fix to
  `dev`, `sit` and the current pre-prod branch through PRs. The developer on the incident owns the
  back-propagation.
- **Everything else:** the normal flow through `dev` and `sit`. After SIT QA, automation
  updates the pre-prod branch and `master`.

## Repository owners: checking for drift

`dev` and `sit` are meant to differ: each is `master` plus a different set of features. Drift is
anything that doesn't fit that picture. Check for it from time to time, and before a release:

```bash
git fetch origin
tickets() { git log --format='%s%n%b' "$1" | grep -oE '[A-Z][A-Z0-9]+-[0-9]+' | sort -u; }

# 1. Tickets on sit that aren't on dev
comm -13 <(tickets origin/master..origin/dev) <(tickets origin/master..origin/sit)

# 2. Changes in master that never reached dev or sit (e.g. a hotfix not back-propagated)
git log --oneline --no-merges --cherry-pick --left-only origin/master...origin/dev
git log --oneline --no-merges --cherry-pick --left-only origin/master...origin/sit

# 3. Commits on dev or sit with no ticket key
git log --oneline --no-merges origin/master..origin/dev | grep -vE '[A-Z][A-Z0-9]+-[0-9]+'
git log --oneline --no-merges origin/master..origin/sit | grep -vE '[A-Z][A-Z0-9]+-[0-9]+'
```

| Check finds | What it usually means | What to do |
| --- | --- | --- |
| A ticket on `sit` but not on `dev` | It was promoted under another ticket's Deployment Instructions, or it was reverted on `dev` only | Check the ticket's Deployment Instructions. If it shouldn't be on `sit`, [revert it](#reverting-a-feature-from-sit) |
| A change in `master` missing from `dev` or `sit` | A hotfix that wasn't back-propagated, or a false alarm: `--cherry-pick` compares patches, so a commit whose conflict was resolved differently shows as missing. Check the diff before acting | The developer on the incident raises the back-propagation PRs (see [Incidents](#incidents)) |
| A commit with no ticket key | Untraceable work (GitHub's "Apply suggestion" commits are fine) | Find the author and link it to a ticket, or revert it |

Tickets on `dev` but not yet on `sit` are normal: they're still in development.

Never fix drift by merging one environment branch into another, or with a force push. After each
release DevOps diffs `dev` against `master`, and leads and repository owners decide what's carried
forward (see [Releases, Hotfixes and Incidents](https://aitl.atlassian.net/wiki/spaces/TECH/pages/2956197889)
on Confluence). If you're not sure, ask DevOps.

## Reviews and approvals

- Every PR into `dev` needs the **repository owner's** approval (Primary, else Secondary, else
  Tertiary) and passing CI. A change across several repos needs each repo's owner.
- You own the quality of your change. Approval is a checkpoint, not a hand-over.
