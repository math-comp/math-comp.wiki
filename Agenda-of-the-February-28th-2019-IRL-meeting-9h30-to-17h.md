# February, Thu 28, 2019 IRL Meeting, Sophia Antipolis, room Kahn K4

Suggested topics:

- Libraries
   + Roadmap for merging big-enough, finmap and multinomial
     - status
       + bigenough subsumed by near
       + finmap is in the progress to be merged in mathcomp in the form
         of several PRs
       + multinomial needs to be reworked
       + finmap refactored to extract order and norm
     - what to do?
       + assia: can't we have an incremental roadmap?
       + cyril: regarding finmap
         * it is mostly a matter of copy-pasting chunks of code from
           finmap.v into mathcomp (into seq, etc.)
         * there is a performance issue
       + maxime: potential issues should not block a merge
       + the merge of finmap is blocking other merges
       + assia: can it be done by the next meeting?
         * hopefully another one with near?
           - Grab Existential variables... requires a plugin
       + assia: is the dependency of multinomial w.r.t. bigenough
         important?
         * mpoly uses bigenough only 21 times
       + enrico: target which version?
         * cyril: let's target 1.9
     - maxime: computation with finmap? is it part of the long-term plan?
       + cyril: the current finmap does not compute
       + erik: coqEAL provides computation
         * does not rely on finmap but uses AVL trees from the standard
           library
       + assia: rename finmap? (no)
    + Missing theory of valuation
       - not discussed
    + UTF8 notations
       - not discussed

- Tactic language
   + `under` (assuming @erikmd will attend)
     - [slides by erik](https://www.irit.fr/~Erik.Martin-Dorel/exposes/2019-02-28_mathcomp_under.pdf)
     - started as a tactic in Ltac1 discussed with cyril
     - to apply some tactics under a bigop or so
       + instead of evar and rewrite
     - now written in OCaml with enrico
       + two tactics
         * under
           - pattern to locate the place where to rewrite
           - discussion on the handling of binders in the two branches
             opened by the under tactics
           - discussion on the ordering of the syntax
         * over
           - terminator tactic
     - demo using eq_big (the extensionality lemma for bigops)
     - detailed feedback appears as a comment by enrico in the [PR coq/coq#9651](https://github.com/coq/coq/pull/9651#issuecomment-468335876)

- Documentation
  + [issue coq/coq#9669](https://github.com/coq/coq/issues/9669) by enrico and [PR coq/coq#9672](https://github.com/coq/coq/pull/9672) (about the documentation of `by [t1|t2]`)

- PRs to be discussed

- Automation

- Computations

- CI
   + Anticipate a policy for removing [temp. images in GitLab CI](https://gitlab.com/math-comp/math-comp/container_registry)? (when [this API](https://gitlab.com/gitlab-org/gitlab-ce/issues/21608) will be implemented)
     * OK to consider a periodic task to remove temporary images, when the corresponding branch has been removed (typically by coqbot when the PR has been merged)
   + Demo of the Docker images for Coq and Math-Comp, see also the documentation on the [docker-coq wiki](https://github.com/coq-community/docker-coq/wiki)
  
- Misc.
   + Version naming for upcoming release?
     * 1.8.0

- Organization of a forthcoming Mathcomp event