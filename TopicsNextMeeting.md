To join: https://rendez-vous.renater.fr/mathcomp (if the meeting is not created yet, please wait a few minutes)

# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#meetings]]

The topics of the next Math Comp meeting are taken from this list. Please append your topic

* close the following issue https://github.com/math-comp/math-comp/issues/263 by just saying that it is algebra-tactics or mczify?

* Adding a new "of_type" coercion class to Coq? Would enable to make `%:R` (`: nat -> R` with `R : ringType`), `ratr` (`: rat -> R` with `R : ringType`) or `%:E` (`: R -> \bar R` in analysis) actual coercions

* suborders in `order.v`: `[Order of sT by <:]` uses `min` and `max` as `meet` and `join` for the intermediate lattice structure (the hierarchy is basically POrderType < Lattice < Order), that's fine as long as we only have `[POrder of sT by <:]` and `[Order of sT by <:]` but when adding things like `[Lattice of sT by <:]` one cannot define `meet` and `join` as `min` and `max` making the result incompatible with `[Order of sT by <:]`
