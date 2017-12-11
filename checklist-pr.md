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
- If all checks pass
  + Merge now.
  + Otherwise, identify what is missing and ping either a reviewer or
    the author.

