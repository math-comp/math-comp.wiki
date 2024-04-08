# Creating and Reviewing Pull Requests

## Using git to create, submit, fetch, and edit pull requests

Pull requests to MathComp can be created in the standard way, as documented, say, [here](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) on github.com.

Efficiency concerns may arise when manipulating more than one pull request on a single machine, in which case it might be worth using git's worktrees and nix-shell to save disk space and compilation time. [This tutorial](https://github.com/math-comp/math-comp/wiki/Creating-and-editing-PRs-efficiently) explains a workflow using these tools.

## Checklist for assignees of a pull request

- Attribute reviewers if there are none yet.
  + You can expect a yes/no answer (with an approximate deadline in case of "yes").
  + It is fine to (gently) ping the reviewer(s) in the absence of response.
- Check if updates meet all reviewers' recommendations and that nothing non-reviewed has been introduced.
- Check if the history of the pull request is clean and rebased onto master.
  + Clean histories are linear and each commit must have a good log message; no merges should be found in PRs.
- Verify that automatic checks done by CI are successful.
  + In case of failure, ask the author to prepare an overlay as described in [[How-to-add-overlays-for-PRs]].
- If all checks are successful:
  + Merge now (by creating a merge commit).
  + Otherwise, identify what is missing and ping either a reviewer or the author.

## Checklist for reviewing a pull request

If you read the PR and have any opinion about it, it is fine to submit even a partial comment ASAP.

### What to do?
1. Perform the "Bureaucratic" and "Contents" checks explained below.
2. Write a review about the contents of the changed files, asking for changes if necessary. (You can add tickboxes to the first item of the conversation for clarity.)
3. (Optional) Contribute by suggesting more changes or even commits and PRs of your own.
4. If help is needed, it is fine to tag others and ask for advice.

### Bureaucratic checks
- Is the PR rebased or at least mergable with master? If not, ask the author of the PR.
  **Do not use github interface to solve conflicts**
- Is the history tidy? (no merge, only meaningful commits) If not, ask the author of the PR to tidy up.
- Changelog and doc are present and complete? If not, ask the author of the PR for it.
- Check that there is a milestone.

### Contents checks
- Are the changelog and doc understandable?
- Is the naming convention consistent locally? Is it consistent with the library?
- Do the proof scripts abide by the [contributing guide](https://github.com/math-comp/math-comp/blob/master/CONTRIBUTING.md)?
- Are the modifications located in the right part of the section/file/package/library?
- Are the results general/specific enough? Are they not superseeded by material from the library?
- If necessary, checkout the contents in a local workdir and try to find limits and corner cases.
- Does the PR contain an optimum number of meaningful commits?
  + The default merge policy is to perform merge pull requests with an
    optimum number of meaningful commits (PRs are not squashed by default).
    The number and the relevance of commits should therefore be checked by
    authors and reviewers before merging and possibly adjusted with an
    interactive rebase (and a push-force).

