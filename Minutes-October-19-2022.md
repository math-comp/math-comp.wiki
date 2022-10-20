Participants: Cyril, Julien, Laurent, Enrico, Reynald

# Release of mathcomp
- release 1.16
  + for december
  + not that many PRs in the queue that should go through
    * one or two?
    * what about the PR 934 on renaming? maybe yes
- release a 2.0 beta for the end of december?
  + Enrico would have wanted 2.0 for the winter school
    * Cyril: might be possible to have both 1.16 and 2.0 beta at the same time
    * 1.16 should be in sync with 2.0beta
  + what is left to do?
    * documentation (main problem?)
- model of development after the release of 2.0?
  + we want to keep the PRs that are still in the queue
- as of now, available documentation about 2.0?
  + the PR in itself
  + Coq workshop presentation:
    https://coq-workshop.gitlab.io/2021/slides/Coq2021-01-02-slides-mathcomp-hierarchy-builder.pdf
- release meanagers:
  + 2.0: Cyril and Enrico
  + 1.16.0: Reynald?

# Renaming in ssrnum to use short `N`, `D`, `B`,... instead of long `opp`, `add`, `sub`,...
- [#934](https://github.com/math-comp/math-comp/pull/934)
- do you really want to get rid of long suffixes?
- Julien:
  + short names for trivial lemmas, rather to be used for automation
  + longer names for known theorems, better for end users
- Laurent:
  + several names for one theorem ok
- Cyril:
  + the difficulty of the proof might not be a criterion to choose a name
  + have a mathcomp-light with longer names? that is more work...
- Laurent:
  + PR #934 names look cryptic
  + need to sync with ssnat
  + `r` comes from `ring` or `right`?
- Cyril:
  + maybe keep `ler`, `ltr` to avoid clashes
- Reynald:
  + use L, R as suffix? not now
- Cyril:
  + xr, xl to indicate x on the right or on the left? not a good idea in fact...
