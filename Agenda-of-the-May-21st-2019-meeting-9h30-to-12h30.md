# Agenda

* Release for `coq-8.10+beta1`, future `coq-8.10` and `coq-8.9.1`?
* Followup on finmap, multinomials,...
* Followup on PR
* Internship and PhD thesis topics.
* Roadmap for computing with math-comp

# Minutes

* 8.10 beta1 -> math-comp 1.8 fails to build. Two options
  - 1.8.1 : minimal changes just to make it build:
    + make a new branch from tag mathcomp-1.8.0
    + make a PR with commits from April 29 targeting that branch + a compat notation for the derived constructor?
    + release
    + Q: can 1.8.1 be both compatible with 1.8.0 users and Coq 8.10 ? Not 100% but mostly, so we should test before deciding what to do. Moot: if you change Coq then you get he breakage from it, we can't hide it.
  - 1.9.0 : current dev
    + simpler
    + renaming taking place in master are there to stay (adds consistency)

* Shorten backward compatibility (may need to fix opam file)

* Decision: release 1.9.0 is done by/before Just 1st, may 22
  - Shepherd: Enrico
  - Guinea pig: Georges

