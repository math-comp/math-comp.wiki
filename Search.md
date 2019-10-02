## Search tips, tricks, and gotchas

- [SSReflect searching tool](https://coq.github.io/doc/master/refman/proof-engine/ssreflect-proof-language.html#ssr-searching-tool) in Coq's reference manual.

- Typical search pattern: `Search _ "prefix" "suffix"* (symbol|pattern)* in library.`
See [here](https://github.com/math-comp/math-comp/blob/master/CONTRIBUTING.md#naming-conventions-non-exhaustive)
for the MathComp naming conventions.

- `Search template.` only looks in the _conclusions_ of lemmas.
To search everywhere, including premises: `Search _ template.`

- `Search _ (~~ ?b -> ~~ ?c).` does not find the contraposition lemmas from `ssrbool` because the search mechanism does not insert `is_true` coercions. See [issue #10808](https://github.com/coq/coq/issues/10808) to find out more.

- SSReflect's Search tool does not take the Search Blacklist table into account,
see [issue #8663](https://github.com/coq/coq/issues/8663).

- The Search tool looks _only_ inside (directly or indirectly) `Require`d modules.

- There is no a [Hoogle](https://hoogle.haskell.org)-like API search engine for Coq at the moment.

- To filter out some unwanted results use `-` prefix: `Search eq odd -coprime`.
This will search for all lemmas that are equations (`eq`) involving odd numbers (`odd`), excluding the lemmas about  coprimality (`-coprime`).