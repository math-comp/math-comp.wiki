# Topics for the [[next meeting|https://github.com/math-comp/math-comp/wiki#meetings]]

The topics of the next Math Comp meeting are taken from this list. Please append your topics.
- Discuss and document opam packages name policy (coq- versus coq-mathcomp-). Examples of apparent inconsistencies: odd-order and four-colour, coqeal and finmap.
- Automated generation of description files for CI / packaging: are specific (undocumented) tools like [packager](https://github.com/math-comp/math-comp/blob/master/etc/utils/packager) still relevant or could we use/contribute to coq-community's ones?
- We should consider submitting something to [this](https://think.taylorandfrancis.com/special_issues/interactive-theorem/).
- Nix shell for math-comp and some math-comp add-ons (https://github.com/math-comp/math-comp/wiki/Using-nix)
- Feedback on packaging for Coq call?
- During the release process for 1.11.0+beta, we have identified a number of issues and PRs that could be addressed (we think) easily and we propose to provide this short list for discussion
  + PRs postponed to 1.12
    * [#316](https://github.com/math-comp/math-comp/pull/316)
      agreed by ejgallego
    * [#433](https://github.com/math-comp/math-comp/pull/433)
      gares doesn't mind
    * [#357](https://github.com/math-comp/math-comp/pull/357)
  + Issues postponed to 1.12:
    * [#310](https://github.com/math-comp/math-comp/issues/310)
    * [#311](https://github.com/math-comp/math-comp/issues/311)
    * [#327](https://github.com/math-comp/math-comp/issues/327)
    * [#349](https://github.com/math-comp/math-comp/issues/349)
  + Other (easy?) issues:
    * [#480](https://github.com/math-comp/math-comp/issues/480)
    * [#500](https://github.com/math-comp/math-comp/issues/500)
    * [#508](https://github.com/math-comp/math-comp/issues/508)
    * [#491](https://github.com/math-comp/math-comp/issues/491) (PR [#499](https://github.com/math-comp/math-comp/pull/499))
  + (some were discussed in previous meetings, see https://github.com/math-comp/math-comp/wiki/Minutes-May-4-2020)
- Discuss Cyril's syntax proposal adding ssreflect default ltac in view notations for rewriting (essentially for lemmas such as `inE`, `mxE`) and other old requests (cf [#501](https://github.com/math-comp/math-comp/pull/501) and [#502](https://github.com/math-comp/math-comp/pull/502)) for 1.12 (hence dropping support for Coq < 8.10)
- Discuss CI policy for `math-comp/*` repos regarding the Coq versions to test? the same as in `math-comp/math-comp` CI?  
    in particular, [`odd-order` is only tested with Coq 8.7.2 using Travis](https://github.com/math-comp/odd-order/blob/2b62785ca74ce7c6720df7539939b83d1006e487/.travis.yml); there is PR [math-comp/odd-order#16](https://github.com/math-comp/odd-order/pull/16) but maybe a switch to GitHub Actions would be convenient?