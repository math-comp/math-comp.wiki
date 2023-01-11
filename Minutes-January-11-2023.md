Participants: Cyril, Julien, Laurent, Pierre, Reynald, Yves

* Now that Coq 8.17+rc1 is out, we should release 1.16 https://github.com/math-comp/math-comp/milestone/12

- [#440](https://github.com/math-comp/math-comp/issues/440) Checking that all new lemmas, Exports modules, and Canonical Structures are exported in ssralg.v  
  + missing `divrNN` and `divrN`
  + TODO(pierre): PR  

- [#613](https://github.com/math-comp/math-comp/issues/613) Modular lattice of linear subspaces  
  + https://github.com/math-comp/math-comp/pull/653
  + postpone

- [#701](https://github.com/math-comp/math-comp/issues/701) Removing dffun in favor of ffun?  
  + related to above
  + postpone
  + TODO: do a PR to verify that the bug has been fixed in Coq

- [#745](https://github.com/math-comp/math-comp/pull/745) [DO NOT MERGE] Attempt to remove dffun  
  + postpone

- [#94](https://github.com/math-comp/math-comp/issues/94) Use Arguments simpl never functions  
  + postpone to MC 2.0 as it requires Coq 8.15 (and we still support 8.13)

- [#660](https://github.com/math-comp/math-comp/pull/660) Using Arguments simpl never instead of nosimpl    
  + postpone (fixes the above)
  + the bug is still in Coq 8.17 a priori

- [#311](https://github.com/math-comp/math-comp/issues/311) [meta-issue] Cleanup using features of Arguments  
  + postpone (same as above)

- [#316](https://github.com/math-comp/math-comp/pull/316) [build] Support for building with Dune.  
  + postpone (Dune only got full support of coq-native in recent dune 3.6,  
    maybe wait a bit until it's reasonnable to require that version?)

- [#529](https://github.com/math-comp/math-comp/issues/529) Reducing the number of displayed warnings is there something to be done here?
  + postpone

- [#801](https://github.com/math-comp/math-comp/pull/801) WIP matrix of a function and base change matrices  
  + bridge between matrix and vector
  + TODO: change the naming and add the doc
  + postpone because of WIP status

- [#892](https://github.com/math-comp/math-comp/issues/892) Attend warning deprecated-hint-rewrite-without-locality  
  + postpone as we still support 8.13

- [#580](https://github.com/math-comp/math-comp/issues/580) Spacing convention before //  
  + address? `git grep "[^][| :>}]//"` show a bit more than 400 instances,
    most on lines shorter than 80 chars
  + we close the issue

- [#800](https://github.com/math-comp/math-comp/pull/800) WIP galmx : gal_of -> matrix  
  + theory of diagonalization
    * the proof in the comment is an alternative proof
      see https://github.com/math-comp/Abel/blob/master/theories/abel.v#L286-L288
  + TODO: have a gallery/showcase in the mathcomp hierarchy? 
  + postpone (still WIP)

- [#790](https://github.com/math-comp/math-comp/pull/790) Add notations for patterns in [seq ... | ... ] notations  
  + recheck CI and merge?
  + test before deciding whether to merge or postpone

- [#863](https://github.com/math-comp/math-comp/pull/863) Add [in A] notation.
  + problem:
    * we do not test graph-theory with the Wagner theorem that requires four-color
  + NB: graph-theory is tested but not systematically for the part that requires four-color 
  + NB: not that however the CI tests four-color
  + the solution should be to have a light and a full CI
  + TODO: explain to Christian how to test graph theory
  + TODO: ping georges to do a rebase

- [#590](https://github.com/math-comp/math-comp/issues/590) remove big_uncond  
  remove 1.13 deprecations (22 of them)
  + TODO: pierre to test overlways if it is not too painful
  
- PRs we might consider adding to 1.16:
  + [#709](https://github.com/math-comp/math-comp/pull/709)
    * postpone
  + [#934](https://github.com/math-comp/math-comp/pull/934)
    * needs at least two weeks
    * postpone
  + [#947](https://github.com/math-comp/math-comp/pull/947)
    * postpone	   
  + [#952](https://github.com/math-comp/math-comp/pull/952)
    * merge if it can be done this week
