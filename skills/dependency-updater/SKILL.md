---
name: dependency-updater
description: Update packages safely and run every required check before the change lands. Use for package upgrades, lockfile updates, automated update pull requests, or package updates that require code changes.
---

# Update dependencies

## Update

1. Read the repository instructions and identify the actual package manager, workspace layout,
   lockfiles, update policy, supported runtime, and required gates.
2. Inspect the current diff before changing anything. Preserve unrelated user upgrades and never
   downgrade a package merely to avoid migration work.
3. Update packages that belong together in one step, and risky ones on their own. Read the official
   release notes for breaking and security changes.
4. Change the manifest and the lockfile with the repository's package manager, never by hand.
5. Adapt callers, config, tests, generated inputs, CI, and docs directly to the current API. Do not
   add compatibility wrappers to preserve an obsolete interface unless the user requires them.
6. Run the focused checks for what changed, then every required check. Look into each install warning,
   peer conflict, duplicate version, and unexpected change in a generated file.
7. For an update bot, check its current config format and that it supports the package manager. Two
   bots must not update the same thing. Its pull requests run the same checks as any other, merge by
   themselves only when those pass, and leave major versions for a person to review.
8. When a script updates several repositories, keep each one separate, limit how many run at once, stop
   before the commit when a check fails, and never print credentials.

## Remove what is not needed

Do this when the user asks for fewer packages, or for a package that the update left without a use.

1. List the packages that no code, script, or config file uses. A search finds imports only, so also
   check plugins that are loaded by name, type packages, and command-line tools before removing one.
2. For a published library or command, measure a clean install before and after: the number of
   packages, the size, and the start time. Work on the largest first.
3. Look for two packages that do the same job, and for one that the runtime now covers. Replace a
   small one with a few lines only when you can test those lines.
4. Keep a package that handles security, parsing, or a changing outside service, unless another one
   already in the project does the same.
5. Move build and test tools, and packages that the build bundles, to development dependencies.
6. Try the packed result in an empty project, on the oldest supported runtime. Keep settings and files
   that users already have working.

## Finish

Publish only when asked. Report the versions changed, the packages removed, the code that had to
change, the checks that ran, and any open security advisory.
