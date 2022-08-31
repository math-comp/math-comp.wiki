To join: https://rendez-vous.renater.fr/mathcomp (if the meeting is not created yet, please wait a few minutes)

# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#meetings]]

The topics of the next Math Comp meeting are taken from this list. Please append your topic

* Port to HB [#733](https://github.com/math-comp/math-comp/pull/733)
  * main remaining point : documentation
  * `non_forgetful_inheritance` in ssralg.v (`Additive` instance out of `Scale`)
  * port of the closedness predicates hierarchy in ssralg, drop the keying predicate stuff, main advantage: easier to use (e.g.
    ```patch
    - Variables (S : {pred M}) (oppS : opprPred S) (kS : keyed_pred oppS).
    + Variable S : opprClosed M.
    ```
    ), declarations not much easier (e.g.,
    ```patch
    - Definition monic := [qualify p | lead_coef p == 1].
    - Fact monic_key : pred_key monic. Proof. by []. Qed.
    - Canonical monic_keyed := KeyedQualifier monic_key.
    + Definition monic_pred := fun p => lead_coef p == 1.
    + Arguments monic_pred _ /.
    + Definition monic := [qualify p | monic_pred p].
    ```
    ) and have to be careful when instantiating (e.g. HB.instance Definition _ :=
  GRing.isMulClosed.Build _ **monic_pred** monic_mulr_closed.)  
    drawback: `qualifE` now rewrites `p \is monic` to `monic_pred p` so `qualifE/=` must be used to unfold `monic_pred`  
    drawback: lost the `DefaultPred` module with default instantiations (allowed to use lemmas about  `*Pred` without instances, opening proof obligations) but was only used in 2 proofs in whole MC + dependencies in CI  
    Overall mostly looks like a reasonable trade-off?
  * while porting morphism hierarchy in ssralg: complicated mechanism I don' fully understand about `linearZ` allowing to not unfold canonical instances when rewriting left to right (allowing use of `rewrite linearZ` instead of `rewrite linearZ /=` or even rarely `rewrite !linearZ` instead of `rewrite !linearZ /= !linearZ /=`), why not similar mechanism on other morphism related lemmas (`rmorphD`, `rmorphM`,...), is it worth porting, does anyone understand the technical details?