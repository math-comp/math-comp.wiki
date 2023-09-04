To join: https://rendez-vous.renater.fr/mathcomp (if the meeting is not created yet, please wait a few minutes)

# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#meetings]]

The topics of the next Math Comp meeting are taken from this list. Please append your topic

Topics for 2023/09/06:
* FYI: MathComp master (2) is back in Coq's CI: https://github.com/coq/coq/pull/17722
* follow up on MC2 performance: [math-comp#1059](https://github.com/math-comp/math-comp/pull/1059) and [hierarchy-builder#380](https://github.com/math-comp/hierarchy-builder/pull/380)
* ring coercions: [#1051](https://github.com/math-comp/math-comp/pull/1051)
  * as discussed last time need to remove algebraic instances on `nat`, `int` and `rat`
    * put instead on aliases `nat^r`, `int^r` and `rat^r`
    * and also accessible through notations `x +_int y`
  * then coercion work pretty well: https://github.com/math-comp/math-comp/pull/1051/files#diff-3322ad2eded178077c93aa3889bb9ce26a9afd8eb42d3f3ebbd705f0b48a63f7
  * for display, idea from Cyril: alway display the coercions `%:R` except on variables
* deprecating the qualify mechanism? only used to display `\is`, `\is a` and `\is an` instead of `\in`, makes declaration of predicate instances more complicated and tricky (introduces a coercion from qualified to `{pred _}`)

* Overdue milestones: https://github.com/math-comp/math-comp/milestones