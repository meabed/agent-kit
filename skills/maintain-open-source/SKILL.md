---
name: maintain-open-source
description: Triage, update and release open-source libraries end to end. Use when asked to go through a library's issues and pull requests, bring its packages and CI up to date, ship pending fixes, publish a release, or do this across several repositories.
---

# Maintain open-source libraries

Finish one repository before you report it: triaged, fixed, released, and checked from the registry.

## 1. Take stock

For each repository, in parallel and read-only:

1. Read its agent instructions, release config and workflows. Note the working branch, the branch
   that publishes, and which commit types release.
2. Compare three things: the latest published version, the latest tag, and unreleased commits. A
   green release job does not prove a publish.
3. List open issues, pull requests, and uncommitted or unpushed work. Ask before touching changes
   that you did not make.

## 2. Triage

- Reproduce a bug against the published version before accepting it. Trace every reported case.
- Sort each item: fix now, needs a decision, already solved, or will not do. Say why.
- For a pull request from an update bot, make the update yourself with the rest, and let the bot
  close it.
- A feature that costs every user for the benefit of one is a "no" with a documented alternative.
- Check a failing test on the untouched commit first. If it fails there too, find what it protects.
  Remove it only when it asserts nothing or covers dead code; otherwise fix it.

## 3. Change

- Put unrelated work in separate commits: dependencies, fixes, docs, CI.
- For updates, follow the repository's dependency rules. When a new major breaks a consumer, keep
  the old one, and record the reason and the limit in the update bot's config.
- Test a library the way its users use it: install the packed or beta version in an empty project,
  with both module systems, and typecheck real consumers against it. Mocks count as consumers.
- Never adjust a consumer's tests to hide a type or behavior change that the library caused.
- Generated code: regenerate the committed output and read the diff.

## 4. Help coding agents

- Give a library an `llms.txt` with links to the sources, and a `skills/<name>/SKILL.md` with the
  rules that are easy to get wrong. Keep both out of the published package.
- Run every example and check every stated result against the code. A result that surprises you is
  a bug in the library or in its docs: fix that, do not describe around it.
- Build a website or playground only when it shows what a README cannot, and people use the library
  enough to repay its upkeep. Keep it out of the package.

## 5. Choose the version

- Release only when the published package changes, and prefer a patch. Docs, tests, examples and
  agent files wait for the next release. Collect features for one minor release the owner agrees to.
- Work out the next version before pushing. Use the release tool's dry run.
- Read the commit bodies too: "BREAKING CHANGE" text copied from a dependency's release notes makes
  a major release. Compare the published package with the new one (exports, types, engines,
  dependencies) to see whether the break is real.
- Dropping a supported runtime version is a major in npm packages. Composer resolves the platform by
  itself, so there it can be a minor.
- A website or docs change must not publish packages. Use a commit type or scope that does not release.
- When one branch was squashed into another, merging it again lists old features as new. Squash
  again, then merge back so the histories meet.
- Ask before a major release, unless the owner named it.

## 6. Release

1. Run the full gate once, push, and read the result of the workflow run for that commit.
2. When the registry rejects the token, report the secret's name. Publish from a local login only
   when the owner says so, with the repository's own script. Then push the version commit, the tag
   and the release, so that the next automatic release starts from the right place.
3. A registry can take minutes to serve a new version. Poll it; do not publish again.
4. Install the published version in an empty project and run the case that was fixed.
5. For a deployed site, open the live URL. A preview and production can share a commit, and a
   skipped deployment can report success.
6. Update the projects that depend on the library. Publish generated packages first, then move the
   versions that point to them.

## 7. Close the loop

- Reply to an issue only when the owner asked for it. Say what changed, in which version, and what to
  do now; thank a reporter for a useful reproduction. Close it after the release is available.
- Close a declined request as "not planned", with the alternative.
- Keep private projects, customers and internal names out of public commits, issues and docs.
- Credits in a README are the owner's choice. A copyright notice that the license requires has to
  stay while the code remains; report it when it is missing.

## Report

Give one line per repository: version before and after, what was fixed, how the published package
was checked, and what is open. Put decisions that only the owner can make, such as a major release
or an expired token, in one list at the end.
