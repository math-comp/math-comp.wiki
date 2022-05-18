Participants: Reynald, Cyril, Enrico, Kazuhiko, Laurent, Assia, Pierre, Yves

- state of the HB port: [#733](https://github.com/math-comp/math-comp/pull/733)
  + CI goes through for Coq 8.13--8.15 but not for coq-dev
    * includes odd-order, CoqEAL, etc. see
      [this comment](https://github.com/math-comp/math-comp/pull/733#issuecomment-1119527208)
    * no blocking issue
    * Cyril can make the CI goes through with Nix, Pierre will try
  + we cannot port mathcomp-analysis yet
  + Cyril:
    * the blocking issue for mathcomp-analysis is harder to solve than thought
    * there is a pattern that is not handled by HB
      - problem: the source and the target of the norm operator are
        the same for absolute value
      - `numDomain` and `normedZmodule` in mathcomp (`ssrnum.v`)
	+ `numDomain` has a norm that goes from the carrier to itself
	+ `normedZmodule` has a norm and a parameter such that the norm
          might not go to itself
	+ original motivation: share the theory of both norm operators
	+ is it still a good idea in the context of HB?
	+ Assia: why not having a mixin for norms and use if to define
          `numDomain` and `normedZmodule`?
        + [NB(reynald): I lost screen sharing from here]
	+ see `ssrnum.v` line 175
	+ `normedZmodule` should be understood as a first step towards
          an R-module with scalars, the parameter needs to be a
          partially ordered Z-module
	+ problem summary: a mixin has parameters (genuine parameter or other mixin),
          the problem occurs when a parameter is a mixin
          that depends on another mixin that is also a parameter
	+ [minimal example](https://github.com/math-comp/hierarchy-builder/blob/interleave_context/tests/interleaved_context.v)
	+ problem: the current internal structure used by HB is too weak to
          represent this
    * solution involves the creation of local canonicals which do not
      exist yet in Coq
    * another solution: keep the absolute value and the norm distinct,
      which means change notations for norms in analysis
- lra (and nra and psatz): [PR](https://github.com/math-comp/algebra-tactics/pull/54)
  (and questions about large constants in nat)
  + we should soon get `lra` for mathcomp
  + large constants represented with natural numbers are still problematic
    * there is a Coq limit at 5000
    * Yves: can one change the bound specifically for mathcomp?
    * Kazuhiko: support larger constants by pre-processing?
    * performance bottleneck is in reification (the Coq parser)
    * decision: not really a problem, don't do anything (at least until someone really complains with a use case)
  + see example in [PR](https://github.com/math-comp/algebra-tactics/pull/54)
