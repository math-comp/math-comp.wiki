Participants: Reynald, Cyril, Enrico, Pierre

## who will be writing the minutes?

- Cyril: we are talking about releases, parsing, etc. Topics are not
  engaging.
- Reynald: Research meetings are happening elsewhere.
- Pierre: Some topics are long-term.
- Cyril: merge mathcomp and mathcomp-analysis?
- Pierre:
  + We should at least wait for mathcomp-analysis to be ported to MathComp 2.
  + last benches https://github.com/math-comp/hierarchy-builder/pull/380
    * One third of the time is spent in HB (Cyril: so there is also a slowdown not in the Coq-elpi scripts but in unification)
    * NB: Found a Coq problem recently: have became transparent, causing inefficiencies
      https://github.com/coq/coq/issues/18017
      (Related to HB.pack that use `have`? There are only about ten of them.
    * We still have a major inefficiency to deal with MathComp-Analysis
    * TODO(rei): test MathComp-Analysis with recent hierarchy-builder (requires a release of HB)
- Before merging MathComp-Analysis, we need to merge finmap:
  + https://github.com/math-comp/math-comp/issues/92
  + Shall we do that in an ad hoc way?
    * There will be several versions of finite sets that need to be well documented
  + Clean fix: introduce well-founded orders to update choice
  + Enrico: organize a sprint for that?
    * Plan a sprint for November-December?
    * TODO(rei): email
- We will turn with alphabetic order

## followup of previous meeting: should we release on a periodic schedule?

- the problem is docker, though we have a nice README we often run
  into problems
- we should have several changelogs
- the generation of the documentation should be automated
  + each PR should generate the doc and we should publish the doc with the tag
- Cyril: sphynx documentation of MathComp so that we can find out symbols more easily?
  With the headers.
- TODO(enrico): to tentatively contact an engineer
  see also https://github.com/math-comp/math-comp/wiki/Howto-Release

## do we want a 2.1 release (for coq 8.18 and the upcoming platform)?

- Still scheduled for October, Reynald and Pierre to syn.

## Pending PRs:
  - [#1052](https://github.com/math-comp/math-comp/pull/1052) Parse negative number constants in ssralg  
    ready, could be merged?  
    but maybe parsing constants to `intmul` (`%:~R`) rather than `3%:R` and `- (3%:R)` in `ssrint` was a bad idea after all
    + original notation was adding `%:R` to numbers, which was not compatible with negative numbers,
      this PR fixes that
    + in `ssrint.v`, it was adding `%:~R` (parsing was different depending on loading `ssrint.v`)
    + The notation should not use `%:~R` and favor `%:R`.

  - [#1062](https://github.com/math-comp/math-comp/pull/1062) Adding ltn_min  
    + discussion on lemmas already there but not intuitive to find
      (ex `ltn_min` useless because of `leq_min` or `ltn_leq_trans` useless because of `leq_trans`)
    + It can only appear as a deprecation, not a warning.
    + Cyril: We may not even want deprecations.
    + Reynald: after all, that might disappear in favor of automated tactics
    + Cyril: leq_trans might even disappear with a calc mode

  - [#1070](https://github.com/math-comp/math-comp/pull/1070) Remove "x : p" notation
    + HH wants to get rid of it.
    + Cyril: use custom entries instead
      * put the argument of `Grp` into a custom entry

  - [#1068](https://github.com/math-comp/math-comp/pull/1068) Remove infer HB attribute
    + CI is green
    + `infer` is not necessary now that we have reversible coercions
      * Enrico: This was a MathComp hack using phantoms.
