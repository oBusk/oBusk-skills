---
name: review-updates
description: Investigate a pnpm project's dependency updates, pending or already applied — what changed, what breaks here, what we gain, and how to split the work. Use when asked to review, plan or assess updates, whether a bump needs code or config changes, or what a new version of a package means for this repo.
argument-hint: "[package [version] | PR | branch]"
---

# Review updates

Answer for this repo, not in general: every claim about impact points to our code,
our config or a command you ran. Read the notes before you judge a release; it's often
newer than what you know.

Most of the work is reading. Test everything together, once, and save individual attention
for the few updates that earn it.

## 1. List the updates

- **A package:** review only its family, up to the version I give or else the latest.
  `16.5` means the latest 16.5 patch. Start from the version we use now, or from the one
  before it if we're already on the target.
- **A PR or branch**, or uncommitted version changes: review those.
- **Otherwise**, everything pending: `pnpm outdated -r` and `pnpm audit`.

`outdated` and `audit` leave things out. Also look for:

- packages held by the update ignore list or `overrides` in `pnpm-workspace.yaml`, or by
  a note in `AGENTS.md`
- dependencies installed from a URL or git
- the newest patch of a pinned runtime (`devEngines`, `engines`, Docker, CI) within its
  major
- the majors in between, when `outdated` jumps past one

If the repo has its own update guide, follow it.

Take target versions from `pnpm outdated`, which leaves out releases that are too new for
`minimumReleaseAge`. `pnpm view` includes them, so check the publish date of a version you
found that way. The age is often set by a plugin in `configDependencies`, and
`pnpm config` doesn't show those values. A too-new version fails to install with
`ERR_PNPM_NO_MATURE_MATCHING_VERSION`, which names the cutoff: use an older version.

Packages that must move together (a framework and its plugins, a runtime and its types)
are one update from here on.

## 2. Read and triage

Read the release notes between our version and the target, and search our code and config
for what they touch. Then sort every update:

- **Routine:** patches, minors and dev tools whose notes touch nothing we use. This is
  most of them, and they need no further work.
- **Notable:** a framework minor, a major of something the app depends on, or any update
  whose notes touch something we use. For each, establish what **breaks** here, what we
  **gain** (name the code it would improve), and which **leftovers** (workarounds,
  overrides, settings) it makes redundant.
- **Held:** the original reason, and whether it still stands. Follow the linked issue to
  the release that contains the fix.

Done when every update is sorted. Say where you found no notes.

## 3. Test together

Make a temporary clone outside the repo, with my uncommitted changes copied in. (A
worktree shares `.git/hooks`, and installing can overwrite them.) Apply every update you'd
take now in one install, with the code changes and leftover removals they call for, and
run the repo's own checks once.

- **Green:** move on.
- **Red:** check whether the old versions fail the same way, then find the update behind
  it. Fix it if the fix is small. Otherwise take the update out and give it its own
  session.
- **Can't run here**, for example because it needs credentials: list it as not verified.

Look closer only at a notable update whose notes say that something we produce or render
will change. Compare that output on the old and new versions, with a case written for the
change. If that takes more than a small script, list it for me to check by hand instead.

Trying out a migration belongs to its own session, not to this review.

## 4. Report

Start with the recommendation. Then a table with one row for all the routine updates and
one for each notable or held one: versions, breaks, gains, verdict.

- **Batch:** one commit for everything that needs no changes.
- **Own commit:** needs a small change.
- **Own session:** needs a migration, a design choice or manual testing. Write its
  brief: goal, versions, findings, affected files and how to prove it.
- **Hold:** not worth taking now. Say what would lift it, and offer to record it.

List the work in order, starting with whatever fixes a security problem that reaches us.
Below that, only the details that affect a decision, and what you couldn't verify. Keep
new features apart, as suggestions, and finish with one line naming the bigger news you
left out, so I can ask about it.

Remove the clone, then wait for me to choose.
