_[EDIT by Cyril] This should be merged with CONTRIBUTING.md_

### Statement-macros
There is quite a number of "macros" to state lemmas, like `commutative`, `associative`, ... (see ssrfun.v)
There are also macros to localize a statement, like `{in A, P}`, ... (see ssrbool.v)

### Robust rewrites
Chaining too many optional rewrites makes error detection hard.  The idiom is

    rewrite conditional_rule ?simplify_side_condition // next_rule.

### Robust structure
The `by` terminating tactical asserts that no goals are left.
Structuring a proof in blocks, i.e. forward steps, limits the scope of errors since one can start re-playing the script from there.

### Naming conventions
Applies to both lemmas and local variables.
Eg. statements (`mulgKV`), hypotheses (`sHG`), bound vars (`n` for `nat`, `x` for polymorph, `p` for `poly`)

