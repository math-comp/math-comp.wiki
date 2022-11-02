To join: https://rendez-vous.renater.fr/mathcomp (if the meeting is not created yet, please wait a few minutes)

# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#meetings]]

The topics of the next Math Comp meeting are taken from this list. Please append your topic

* port to HB [#733](https://github.com/math-comp/math-comp/pull/733)
  * status: works on 8.15 and 8.16, waiting for HB update of coq-master branch for master
  * reverse dependencies
    * deriving and extructures requiring universe poly
    * analysis port still in progress (almost done ?)
    * some CI failures I don't understand with analysis and odd-order (likely Nix issues)
  * now that [#910](https://github.com/math-comp/math-comp/pull/910) is merged, rebased and added SemiGroup to the Monoid hierarchy (in bigop.v)
  * I (Pierre) also have a branch with semirings (https://github.com/proux01/math-comp/tree/hierarchy-builder-semiring), seems to work rather well
  * (Pierre: I won't be able to attend on 18/10/2022, feel free to postpone that point if you want me (will be there on 2/11/2022)) reviewing the TODO/FIXME introduced during the port: there were 94 of them, I fixed/removed some obvious ones but there are 60 remainings (some are likely duplicated though):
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
+++ algebra/intdiv.v
-Proof. by rewrite {2}(divz_eq m d) mulrDl mulrAC modzMDl. Qed.
+Proof. by rewrite {2}(divz_eq m d) [in RHS]mulrDl mulrAC modzMDl. Qed.  (* FIXME: rewrite pattern *)
Pierre Roux       2021-04-16 14:08 Codification of FIXMEs
~~> remove the FIXME?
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
+++ algebra/ssralg.v
+(* TODO : revise name "decidable_of_QE", check explicit arguments.            *)
Yves Bertot    2021-04-08 15:57 Fix typos in the documentation of IsField.Build and ComRing_IsField.Build
~~> doc is definitely TODO
+HB.structure Definition RMorphism (R S : ringType) :=
+  {f of @Additive R S f & isMultiplicative R S f}.
+(* FIXME: Additive has very strange implicit arguments
+   (without @, one would have to write Additive R f) *)
Pierre Roux 2022-09-08 11:30 Port morphism hierarchy to HB
~~> should we do anything?
+HB.structure Definition LRMorphism (R : ringType) (A : lalgType R) (B : ringType)
+    (s : R -> B -> B) :=
+  {f of @RMorphism A B f & isLinear R A B s f}.
+(* FIXME: strange implicit arguments for RMorphism (just like Additive) *)
Pierre Roux 2022-09-08 11:30 Port morphism hierarchy to HB
~~> should we do anything?
+(* FIXME: bad naming *)
+HB.factory Record is_ComAlgebra R V of ComRing V & Lalgebra R V := {}.
Cyril Cohen      2021-05-10 15:26 Partial port to HB
~~> maybe ComRing_Lalgebra_isComAlgebra?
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
+(* FIXME: wrong name *)
+HB.factory Record decidable_of_QE F of Field F := {
+  proj : nat -> seq (term F) * seq (term F) -> formula F;
+  wf_proj : wf_QE_proj proj;
+  ok_proj : valid_QE_proj proj;
+}.
Cyril Cohen      2021-05-10 15:26 Partial port to HB
~~> fix name?
+(* TODO: put a factory in field/closed_field *)
+#[mathcomp(axiom="closed_field_axiom"), short(type="closedFieldType")]
+HB.structure Definition ClosedField :=
+  { F of DecidableField F & DecField_isAlgClosed F }.
Enrico Tassi          2021-04-01 Partial Port to HB
~~> true TODO?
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
+Proof. by rewrite -[LHS]subr_ge0 opprB add0r subr_ge0. Qed.  (* FIXME: rewrite pattern *)
Pierre Roux              2021-04-16 14:08 Codification of FIXMEs
~~> remove the FIXME?
+Proof. by rewrite -[LHS]subr_gt0 opprB add0r subr_gt0. Qed.  (* FIXME: rewrite pattern *)
Pierre Roux              2021-04-16 14:08 Codification of FIXMEs
~~> remove the FIXME?
+++ algebra/vector.v
-Notation axiom n V := (axiom_def n (Phant V)).
+(* FIXME: Vector.axiom requires a phantom type *
+ * -> a shortand notation is used instead      *)
+Notation vector_axiom n V := (Vector.axiom n (Phant V)).
Xavier Allamigeon        2021-04-09 18:15 First proof of vector.v
~~> remove the FIXME?
+(* FIXME: S/space and H/hom were defined behind the module Vector *
+ * Perhaps we should change their names to avoid conflits.        *)
Xavier Allamigeon        2021-04-09 18:15 First proof of vector.v
~~> ?
+(* FIXME: as explained above, the following structures should not be declared *
+ * as canonical, so mixins and structures are built separately, and we        *
+ * don't use HB.instance Definition _ := ...                                  *
+ *  This is ok, but maybe we could introduce an alias                         *)
Xavier Allamigeon        2021-04-09 18:15 First proof of vector.v
~~> ?
+++ character/mxrepresentation.v
+(* FIXME : why this MathCompCompatDecidableField *)
+Lemma gen_satP :
+  GRing.MathCompCompatDecidableField.DecidableField.axiom gen_sat.
thery                  2021-04-11 02:55 Starting character : mxrepresentation
~~> ?
-set F' := gen_fieldType _ _; set rG' := @map_repr _ F' _ _ _ _ rG.
-move: F' (gen_rmorphism _ _ : {rmorphism F -> F'}) => F' f' in rG' * => irrG'.
+(* FIXME: _ matches a generated constant *)
+set F' := _ irrG cGA; set rG' := @map_repr _ F' _ _ _ _ rG.
+move: F' ([rmorphism of gen  _ _] : {rmorphism F -> F'}) => F' f' in rG' * => irrG'.
Cyril Cohen              2021-04-22 23:04 Fix mxrepresentation Canonical subType + rVval
~~> ?
+++ field/falgebra.v
-Canonical regular_FalgType (R : comUnitRingType) := [FalgType R of R^o].
+HB.instance Definition _ (R : comUnitRingType) := GRing.UnitAlgebra.on R^o.
+(* FIXME: builds a FalgType R R^o, works but couldn't it look nicer? *)
Pierre Roux           2021-04-10 16:27 Port falgebra.v
~~> ?
-Canonical regular_fieldExtType (F : fieldType) := [fieldExtType F of F^o for F].
+(* FIXME: strange way to build a FieldExt *)
+HB.instance Definition _ (F : fieldType) := GRing.Field.on F^o.
Pierre Roux               2021-04-16 19:44 Missing instance of FieldExt on regular F^o
~~> ?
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
+++ field/galois.v
+(* FIXME: add factory *)
Cyril Cohen      2021-04-14 12:18 Galois compiles
~~> actual TODO
 Lemma normal_field_splitting (F : fieldType) (L : fieldExtType F) :
   (forall (K : {subfield L}) x,
     exists r, minPoly K x == \prod_(y <- r) ('X - y%:P)) ->
+(* FIXME: add factory *)
+Fact regular_splittingAxiom (F : fieldType) :
+  SplittingField.axiom [the fieldExtType F of F^o].
Cyril Cohen      2021-04-14 12:18 Galois compiles
~~> actual TODO
+++ fingroup/action.v
-apply/setP=> a; rewrite 2!in_setI; apply: andb_id2r => AutGa.
+(* TODO: investigate why rewrite does not match in the same order *)
+apply/setP=> a; rewrite in_setI [in RHS]in_setI; apply: andb_id2r => AutGa.
+(* the middle rewrite was rewrite 2!in_setI *)
Cyril Cohen               2021-04-08 11:37 all_fingroup compiles
~~> actual TODO
-Proof. by move=> sGD charM; split; rewrite (acts_char, char_sub). Qed.
+(* TODO: investigate why rewrite does not match in the same order *)
+Proof. by move=> sGD charM; split; rewrite ?acts_char// char_sub. Qed.
+(* was ending with  rewrite (acts_char, char_sub)// *)
Cyril Cohen               2021-04-08 11:37 all_fingroup compiles
~~> actual TODO
+++ fingroup/gproduct.v
-rewrite -setX_prod -morphim_pair1g -morphim_pairg1 !morphim_gen ?subsetT //.
+(* TODO: investigate why the occurence selection changed *)
+rewrite -[in X in X \subset _]setX_prod.
+rewrite -morphim_pair1g -morphim_pairg1 !morphim_gen ?subsetT //.
Cyril Cohen         2021-04-08 11:37 all_fingroup compiles
~~> actual TODO
+++ solvable/center.v
-Local Notation C := [set: FinGroup.arg_sort (FinGroup.base cprod_by)].
+Local Notation C := [set: FinGroup.sort cprod_by].
+(*FIXME : Check if we need arg_sort instead of sort*)
Quentin Canu                2021-04-09 11:12 center.v ported
~~> ?
+++ solvable/extraspecial.v
-  have def_xi i: x ^+ i = sdpair1 _ (0, i%:R)%R.
+  have def_xi i: x ^+ i = sdpair1 actp (0, i%:R)%R.  (* FIXME: had to explicitly give actp (instead of _) *)
Pierre Roux               2021-04-12 14:39 Port extraspecial.v
~~> remove FIXME? (x3 in that file)
+++ b/mathcomp/solvable/finmodule.v
+(* TODO: understand why FinGroup has to be changed to BaseFinGroup here. *)
 Let f2sub (gT : finGroupType) (A : {group gT}) (abA : abelian A) :=
-  fun u : fmod_of abA => let : Fmod x Ax := u in Subg Ax : FinGroup.arg_sort _.
-Local Coercion f2sub : fmod_of >-> FinGroup.arg_sort.
+  fun u : fmod_of abA => let : Fmod x Ax := u in Subg Ax : BaseFinGroup.arg_sort _.
+Local Coercion f2sub : fmod_of >-> BaseFinGroup.arg_sort.
Yves Bertot              2021-04-09 12:11 all HB.instances done in finmodule, but notations and scopes
~~> maybe we can just remove that TODO?
+#[export]
+HB.instance Definition _ :=
+  GRing.isZmodule.Build fmodA fmod_addrA fmod_addrC fmod_add0r fmod_addNr.
+(* TODO: Should isZmodule and the like be exported from ssralg *)
+#[export]
+HB.instance Definition _ := [finGroupMixin of fmodA for +%R].
Yves Bertot              2021-04-09 12:11 all HB.instances done in finmodule, but notations and scopes
~~> actual question
+++ solvable/nilpotent.v
-apply/setP=> x; rewrite inE -(setIidPr (ucn_sub n.+1 G)) inE ucnSn.
+(* apply/setP=> x; rewrite inE -(setIidPr (ucn_sub n.+1 G)) inE ucnSn. *)
+(* FIXME: before, we got a `rewrite inE` right after the apply/setP=> x.  *
+ * However, this rewrite unfolds termes to strange internal HB names.     *
+ * We fixed the issue by applying the inE more carefully, but the problem *
+ * needs to be investigated.                                              *)
+apply/setP=> x; rewrite -(setIidPr (ucn_sub n.+1 G)) [LHS]inE [RHS]inE ucnSn.
Xavier Allamigeon          2021-04-09 11:47 Port nilpotent.v
~~> ?
+++ ssreflect/choice.v
-Notation "[ 'subCountType' 'of' T ]" :=
-    (@pack_subCountType _ _ T _ _ id _ _ id)
+(* TODO: replace with trivial pack *)
+Notation "[ 'subCountType' 'of' T ]" := (SubCountable.clone _ _ T _)
Enrico Tassi                 2021-04-01 16:21 Portail port to HB
~~> ?
+++ ssreflect/order.v
+HB.builders Context (d : unit) T of isLePOrdered d T.
+(* TODO: print nice error message when keyed type is not provided *)
Enrico Tassi               2021-04-01 16:21 Partial port to HB
~~> check and if not fixed issue to HB and remove TODO
+(* TODO: Restore when we remove the mathcomp attribute *)
Enrico Tassi               2021-04-01 16:21 Partial port to HB
~~> ? (x2 in that file)
-Definition top disp {T : tbLatticeType disp} : T :=
-  TBLattice.top (TBLattice.class T).
+Module TBLatticeExports.
+(* FIXME: clone? *)
+End TBLatticeExports.
+HB.export TBLatticeExports.
Cyril Cohen                         2021-05-10 15:26 Several fixes
~~> ?
+(* TODO: rename to lattice_ismeet_distributive ? *)
+#[key="T"]
+HB.mixin Record Lattice_MeetIsDistributive d (T : Type) of Lattice d T := {
+  meetUl : @left_distributive T T meet join;
Cyril Cohen             2021-04-07 01:03 renamings
~~> rename?
+Module DistrLatticeExports.
+(* FIXME: clone? *)
Cyril Cohen           2021-05-10 15:26 Several fixes
~~> ?
-  _ : forall x, compl x = sub top x
+  complE : forall x : T, compl x = (top : T) `\` x (* FIXME? *)
Cyril Cohen                   2021-04-07 01:03 CanOrders, SubOrders and uniformization of conventions in order.v
~~> ?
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
