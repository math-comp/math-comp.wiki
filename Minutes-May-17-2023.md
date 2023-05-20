Participants: Cyril, Enrico, Julien, Pierre, Reynald

## close the following issue https://github.com/math-comp/math-comp/issues/263 by just saying that it is algebra-tactics or mczify? (5 minutes)

Use mczify.

## can anyone release a multinomial 1.6.0 ? https://github.com/math-comp/multinomials/issues/77 (5 minutes)

- do a release because there was a change in the path and because it is not yet compatible with MathComp 2.0
- TODO: put a link to the diff in the porting tutorial once the port is done?
- the Coq CI is not broken yet because it points to past commits
- TODO: cyril to release 1.6.0 (and add MathComp 1.17.0 to the CI)

## finmap port to HB/MC2: https://github.com/math-comp/finmap/pull/84 (10 minutes)

- the port to `set.v` is not over
- TODO: Reynald to pick up the branch on the fork of finmap by Pierre, put `set.v` back as a PR

## Adding a new "of_type" coercion class to Coq?

- Would enable to make `%:R` (`: nat -> R` with `R : ringType`), `ratr` (`: rat -> R` with `R : ringType`) or `%:E` (`: R -> \bar R` in analysis) actual coercions (20 minutes)
- "of_type" would check the type of the type instead of the type
- Cyril has already tested something similar
  + asked to Enrico to have a hook to do the job at the level of unification (canonical structures, coercions, etc.)
  + other applications: coercions from matrices of nats to matrices of reals,
    transfer of theorems by equivalence (like https://arxiv.org/abs/1909.05027)
  + might also be useful to avoid unification errors caused by the current implementation of reverse coercions
  + other desirable features in addition to the hook:
    * (1) print only a selected argument of a coercion
    * (2) auto-simplification ("stronger" delta expansion?) of selected definitions
      - e.g., `nat_canonicalSemiRing` should be turned into `SemiRing.pack nat natSemiRingType` and only `nat` should be printed
      - Enrico suggests to do this printing using notations (though displays in `order.v` might cause difficulties)
        because API are already available to implement it
      - Cyril suggests instead to implement the feature in Coq, which would also solve the pbm with predicates and morphisms
- see also [this Zulip conversation](https://coq.zulipchat.com/#narrow/stream/237656-Coq-devs-.26-plugin-devs/topic/Only.20printing.20abbreviations)

## suborders in `order.v`

- `[Order of sT by <:]` uses `min` and `max` as `meet` and `join` for the intermediate lattice structure (the
  hierarchy is basically POrderType < Lattice < Order), that's fine as long as we only have `[POrder of sT by <:]` and `[Order of sT by <:]`
  but when adding things like `[Lattice of sT by <:]` one cannot define `meet` and `join` as `min` and `max` making the result
  incompatible with `[Order of sT by <:]` (20 minutes)
- is
  https://github.com/math-comp/math-comp/blob/9558dc97de543feb88f4e8bde3fab43093ca681f/mathcomp/ssreflect/order.v#L5679
  the problematic notation?
  + this sends us back to `MonoTotal` (build on order on a subtype on which we have a partial order) 
- the problematic notation:
  https://github.com/math-comp/math-comp/blob/9558dc97de543feb88f4e8bde3fab43093ca681f/mathcomp/ssreflect/order.v#L4368
  + meet and join should be defined by meet and join on the supertype instead of min and max
  + TODO: Pierre to test a fix by building a total order using an order on a lattice (?)
- TODO: [`MonoTotal` should not be a factory](https://github.com/math-comp/math-comp/issues/1024)

## Discussion about Nix

- https://github.com/math-comp/math-comp/wiki/Using-nix
