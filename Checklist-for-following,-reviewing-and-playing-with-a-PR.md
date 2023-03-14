# Handling PRs

## Using git to create, submit, fetch and edit pull requests

Pull requests to MathComp can be created in the standard way, as documented, say, [here](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) on github.com.

Efficiency concerns may arise when manipulating more than one pull request on a single machine, in which case it might be worth using git's worktrees and nix-shell to save disk space and compilation time. [This tutorial](https://github.com/math-comp/math-comp/wiki/Creating-and-editing-PRs-efficiently) explains a workflow using these tools.

## Checklist for assignees of a Pull Request

- Attribute reviewers if there are none yet. You can expects a yes/no answer (with an approximate deadline if applicable). It is fine to (gently) ping the reviewer(s).
- Check if updates meet all reviewers recommendations, and that nothing non-reviewed has been introduced.
- Check if the history of the pull request is clean and rebased onto master. Clean histories are linear and each commit must have a good log message. No merges should be found in PRs.
- Verify that automatic checks done by CI are successful
  + In case of failure ask the author to prepare an overlay as described in [[How-to-add-overlays-for-PRs]]
- If all checks pass
  + Merge now (Create a merge commit).
  + Otherwise, identify what is missing and ping either a reviewer or
    the author.

## Checklist for reviewing a PR

If you read the PR and have any opinion about all or part of it, it is fine to submit even a partial comment ASAP.

### What to do?
1. Perform the "Bureaucratic" and "Contents" checks explained below.
2. Comment the contents of the files
3. Write a review about it, asking for changes (you can add tickboxes to the original post for clarity)
4. (Optional) Contribute by suggesting changes or even PR/commits.
5. If you need help, tag a friend or ask a review from them.

### Bureaucratic checks
- Is the PR rebased or at least mergable with master? If not, ask the author of the PR to do it.
  **Do not use github interface to solve conflicts**
- Is the history tidy? (no merge, only meaningful commits) If not, ask the author to tidy up.
- Changelog and doc are present and complete? If not, ask for it.
- Check that there is a milestone.

### Contents checks
- Are the changelog and doc understandable by whomever it concerns?
- Are the naming conventions consistent, between themselves and with the library?
- Are the proof scripts syntactically correct and stable enough wrt changes?
- Are the modifications located in the right part of the section/file/package/library?
- Are the results general/specific enough? Are they not superseeded by material from the library?
- (If applicable.) Play with the contents in a local workdir, find limits and corner cases.
