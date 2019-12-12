## Search tips, tricks, and gotchas

- [SSReflect searching tool](https://coq.github.io/doc/master/refman/proof-engine/ssreflect-proof-language.html#ssr-searching-tool) in Coq's reference manual.

- Typical search pattern: `Search "prefix" "suffix"* (symbol|pattern)* in library.`
See [here](https://github.com/math-comp/math-comp/blob/master/CONTRIBUTING.md#naming-conventions-non-exhaustive)
for the MathComp naming conventions.

- `Search pattern.` only looks in the _conclusions_ of lemmas.
To search everywhere, including premises: `Search _ template.`

- Strings and pattern indications can be interleaved, but the first indication _only_ has a special status if it is a pattern, the command: `Search "bij" (_ =1 _).` lists all the lemmas whose statement, including premises, features a `=1` and whose name contains the string `bij`.

- The `Search` command does _not_ look inside definitions.
This means `Search _ (?x + ?y = ?y + ?x).` will not find `addnC` lemma, but `Search _ commutative addn.` will.
Notice that `Search _ commutative (_ + _).` won't help either.

- `Search _ (~~ ?b -> ~~ ?c).` does not find the contraposition lemmas from `ssrbool` because the search mechanism does not insert `is_true` coercions. See [issue #10808](https://github.com/coq/coq/issues/10808) to find out more.

- `Search "contra" in ssrbool.` does not work if `ssrbool` is imported from `mathcomp` and not `Coq` namespace.
The same happens for `ssreflect` and `ssrfun` modules.
See [issue #206](https://github.com/math-comp/math-comp/issues/206) for more detail.

- Patterns with holes should be surrounded by parentheses: `Search _ (_ + _).`.

- SSReflect's Search tool does not take the Search Blacklist table into account,
see [issue #8663](https://github.com/coq/coq/issues/8663).

- The Search tool looks _only_ inside (directly or indirectly) `Require`d modules.

- There is no [Hoogle](https://hoogle.haskell.org)-like API search engine for Coq at the moment.
One cannot search for lemmas in some global environment, e.g. in the opam Coq ecosystem.

- To filter out some unwanted results use `-` prefix: `Search eq odd -coprime`.
This will search for all lemmas that are equations (`eq`) involving odd numbers (`odd`), excluding the lemmas about  coprimality (`-coprime`).

- The command `Search in M.` is a way of obtaining the complete signature of the module `M`.

## Examples

- To find a lemma saying that `?x - ?x = 0` one either has to know there is `self_inverse` definition:
`Search _ self_inverse subn.`
or use the following combination of patterns:
`Search _ subn 0 -1.`. Here, `-1` is to exclude irrelevant entries with `1` (`S O`), `2` (`S (S O)`), etc. as those contain zeros.
In both cases one needs to know the name of the operation behind the `-` notation (`subn`).

- An [case study](https://stackoverflow.com/a/59300373/2747511) showing how to use the `Search` command to prove an arithmetic statement.