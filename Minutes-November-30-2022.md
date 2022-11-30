Participants: Enrico, Laurent, Pierre, Reynald, Yves

* port to HB [#733](https://github.com/math-comp/math-comp/pull/733) (cont'd)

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
```

Trying to sort out genuine FIXMEs in `order.v`, see
[2022-11-30 Wed]'s comments in the PR
https://github.com/math-comp/math-comp/pull/733.

It appears that several FIXMEs in `order.v` were actually fixed.
For example, two `finLatticeType`'s do give rise to a 
finite lattice for the product, i.e., finiteness do propagate
even though `Lattice.on` was used (no explicit mention of finiteness).

On the other hand, two `bDistrLatticeType`'s do not seem to give rise
to a lattice with bottom for the product (except in the finite case).

Needs a double-check by Kazuhiko.

```patch
+++ ssreflect/ssrAC.v
+   (Monoid.ComLaw.Pack  (* FIXME: find a way to make this robust to hierarchy evolutions *)
Pierre Roux             2022-09-08 11:30 Port to HB the Monoid hierarchy in bigop.v
~~> actual TODO
```

Couldn't figure out this one, needs input from Cyril.

For reference, see https://github.com/math-comp/math-comp/blob/hierarchy-builder/mathcomp/ssreflect/ssrAC.v#L222

