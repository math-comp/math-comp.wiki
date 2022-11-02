To join: https://rendez-vous.renater.fr/mathcomp (if the meeting is not created yet, please wait a few minutes)

# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#meetings]]

The topics of the next Math Comp meeting are taken from this list. Please append your topic

* port to HB [#733](https://github.com/math-comp/math-comp/pull/733)
  - analysis port still in progress (almost done ?)
  - remainings TODO/FIXME


```patch
+++ algebra/mxalgebra.v
+(* FIXME: to be understood. If you remove card, then there is no seepdup *)
+Lemma card_GL_predK n p : #|'GL_n.-1.+1(p)| = #|'GL_n(p)|. Proof. by []. Qed.
Enrico Tassi      2021-04-19 19:08 work around inefficiency in mxalgebra
~~> keep the FIXME for now?
+++ algebra/poly.v
-Canonical polynomial_countUnitRingType (R : countIdomainType) :=
-  [countUnitRingType of polynomial R].
-Canonical poly_countUnitRingType (R : countIdomainType) :=
-  [countUnitRingType of {poly R}].
-Canonical polynomial_countComUnitRingType (R : countIdomainType) :=
-  [countComUnitRingType of polynomial R].
-Canonical poly_countComUnitRingType (R : countIdomainType) :=
-  [countComUnitRingType of {poly R}].
-Canonical polynomial_countIdomainType (R : countIdomainType) :=
-  [countIdomainType of polynomial R].
-Canonical poly_countIdomainType (R : countIdomainType) :=
-  [countIdomainType of {poly R}].
+(* FIXME: these are seamingly artifical ways to close the inheritance graph *)
+(*    We make parameters more and more precise to trigger completion by HB  *)
+
+HB.instance Definition _ (R : countRingType) :=
+  [Countable of polynomial R by <:].
+HB.instance Definition _ (R : countRingType) := Countable.on {poly R}.
+
+HB.instance Definition _ (R : countComRingType) :=
+  [Countable of polynomial R by <:].
+HB.instance Definition _ (R : countComRingType) := Countable.on {poly R}.
+
+HB.instance Definition _ (R : countUnitRingType) :=
+  [Countable of polynomial R by <:].
+HB.instance Definition _ (R : countUnitRingType) := Countable.on {poly R}.
+
+HB.instance Definition _ (R : countComUnitRingType) :=
+  [Countable of polynomial R by <:].
+HB.instance Definition _ (R : countComUnitRingType) := Countable.on {poly R}.
+
+HB.instance Definition _ (R : countIdomainType) :=
+  [Countable of polynomial R by <:].
+HB.instance Definition _ (R : countIdomainType) := Countable.on {poly R}.
Cyril Cohen     2021-04-22 23:28 small simplification in poly
~~> remember this in some HB issue and remove the FIXME here?
```

```patch
-Canonical pair_comUnitRingType (R1 R2 : comUnitRingType) :=
-  Eval hnf in [comUnitRingType of R1 * R2].
-
-Canonical pair_unitAlgType (R : comUnitRingType) (A1 A2 : unitAlgType R) :=
-  Eval hnf in [unitAlgType R of A1 * A2].
+(* TODO *)
+(* HB FEATURE: (hard) complete graph using parameters,...*)
+(* HB FEATURE: (easy) types/defs/anything can be a factory *)
+(*    HB.saturate (R1 R2 : comUnitRingType) (R1 * R2)%type *)
Enrico Tassi     2021-04-01 16:21 Partial port to HB
~~> open issues in HB and remove the TODO here?
+++ algebra/ssrint.v
+HB.instance Definition _ := GRing.Zmodule.on M^z.  (* FIXME, the error message below "nomsg" when we forget this line is not very helpful *)
+HB.instance Definition _ := @GRing.Zmodule_isLmodule.Build _ M^z
+  (fun n x => x *~ n) mulrzA_C mulr1z mulrzDr mulrzDl.
Pierre Roux            2021-04-11 11:28 Fix ssrint.v
~~> open issue on HB and remove FIXME here?
```

```patch
+++ algebra/finalg.v
+(* FIXME: add to HB or define directly type instead of type_ *)
+Identity Coercion lmodtype_id : Lmodule.type >-> Lmodule.type_.
Cyril Cohen    2021-05-10 15:26 Several fixes
~~> actual TODO? (x4 in that file)
+  (* FIXME: we would have expected GRing.DecidableField.axiom *)
+  Lemma decidable : GRing.decidable_field_axiom sat.
Pierre Roux      2021-04-08 Start porting finalg.v
~~> ?
```

```patch
-Canonical regular_fieldExtType (F : fieldType) := [fieldExtType F of F^o for F].
+(* FIXME: strange way to build a FieldExt *)
+HB.instance Definition _ (F : fieldType) := GRing.Field.on F^o.
Pierre Roux               2021-04-16 19:44 Missing instance of FieldExt on regular F^o
~~> ?
```

```patch
+(* TODO: HB.recover_all_instances (R^o). *)
+HB.instance Definition _ : Ring_hasMulInverse (R^c) := xxx1 R.
+HB.instance Definition _ : Ring_hasMulInverse (R^o) := xxx2 R.
Enrico Tassi     2021-04-10 16:21 Partial port to HB
~~> open issue in HB and remove the TODO here?
+(* TODO: HB.instance Definition _ : ComUnitRing_isIntegral R^o := alias R. *)
+HB.instance Definition regular_integral : ComUnitRing_isIntegral R^o :=
+  ComUnitRing_isIntegral.Build (R^o) mulf_eq0_subproof.
thery            2021-04-08 Rename Ring_IsIntegral by ComUnitRing_IsIntegral and UnitRing_IsDec by Field_IsDec
~~> ?
```

```patch
+++ b/mathcomp/field/finfield.v
+(* TODO: automatize parameter inference to do all of these *)
+HB.instance Definition _ (R : unitRingType) charRp :=
+  GRing.UnitRing.on (type R charRp).
+HB.instance Definition _ (R : comRingType) charRp :=
+  GRing.ComRing.on (type R charRp).
+HB.instance Definition _ (R : comUnitRingType) charRp :=
+  GRing.ComUnitRing.on (type R charRp).
+HB.instance Definition _ (R : idomainType) charRp :=
+  GRing.IntegralDomain.on (type R charRp).
+HB.instance Definition _ (R : fieldType) charRp :=
+  GRing.Field.on (type R charRp).
Cyril Cohen          2021-05-10 15:26 Several fixes
~~> open issue on HB and remove the TODO (probably duplicate of another one)
```

```patch
+HB.instance Definition _ := hasBottom.Build _ L^d lex1.
+(* FIXME: BUG? *)
+(* HB.instance Definition _ := TBLattice.on L^d. *)
+HB.instance Definition _ := hasTop.Build _ L^d (@le0x _ L).
Kazuhiko Sakaguchi                      2021-04-06 14:57 Finished TBDistrLatticeTheory
~~> ?
+(* FIXME: doesn't typecheck
Xavier Allamigeon                   2021-04-06 16:18 Working on factories
~~> ?
-Definition type (disp : unit) (T T' : Type) := (T * T')%type.
+Local Open Scope type_scope. (* FIXME *)
Kazuhiko Sakaguchi               2021-04-08 16:00 Fix the HB.reexport related issues in order.v
~~> ?
+(* FIXME: the canonical (t)bDistrLatticeType instances of products should be  *)
+(*        automatically generated. *)
+#[export]
+HB.instance Definition _
+  (T : bDistrLatticeType disp1) (T' : bDistrLatticeType disp2) :=
+  DistrLattice.on (T * T').
Kazuhiko Sakaguchi                         2021-04-07 15:53 Finished SigmaOrder in order.v
~~> ?
+(* FIXME *)
+#[export]
+HB.instance Definition _ (T : finPOrderType disp1)
+  (T' : finPOrderType disp2) := POrder.on (T * T').
+#[export]
+HB.instance Definition _ (T : finLatticeType disp1)
+  (T' : finLatticeType disp2) := Lattice.on (T * T').
+#[export]
+HB.instance Definition _ (T : finDistrLatticeType disp1)
+  (T' : finDistrLatticeType disp2) := DistrLattice.on (T * T').
+#[export]
+HB.instance Definition _ (T : finCDistrLatticeType disp1)
+  (T' : finCDistrLatticeType disp2) := CTBDistrLattice.on (T * T').
+(* /FIXME *)
Kazuhiko Sakaguchi                         2021-04-07 15:53 Finished SigmaOrder in order.v
~~> same thing as above: open issue on HB and remove FIXME here?
+(* FIXME: Scopes of arguments are broken in several places.                   *)
Kazuhiko Sakaguchi                      2021-04-08 16:00 Fix the HB.reexport related issues in order.v
~~> ?
+(* FIXME: Declaring a bunch of copies is still a bit painful.                 *)
Kazuhiko Sakaguchi                      2021-04-08 16:00 Fix the HB.reexport related issues in order.v
~~> same issue?
+(* FIXME *)
+#[export]
+HB.instance Definition _ (T : finPOrderType disp1)
+  (T' : T -> finPOrderType disp2) := POrder.on {t : T & T' t}.
+(* /FIXME *)
Kazuhiko Sakaguchi            2021-04-07 15:53 Finished SigmaOrder in order.v
~~> ?
+Local Open Scope type_scope. (* FIXME *)
Kazuhiko Sakaguchi            2021-04-08 16:00 Fix the HB.reexport related issues in order.v
~~> ?
+(* FIXME *)
+#[export]
+HB.instance Definition _ (T : finPOrderType disp1)
+  (T' : finPOrderType disp2) := POrder.on (T * T').
+(* /FIXME *)
Xavier Allamigeon      2021-04-07 18:22 Working on instances (pord order, lex order, etc) with Kazuhiko
~~> ?
+(* FIXME *)
+#[export]
+HB.instance Definition _ (n : nat) (T : bDistrLatticeType disp) :=
+  DistrLattice.on (n.-tuple T).
+#[export]
+HB.instance Definition _ (n : nat) (T : tbDistrLatticeType disp) :=
+  DistrLattice.on (n.-tuple T).
+(* /FIXME *)
Kazuhiko Sakaguchi     2021-04-08 16:00 Fix the HB.reexport related issues in order.v
~~> ?
+(* FIXME *)
+#[export]
+HB.instance Definition _ (n : nat) (T : finPOrderType disp) :=
+  POrder.on (n.-tuple T).
+#[export]
+HB.instance Definition _ (n : nat) (T : finLatticeType disp) :=
+  Lattice.on (n.-tuple T).
+#[export]
+HB.instance Definition _ (n : nat) (T : finDistrLatticeType disp) :=
+  DistrLattice.on (n.-tuple T).
+#[export]
+HB.instance Definition _ (n : nat) (T : finCDistrLatticeType disp) :=
+  CTBDistrLattice.on (n.-tuple T).
+(* /FIXME *)
Kazuhiko Sakaguchi     2021-04-08 16:00 Fix the HB.reexport related issues in order.v
~~> ?
+(* FIXME *)
+#[export]
+HB.instance Definition _ (n : nat) (T : finPOrderType disp) :=
+  POrder.on (n.-tuple T).
+(* /FIXME *)
Kazuhiko Sakaguchi     2021-04-08 16:00 Fix the HB.reexport related issues in order.v
~~> ?
+Export DualOrder. (* FIXME? *)
Kazuhiko Sakaguchi     2021-04-08 17:19 Done order.v except for tagnat
~~> ?
+(* FIXME: check if covered by Order.Exports *)
+(* Export Order.NatOrder.Exports. *)
+(* Export Order.NatMonotonyTheory. *)
+(* Export Order.NatDvd.Exports. *)
+(* Export Order.OrdinalOrder.Exports. *)
+(* Export Order.BoolOrder.Exports. *)
+(* Export Order.ProdOrder.Exports. *)
+(* Export Order.SigmaOrder.Exports. *)
+(* Export Order.ProdLexiOrder.Exports. *)
+(* Export Order.SeqProdOrder.Exports. *)
+(* Export Order.SeqLexiOrder.Exports. *)
+(* Export Order.TupleProdOrder.Exports. *)
+(* Export Order.TupleLexiOrder.Exports. *)
Cyril Cohen       2021-04-08 11:36 remove local instances + restore Theory module
~~> actual TODO
+++ ssreflect/ssrAC.v
+   (Monoid.ComLaw.Pack  (* FIXME: find a way to make this robust to hierarchy evolutions *)
Pierre Roux             2022-09-08 11:30 Port to HB the Monoid hierarchy in bigop.v
~~> actual TODO
+++ ssreflect/tuple.v
+(* TODO: try to factor this into a single instance *)
+HB.instance Definition tuple_hasChoice n (T : choiceType) :=
+  [hasChoice of n.-tuple T by <:].
+HB.instance Definition tuple_isCountable n (T : countType) :=
+  [isCountable of n.-tuple T by <:].
Enrico Tassi        2021-04-01 16:21 Partial port to HB
~~> not sure how this could be factored, the hypotheses (type of T) are not the same?
+++ test_suite/test_regular_conv.v
+(* TODO: commented out with HB port *)
+(*
Pierre Roux           2022-09-08 11:24 "Fix" test-suite
~~> ?
```

- RFC: https://github.com/math-comp/math-comp/pull/934
