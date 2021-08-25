Participants: Reynald Affeldt, Cyril Cohen, Christian Doczkal, Pierre Roux, Enrico Tassi, Laurent Thery

- what about having a list of participants with more precise
  information about contributions?
  + the changelog already has a list of contributors
  + one can get more information from "github insights"
    * what about relative contributions?
  + add a list of PRs with authors and reviewers?
  + ask the Sage people how they do it?
    * what scripts are they using?
  + don't change the format of the changelog and introduce a new file
    for that
    * CONTRIBUTORS.md?
  + Cyril to investigate the github API for that purpose
- about release 1.13
  + no experimental PRs, nothing is blocking
  + About PR 731
    * Cyril and Christian agreed on non-deprecating a lemma
  + About PR 766
    * that needs to be fix for the release and is waiting for a review
    * it is about the introduction of a light form of locking, has
      been checked against CoqEAL, it looks like the performance bug
      has been fixed
  + About PR 771
    * Reynald to review by the end of the week
  + waiting for the release of Coq 8.14
  + About PR 755
    * discussion about map2 with input from Cyril for Pierre
