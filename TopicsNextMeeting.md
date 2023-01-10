To join: https://rendez-vous.renater.fr/mathcomp (if the meeting is not created yet, please wait a few minutes)

# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#meetings]]

The topics of the next Math Comp meeting are taken from this list. Please append your topic

* Now that Coq 8.17+rc1 is out, we should release 1.16 https://github.com/math-comp/math-comp/milestone/12

  * [#440](https://github.com/math-comp/math-comp/issues/440) Checking that all new lemmas, Exports modules, and Canonical Structures are exported in ssralg.v  
    missing `divrNN` and `divrN`

  * [#613](https://github.com/math-comp/math-comp/issues/613) Modular lattice of linear subspaces  
    postpone as [#653](https://github.com/math-comp/math-comp/pull/653) is still WIP?

  * [#701](https://github.com/math-comp/math-comp/issues/701) Removing dffun in favor of ffun?  
    postpone? (related to above)

  * [#745](https://github.com/math-comp/math-comp/pull/745) [DO NOT MERGE] Attempt to remove dffun  
    postpone?

  * [#94](https://github.com/math-comp/math-comp/issues/94) Use Arguments simpl never functions  
    postpone to MC 2.0 as it requires Coq 8.15 (and we still support 8.13)

  * [#660](https://github.com/math-comp/math-comp/pull/660) Using Arguments simpl never instead of nosimpl    
    postpone (fixes the above)

  * [#311](https://github.com/math-comp/math-comp/issues/311) [meta-issue] Clanup using features of Arguments  
    postpone? (same as above)

  * [#316](https://github.com/math-comp/math-comp/pull/316) [build] Support for building with Dune.  
    postpone? (Dune only got full support of coq-native in recent dune 3.6,  
    maybe wait a bit until it's reasonnable to require that version?)

  * [#529](https://github.com/math-comp/math-comp/issues/529) Reducing the number of displayed warnings  
    is there something to be done here?

  * [#801](https://github.com/math-comp/math-comp/pull/801) WIP matrix of a function and base change matrices  
    postpone? (still WIP)

  * [#892](https://github.com/math-comp/math-comp/issues/892) Attend warning deprecated-hint-rewrite-without-locality  
    postpone as we still support 8.13

  * [#580](https://github.com/math-comp/math-comp/issues/580) Spacing convention before //  
    address? `git grep "[^][| :>}]//"` show a bit more than 400 instances, most on lines shorter than 80 chars

  * [#800](https://github.com/math-comp/math-comp/pull/800) WIP galmx : gal_of -> matrix  
    postpone? (still WIP)

  * [#790](https://github.com/math-comp/math-comp/pull/790) Add notations for patterns in [seq ... | ... ] notations  
    recheck CI and merge?

  * [#863](https://github.com/math-comp/math-comp/pull/863) Add [in A] notation.  

  * [#590](https://github.com/math-comp/math-comp/issues/590) remove big_uncond  
    remove 1.13 deprecations (22 of them)

  * PRs we might consider adding to 1.16:
[#709](https://github.com/math-comp/math-comp/pull/709)	[#934](https://github.com/math-comp/math-comp/pull/934)
[#947](https://github.com/math-comp/math-comp/pull/947)	[#952](https://github.com/math-comp/math-comp/pull/952)