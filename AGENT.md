# Merge branches contributor guide

The default branch documents a proposed GitHub Action. Do not claim that the action can run until a
manifest and implementation exist.

## Verification

Check the README against the files on main. Never test a merge against a live repository. No action
is currently published from this branch.

## Pull requests

Use a branch named `work/<description>` and target `main`. Dependabot may use its own branches. Keep
documentation and tests with the change. Run
`npx --yes markdownlint-cli2@0.25.0 "**/*.md" ".github/**/*.md"` before submitting. Wait for all
required checks and resolve review conversations. Leave merges, tags and production releases to the
maintainer and configured automation.
