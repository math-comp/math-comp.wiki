To join: https://rendez-vous.renater.fr/mathcomp (if the meeting is not created yet, please wait a few minutes)

# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#meetings]]

The topics of the next Math Comp meeting are taken from this list. Please append your topic

* port to HB [#733](https://github.com/math-comp/math-comp/pull/733)
  - about adding semirings: timings to compile OddOrder (make -j1 on my laptop):
    * without semirings: 2074.59user 18.59system 35:21.32elapsed
    * with semirings: 2209.54user 13.78system 37:09.35elapsed

    So, that seems about 6% slower.
  - analysis port still in progress (almost done ?)
  - remainings TODO/FIXME


```patch
+++ algebra/mxalgebra.v
+(* FIXME: to be understood. If you remove card, then there is no seepdup *)
+Lemma card_GL_predK n p : #|'GL_n.-1.+1(p)| = #|'GL_n(p)|. Proof. by []. Qed.
Enrico Tassi      2021-04-19 19:08 work around inefficiency in mxalgebra
~~> keep the FIXME for now?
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
+++ algebra/ssralg.v
+(* TODO: HB.instance Definition _ : ComUnitRing_isIntegral R^o := alias R. *)
+HB.instance Definition regular_integral : ComUnitRing_isIntegral R^o :=
+  ComUnitRing_isIntegral.Build (R^o) mulf_eq0_subproof.
thery            2021-04-08 Rename Ring_IsIntegral by ComUnitRing_IsIntegral and UnitRing_IsDec by Field_IsDec
~~> ?
```

```patch
+++ ssreflect/order.v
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
