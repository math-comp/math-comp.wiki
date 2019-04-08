# Howto Release

Current model:
- only 1 released branch (master)
- all releases are tags on master (no branch for, say, 1.8.x releases)
- changing the model requires "mergers" to be informed (eventually to be discussed to the next meeting)

## Before you start the actual process (let's say in the morning before lunch)
- send email to mathcomp-dev telling your colleagues to please don't merge until further notice
- milestone full: check if all issues/PR in https://github.com/math-comp/math-comp/milestones are fixed/merged
  (eventually change the milestone of not-fixed/not-merged items)
- close milestone (button `Close` in the list of milestones).

## Check status of master (back from lunch)
- CI green: look for green badge "pipeline" in https://github.com/math-comp/math-comp/
- `CHANGELOG.md` complete:
  + top entry is the one about to be released (no "unreleased" section)
  + all relevant changes are listed: double check git history (commits)

## Release
- https://github.com/math-comp/math-comp/releases/new
- write in the `Tag version` text entry the version to be released prefixed with "mathcomp-",
  eg "mathcomp-1.8.0" and leave @ target "master"
- title is "The Mathematical Components library X.Y.Z"
- In the description message list:
  + compatible Coq versions
  + main changes if any
  + convenience link to the `CHANGELOG.md` file
- save the draft release
- check it looks OK in https://github.com/math-comp/math-comp/releases
- edit it one more and this time click "Publish the release"
- release the lock by sending an email on mathcomp-dev

## Advertise the release
- write to the coq club and ssreflect mailing lists (currently `coq-club@inria.fr` and `ssreflect@msr-inria.inria.fr` ) a message following this template
```email
Subject: MathComp
```
