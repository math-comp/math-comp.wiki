To join: https://rendez-vous.renater.fr/mathcomp (if the meeting is not created yet, please wait a few minutes)

# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#meetings]]

The topics of the next Math Comp meeting are taken from this list. Please append your topic

* replacing coqdoc with coq2html?
* coercions/notations for `%:R`, `%:~R`, `%:E`... (short demo)  
  branch: https://github.com/proux01/math-comp/tree/ring_coercions
```Coq
From mathcomp Require Import all_ssreflect ssralg.

Import GRing.Theory.

Local Open Scope ring_scope.

Section DemoCoercions.

Variable R : ringType.

Variables (x : R) (n : nat).

Lemma test : x + n + 1 = x + n.+1.
Proof.
rewrite -addn1.
(* now we need some printing of coercions *)
Enable Notation : ring_coercions.
rewrite natrD.
Disable Notation : ring_coercions.
by rewrite addrA.
Qed.

(* still need improvement *)
Fail Check x + (n + 1).
(* The term "n + 1" has type "GRing.Nmodule.sort Datatypes_nat__canonical__GRing_Nmodule" while it is expected to have type *)
(*  "GRing.Nmodule.sort R". *)

(* Unfortunately, sometimes %:R remains required *)
Fail Check n + x.
(* The term "x" has type "GRing.Ring.sort R" while it is expected to have type "GRing.Nmodule.sort Datatypes_nat__canonical__GRing_Nmodule". *)
Check n%:R + x.

End DemoCoercions.
```

* performance of MC2, last benchmarks:
  * MathComp  
    coq: aaaf8994b0 (V8.19+alpha + improved printing of reverse coercion)  
    coq-elpi: coq-master-merge 8be42fa (coq-master + merge master + print timing)  
    hierarchy-builder: coq-master+batch-accumulation 6d81cdf (coq-master + cherry-pick "speedup: do not use grafting" & "Accumulate clauses in batch")  
    mathcomp: master 1e6f7e5f  
    total: 27:28 (1,9 GB)  
    assemble: 00:01  
    extend: 04:51  
    optimization: 00:24  
    runtime: 11:23
  * Analysis (same Coq, coq-elpi, HB, mathcomp)  
    analysis: hierarchy-builder 06ca9d80  
    total analysis: 40:25 (2,7 GB)  
    assemble: 00:00  
    extend: 15:38  
    optimization: 00:28  
    runtime: 09:12
* deprecating the qualify mechanism? only used to display `\is`, `\is a` and `\is an` instead of `\in`, makes declaration of predicate instances more complicated and tricky (introduces a coercion from qualified to `{pred _}`)
