### merging [#1046](https://github.com/math-comp/math-comp/pull/1046)? (cleanup of phantom types)

- Was waiting 8.18, since the display is horrible on previous versions.
- Some commits should be removed, eg `{poly R}` -> `poly R` in code and doc, since the notations are sometimes nicer even if not needed anymore (no phantoms).

### [#986](https://github.com/math-comp/math-comp/pull/986) (Generalize ler_sqrt)

- MC classical is broken, to be investigated
- ssrnum uses french conventions about positive/strictly-positive, we should fix this in another PR
  - analysis already uses it

### [#1127](https://github.com/math-comp/math-comp/issues/1127): Incoherence of the implicit status of lemmas (everywhere but particularly in ssralg)

- Should we `Set Maximal Implicit Insertion`?
  - Pierre, Cyril and Enrico agrees
- let's try and see if there is a lot of breakage or not

### recurring topic from the previous meeting

    there are several "mathcomp complements" files and directories in the mathcomp hierarchy, e.g.:

    Coq-Combi: https://github.com/math-comp/Coq-Combi/tree/master/theories/SSRcomplements
    cad: https://github.com/math-comp/cad/blob/master/extra_ssr.v
    newtonsums: https://github.com/math-comp/newtonsums/blob/master/auxresults.v
    multinomials: https://github.com/math-comp/multinomials/blob/master/src/ssrcomplements.v
    CoqEAL: https://github.com/coq-community/coqeal/blob/master/theory/ssrcomplements.v

    it would be nice to collect useful things from them but how to do that efficiently?

- Cyril proposes to make sprints for that, after the finmap one (i.e. February)

### follow-up from the previous meeting

    Inria application that would include the topic of putting together "mathcomp extra files"
    and about general maintenance of MathComp

### PR triaging:

    Abel backports (https://github.com/math-comp/math-comp/pull/944)
