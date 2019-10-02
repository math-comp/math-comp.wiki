## Search tips, tricks, and gotchas

- Typical search pattern: `Search _ "prefix" "suffix"* (symbol|pattern)* in library.`
See [here](https://github.com/math-comp/math-comp/blob/master/CONTRIBUTING.md#naming-conventions-non-exhaustive)
for the MathComp naming conventions.

- `Search template.` only looks in the _conclusions_ of lemmas.
To search everywhere, including premises, use `Search _ template.`.

- `Search _ (~~ ?b -> ~~ ?c).` does not find the contraposition lemmas from `ssrbool` because the search mechanism does not insert `is_true` coercions. See [issue #10808](https://github.com/coq/coq/issues/10808) to find out more.