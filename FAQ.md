1. [About `ssreflect` (and the `ssreflect` (now known as the `boot`) directory)](#about-ssreflect)
2. [About `algebra`](#about-algebra)

# About `ssreflect` (and the `ssreflect` (now known as the `boot`) directory)

## The `congr` tactic

**Q: My goal is of the form `a = b -> P`. I'd like to transform it as `f a = f b -> P`**

**A:** This is achieved by `move/(congr1 f).`

## Boolean reflexion

**Q: How do I prove a `reflect A B` lemma?**

**A:** `apply: (iffP idP).`

This works with more complicated reflexion lemmas than ``idP`` , for example
```coq
reflect (forall x, x \in E -> ...) [forall (x | x \in E), ...]
```
is proved using `apply: (iffP forall_inP).`

**Q: How do I prove the equality of two booleans by double implications?**

**A:** `apply/idP/idP.`

## Iterated operators, a.k.a., "bigops"

**Q: Difference between `\big_(i <- r | P i) F i` and `\big_(i in A | P i) F i`**

In general lemmas on bigops on sequences are not relativized by the sequence, e.g., `eq_bigr` asks to prove `forall i, P i -> _` instead of `forall i, i \in r -> P i -> _`. 

The reason is threefold:
1. The dependency on the indexes drops from `eqType` to `Type`.
2. The lemma applies seamlessly to other summations, on `finType`s, without introducing a spurious `forall r, r \in T -> ...` quantification in the premise.
3. The relativisation can always be recovered using `big_seq_cond`.

`\big_(i in A | P i) F i` might seem not general enough to cover goals containing a bigop of the form `\big_(i <- r | P i) _`, but they can always be used
by turning the latter into `\big_(i < size r | P (tnth r i)) F (tnth r i)` through `big_tnth`.

## About natural numbers

**Q: Why does `<=` sometimes prints as `<`?**

**A:** By definition of the notation `<`, we have, for example, `Check forall n m : nat, n.+1 <= m.`
outputs `forall n m : nat, n < m : Prop`.

## About lists

**Q: Why does `map f s` prints as `[seq f x | x <- s]`?**

**A:** This is by design. When a notation is available, Rocq uses the notation to print a term.
That does not mean that the notation is the canonical way to write the term.

## About `finType` and finite sets

**Q: Why does `image f A` and `f @: A` print as `[seq f x | x in A]` and `[set f x | x in A]`?**

**A:** The situation is similar to lists.
```coq
Section image_finType.
Variables (T U : finType) (f : T -> U) (A : seq T).

Check image f A. (* [seq f x | x in A] : seq U *)

End image_finType.

Section image_finset.
Variables (T U : finType) (f : T -> U) (A : {set T}).

Check f @: A. (* [set f x | x in A] : {set U} *)

End image_finset.
```

# About `algebra`

## Stability lemmas (`xyzClosed`, etc.)

**Q: How to prove `x + y \in S` when `x \in S` and `y \in S` when `S` is stable by addition?**

**A:**
This is usually proved using the lemma `rpredD` provided that the predicate `S` is an instance of the `addrClosed` mathematical structure. There are many such stability lemmas: `rpred_sum`, `rpred0`, etc.
See the documentation in `ssralg.v`.

## Morphisms

**Q: How do you handle morphisms, as in: `f(x + y) = f(x) + f(y)`?**

**A:**
Use `raddfD` provided that `f` is equipped with the `Additive` mathematical structure.
There are several other kinds of such morphisms. See `ssralg.v`.
