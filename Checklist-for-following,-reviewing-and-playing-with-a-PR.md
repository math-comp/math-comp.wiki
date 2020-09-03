# Checklist for following a Pull Request

- Assign reviewers if there are none yet.
- The reviewer should say if he will do it and when, ping again if no answer
- If you read the commit and have any opinion about all or part of it,
  say it ASAP. Checklist for reviewing:
  + proof script style and statement style
  + is the lemma useful or subsumed a combination of them
  + are new definitions necessary
  + is it documented or has the documentation been updated
- Check if updates meet all reviewers recommendations, and that
  nothing non-reviewed has been introduced.
- Check if the history of the pull request is clean and rebased onto master. Clean histories are linear and each commit must have a good log message. No merges should be found in such a branch.
- Verify that automatic checks done by CI are successful
  + In case of failure ask the author to prepare an overlay as described in [[How-to-add-overlays-for-PRs]]
- If all checks pass
  + Merge now (Create a merge commit).
  + Otherwise, identify what is missing and ping either a reviewer or
    the author.

# Checklist for reviewing a PR

## What to do?
1. Perform the following checks (Bureaucratic and Contents)
2. Comment the contents of the files
3. Write a review about it, asking for changes and add tickboxes to the original post
4. (Optional) Contribute by suggesting changes or even PR/commits.
5. If you need help, tag a friend or ask a review from them.

## Bureaucratic checks
- Is the PR rebased or at least mergable with master? If not, ask the author of the PR to do it.
  **Do not use github interface to solve conflicts**
- Is the history tidy? (no merge, only meaningful commits) If not, ask the author to tidy up.
- ChangeLog and doc are present and complete? If not, ask for it.
- Check that there is a milestone.

## Contents checks
- Are the ChangeLog and doc understandable by whomever it concerns?
- Are the naming convention consistent, between themselves and with the library?
- Are the proof scripts syntactically correct and stable enough wrt changes?
- Are the modifications located in the right part of the section/file/package/library?
- Are the results general/specific enough? Are they not superseeded by material from the library?
- (If applicable.) Play with the contents in a local workdir, find limits and corner cases.

# Preparing a local workdir (to play with the PR)
- make a local checkout of PR: https://gist.github.com/piscisaureus/3342247 (once and for all)
- git remote update (before starting reviewing)
- make a branch (e.g. named `wip<numPR>`), then checkout (or add worktree of) the PR.
- Compile, play, test, alter, find bugs, etc...

