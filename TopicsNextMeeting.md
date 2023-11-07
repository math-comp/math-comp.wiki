# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#meetings]]

The topics of the next Math Comp meeting are taken from this list. Please append your topic

[[Instructions to join the meeting|https://github.com/math-comp/math-comp/wiki/Help-Visio-Inria]]

Topics for 2023-11-08:

* FYI [coq#17576 Let with Qed: produce really-Qed side definition](https://github.com/coq/coq/pull/17576)

* scope issues with constant literals in ssrint: [#1086](https://github.com/math-comp/math-comp/pull/1086)

* compatibility issues with [#1110](https://github.com/math-comp/math-comp/pull/1110) to adapt to removal of recovery mechanism in Coq [coq#17876](https://github.com/coq/coq/pull/17876) (even if first a warning)

* maintenance of multinomials

* recurring topic from the previous meeting:
  there are several "mathcomp complements" files and directories in the mathcomp hierarchy, e.g.:
  - Coq-Combi: https://github.com/math-comp/Coq-Combi/tree/master/theories/SSRcomplements
  - cad: https://github.com/math-comp/cad/blob/master/extra_ssr.v
  - newtonsums: https://github.com/math-comp/newtonsums/blob/master/auxresults.v
  - multinomials: https://github.com/math-comp/multinomials/blob/master/src/ssrcomplements.v
  - CoqEAL: https://github.com/coq-community/coqeal/blob/master/theory/ssrcomplements.v

  it would be nice to collect useful things from them but how to do that efficiently?

* follow-up from the previous meeting:
  - Inria application that would include the topic of putting together "mathcomp extra files" and
    about general maintenance of MathComp

* PR triaging:
  - Abel backports (https://github.com/math-comp/math-comp/pull/944)

* should we add more keywords to the opam files at the root?  

* the tentative schedule for the coding sprint is from 2023-12-11 to 2023-12-15
