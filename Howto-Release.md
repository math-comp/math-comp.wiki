# Howto Release

Current model:
- only 1 released branch (master)
- all releases are tags on master (no branch for, say, 1.8.x releases)
- changing the model requires "mergers" to be informed (eventually to be discussed to the next meeting)
- the current process should take about 2h if everything goes well.

## Prerequisites
- The person in charge of the release should have accounts on all services involved in the automatic verification of versions and pull requests:
  + `github.com` : `math-comp/math-comp` and `math-comp/docker-mathcomp`,
  + `gitlab.com` : `math-comp/math-comp`, and
  + `docker.com` : `mathcomp`.
    * This user should connect his/her dockerhub account with his/her github account.
- In addition, this person should be registered as a member of the `math-comp` core team on all these sites.

## Before you start the actual process (let's say in the morning before lunch)
- (optional but recommended) set up commit/tag GPG signing following instructions at https://help.github.com/en/articles/managing-commit-signature-verification
- milestone faithful: look for [issues and PR with no milestone](https://github.com/math-comp/math-comp/pulls?utf8=%E2%9C%93&q=no%3Amilestone) that should belong to the current release, and give it the right milestone.
- milestone full: check if all issues/PR in https://github.com/math-comp/math-comp/milestones are fixed/merged
  (eventually change the milestone of not-fixed/not-merged items)
- send email to mathcomp-dev@inria.fr telling your colleagues to please don't merge until further notice.  Proposed text for this email:
  ```
  Dear all,
  
  We are now starting the release process for mathcomp v${version}.
  All pull requests targeted to this release have been merged. 
  This message grabs the lock on the master branch.

  **Please refrain from adding anything to the master branch until the lock is released.**
  
  Best wishes,
  -- 
  ${names of the release managers}
  ```
- edit files `CHANGELOG.md` and `CHANGELOG_UNRELEASED.md`
  + check that supported Coq versions are listed
  + move the contents of `CHANGELOG_UNRELEASED.md` at the head of `CHANGELOG.md` and update dates and releases
  + empty `CHANGELOG_UNRELEASED.md` (either empty the sub-sections, or restore the state from the commit at the previous release)
  + update the links at the top of `CHANGELOG.md` to point-jump to the last releases
- close milestone (button `Close` in the list of milestones).
- start working on the documentation (last stages will appear in the next section):
  + you may want to work in a fresh directory, named `$FRESH_DIRECTORY` in these notes
  + `cd $FRESH_DIRECTORY && git clone git@github.com:math-comp/math-comp.git`
  + `cd $FRESH_DIRECTORY/math-comp/mathcomp && make -j 10 doc` (it rebuilds the documentation inside directory `mathcomp/_build_doc`)
    * building the doc, in particular the browsable graph, requires the lua scripting language
      see https://github.com/math-comp/math-comp/blob/master/etc/buildlibgraph
    * building the doc, in particular putting the comments in coqdoc style, requires the *gnu* sed
      utility (`brew package gnu-sed` on OSX), see https://github.com/math-comp/math-comp/blob/master/etc/utils/builddoc_lib.sh
    * with nix, you can use `nix-shell --run "make -j 10 -C mathcomp doc"` from the root of your local git clone.
  + clone the math-comp web site  (math-comp.github.io)
  + `cd $FRESH_DIRECTORY && git clone git@github.com:math-comp/math-comp.github.io.git`
  + `cd $FRESH_DIRECTORY/math-comp.github.io/htmldoc && rm index*html mathcomp*html` (remove all files except `libgraph.html` and the directory `js`)

## Check status of master (back from lunch)
- CI green
  + look for green badge "pipeline" in https://github.com/math-comp/math-comp/
  + check if all supported Coq versions are checked by CI
- doc was successfully rebuilt
  + `cp -r $FRESH_DIRECTORY/math-comp/mathcomp/_build_doc/htmldoc $FRESH_DIRECTORY/math-comp.github.io/`
  + commit changes in math-comp.github.io/htmldoc with `cd $FRESH_DIRECTORY/math-comp.github.io && git add htmldoc && git commit -m 'htmldoc regenerated for release ...'` and push

## Release
- Go to [[github.com/math-comp/math-comp/releases/new|https://github.com/math-comp/math-comp/releases/new?tag=mathcomp-&title=The%20Mathematical%20Components%20Library%20X.Y.Z&body=This%20release%20is%20compatible%20with%20Coq%208.Y1%2C%208.Y2%20and%20X.Y.%0A%0AThe%20main%20changes%20are%20%20%5B...%20(if%20any)%20...%5D.%0A%0ASee%20the%20%5BCHANGELOG.md%5D(https%3A%2F%2Fgithub.com%2Fmath-comp%2Fmath-comp%2Fblob%2Fmaster%2FCHANGELOG.md)%20file%20for%20more%20details."]] in order to draft a new release
- write in the `Tag version` text entry the version to be released prefixed with "mathcomp-",
  eg "mathcomp-1.8.0" and leave @ target "master"
- title is "The Mathematical Components Library X.Y.Z"
- In the description message list:
  + compatible Coq versions
  + main changes if any
  + convenience link to the `CHANGELOG.md` file, eg `[CHANGELOG.md](https://github.com/math-comp/math-comp/blob/master/CHANGELOG.md)`
- if we release a beta, mark as a pre-release, otherwise as a release.
- save the **draft release**
- check it looks OK in https://github.com/math-comp/math-comp/releases
- edit it one more and this time click "Publish the release"
- Release the lock on math-comp/master by sending a mail to mathcomp-dev@inria.fr
  ```
  Dear all,
  
  The release has been tagged.
  We are releasing the lock on math-comp master.
  
  Best wishes,
  -- 
  ${names of the release managers}
  ```

## Advertise the release
- in your math-comp git directory, run `git pull --tags` to synchronize the information about the freshly made release
- compute the list of contributors with the following command (update the names of the tags, here we list contributors from 1.7.0 to 1.8.0):
```sh
git log mathcomp-1.7.0..mathcomp-1.8.0 --use-mailmap | grep Author: | sort -u | cut -d : -f 2 | cut -d '<' -f 1 | sed -e 's/ *$//' | tr -s '\n' ','
 
```
- write to the coq club and ssreflect mailing lists (currently `coq-club@inria.fr` and `ssreflect@msr-inria.inria.fr` ) a message following this template
```email
Subject: MathComp X.Y.Z released

We are proud to announce the immediate availability of the Mathematical Components library version X.Y.Z.

This release is compatible with Coq 8.Y1, 8.Y2 and X.Y
The main changes are  [... (if any) ...]
The contributors to this version are: ...
We also wish to thank all the reviewers of the various contributions.

See https://github.com/math-comp/math-comp/releases/tag/mathcomp-X.Y.Z to download or see the `CHANGELOG.md`.

Packages for opam, nix, and docker are in preparation.

Best regards,
-- 
The Mathematical Components team 
```

as well as in the Zulip Coq and mathcomp channels and Coq's discourse.

## Opam packages
- in your math-comp git directory, run `git pull --tags` to synchronize the information about the freshly made release
- run `bash etc/utils/packager 1.8.0` from the root of the mathcomp repository that generates `./opam/released/` 
  + note that this tool takes the opam files from the release by default (e.g. in order to get the right versions of Coq at all times).
  + if the opam files were changed after the release, you can run `bash etc/utils/packager` with an extra argument (or use option `--help`).
    E.g. you can run `bash etc/utils/packager 1.8.0 master` if the updated opam files are in your master branch.
- make a "Fork" of https://github.com/coq/opam-coq-archive in your github account
- `cd $FRESH_DIRECTORY && git clone git@github.com:coq/opam-coq-archive.git && cd opam-coq-archive`
- `git remote add USERNAME git@github.com:USERNAME/opam-coq-archive.git`
- `git checkout master && git pull origin master` (if you use an old existing copy of the repository instead of the previous line)
- `git checkout -b mathcomp-1.8.0` 
- `cp -r ~/work/math-comp/opam/released/packages released/`
- `git add released && git commit -m 'update mathcomp packages'`
- `git push USERNAME mathcomp-1.8.0` (then follow the link printed by git in order to open the pull request) 

## Docker images
### Work on this section should be done only after the pull-request for opam packages has been duly merged.  The construction of docker images provoked by `dhh push` (see below) cannot happen before.
If the new mathcomp release drops compatibility with a given old release of Coq (say, 8.7), you need first to:
- Browse https://hub.docker.com/repository/docker/mathcomp/mathcomp/tags
- Click on `latest-coq-8.7` → `Delete`.

To release new Docker images for MathComp, relevant links include:
- https://hub.docker.com/r/mathcomp/mathcomp/ (the Docker Hub repo that will gather the Docker images)
- https://github.com/math-comp/docker-mathcomp (the GitHub repo hosting the corresponding Dockerfiles)
- https://github.com/erikmd/docker-hub-helper (a command line tool to help maintaining the `docker-mathcomp` Git repo), you should clone this repository and add it to your path.

To prepare the configuration and automatically build the images:
- *if you had already cloned `docker-mathcomp`,* follow [these instructions](https://github.com/erikmd/docker-hub-helper#update-if-the-remote-repo-was-forced-pushed-by-another-maintainer-or-so) to ensure you have retrieved the latest version of all branches. This step involves the command `dhh branches` (and if applicable, `dhh reset --all`) .
- *otherwise,* run `git clone git@github.com:math-comp/docker-mathcomp.git && cd docker-mathcomp`
- now follow [the instructions of the paragraph *Dockerize a new stable release of math-comp*](https://github.com/erikmd/docker-hub-helper#dockerize-a-new-stable-release-of-math-comp):
  - create the appropriate local branches with `… dhh create …`
  - browse https://hub.docker.com/repository/docker/mathcomp/mathcomp/builds/edit
  - in the Docker Hub interface, add automated build rules for each created branch (e.g. `1.9.0-coq-8.10`) and click on `Save`
    - CAUTION: the button you need to press is a  "+" that appears after the text "BUILD RULES".  Its effect is to add a new rule **at the end of the long list of existing rules**.  Unprepared users don't see this new rule appear and have the impression that the button just does not work.
  - simulate a push with `dhh push -n`
  - run `dhh push` (this pushes all needed branches, waiting 2s between each branch, and triggers Docker Hub's automated builds) 
- monitor the builds with one of the URLs below (anyway, an e-mail notification will be sent in case of failure):
  - https://hub.docker.com/repository/docker/mathcomp/mathcomp/builds
  - https://hub.docker.com/repository/docker/mathcomp/mathcomp/timeline (a manual refresh may be necessary)
  - https://hub.docker.com/repository/docker/mathcomp/mathcomp/tags
- announce the immediate availability of Docker images for the new release (useful for the CI of mathcomp-based projects)
