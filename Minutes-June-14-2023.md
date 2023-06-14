Participants: Reynald, Cyril, Laurent, Pierre, Enrico, Yves

## docker images

- Erik has rebuilt the docker images for mathcomp master (8.16, 8.17), coq-master to come once the coq-master branch of HB is updated, mathcomp-1 branch yet to be done
  + using coq-bot

## sum up on performance issues

- PR (now merged) by Enrico on HB that improves performance
  + https://github.com/math-comp/hierarchy-builder/pull/362
  + no impact on memory usage though
    * order.v takes 5GB with Coq 8.17
  + it was more than quadratic
- Cyril has not tried yet a potential optimizations in structure.v 
- TODO: test on mathcomp-analysis
- it seems that no other users have reported memory problems with Coq 8.17
  + so maybe the problem is in coq-elpi or hb 

## sump up on merging overlays for MathComp 2 (c.f. [#733](https://github.com/math-comp/math-comp/pull/733) )

- TODO(rei): PR for mathcomp-dec (DONE)
- algebra-tactics not yet done

## MC2 in Coq CI: [coq/coq#17722](https://github.com/coq/coq/pull/17722) out of memory

- problem is in order.v

## test-suite in CI (c.f. https://github.com/math-comp/math-comp/issues/1034 )

- need an overlay nix to make run the test-suite that is not tested anymore in the CI

## need to share knowledge about nix and the CI

- hope that this because we are in a transitory state
- TODO(rei): try to update the CI for the master of analysis 
- what would be a doc about it?
  1. edit nix packages
  2. edit nix toolbox
  3. overlays
- doc available right now:
  + https://github.com/math-comp/math-comp/wiki/Using-nix
  + https://github.com/math-comp/math-comp/blob/master/README-CI-Nix.md
- TODO(rei): merge as a single file in the code
