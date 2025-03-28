# Mathcomp and SSReflect FAQ

## Boolean reflexion

**Q: How do I prove a `reflect A B` lemma?**

**A:**
```
apply: (iffP idP).
```

This works with more complicated reflexion lemmas than ``idP`` , for example
```
reflect (forall x, x \in E -> ...) [forall (x | x \in E), ...]
```
is proved using
```
apply: (iffP forall_inP).
```

**Q: How do I prove the equality of two booleans by double implications?**

**A:**
```
apply/idP/idP.
```

## The `congr` tactic:

**Q: My goal is of the form `a = b -> P`. I'd like to transform it as `f a = f b -> P`**

**A:**
This is achieved by
```
move/(congr1 f).
```

## Iterated operators, a.k.a., "bigops"

**Q: Difference between `\big_(i <- r | P i) F i` and `\big_(i in A | P i) F i`**

In general lemmas on bigops on sequences are not relativized by the sequence, e.g., `eq_bigr` asks to prove `forall i, P i -> _` instead of `forall i, i \in r -> P i -> _`. 

The reason is threefold:
1. The dependency on the indexes drops from `eqType` to `Type`.
2. The lemma applies seamlessly to other summations, on `finType`s, without introducing a spurious `forall r, r \in T -> ...` quantification in the premise.
3. The relativisation can always be recovered using `big_seq_cond`.

`\big_(i in A | P i) F i` might seem not general enough to cover goals containing a bigop of the form `\big_(i <- r | P i) _`, but they can always be used
by turning the latter into `\big_(i < size r | P (tnth r i)) F (tnth r i)` through `big_tnth`.
